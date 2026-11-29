# probe-restart-lab

Push a Kubernetes service past its capacity and watch its own liveness probe restart healthy pods, then fix the probes and repeat the same spike.

**Video walkthrough:** on the [Reliability Bench](https://www.youtube.com/@reliabilitybench) YouTube channel

## What you will learn

- What liveness, readiness and startup probes each decide
- How a liveness probe behind a load limiter turns overload into restarts
- Why a longer probe timeout does not fix every probe failure
- How to read probe failures in pod events

**SLO:** 99% of checkouts complete in under 500ms. A shed (503) or abandoned checkout counts against it.

## How the shop works

- `customers` sends a steady stream of checkouts (20 per second to start), one new connection per checkout, and gives up after 1 second.
- `storefront` runs 3 pods. Each pod admits at most 6 checkouts at once and answers `503 busy` when all 6 slots are taken (load shedding). A checkout holds its slot for about 170ms. Each pod warms up for 20 seconds before it opens its port.
- The bug: `/livez`, the route the liveness probe calls, sits behind the same limiter. `/healthz` does not.

## Requirements

Docker with 4 CPUs and 8 GiB of memory, plus `git`, `make`, `kind`, `kubectl`, `helm`, `jq` and `curl`. Open source only, and it runs locally. The first run downloads several images.

Tested on one setup: macOS arm64, Colima 0.10.3 (4 CPUs, 8 GiB, `vz`), kind 0.33.0 with Kubernetes 1.37, Helm 4.3.1 and kube-prometheus-stack 92.18.0. On Colima, first run:

```bash
colima ssh -- sudo sysctl -w fs.inotify.max_user_instances=1024 fs.inotify.max_user_watches=1048576
```

## The lab

Clone the repository, then run every command from its root.

```bash
git clone https://github.com/rsergio07/probe-restart-lab.git probe-restart-lab
cd probe-restart-lab
```

### Step 1: Check your machine

Every line should say `ok`.

```bash
make preflight
```

### Step 2: Create the cluster

The private `.kubeconfig` keeps this lab away from your other clusters. Run the `export` again in any new terminal.

```bash
kind create cluster --config cluster/kind.yaml --kubeconfig .kubeconfig
export KUBECONFIG=$PWD/.kubeconfig
kubectl get nodes
```

### Step 3: Build the app and load it into the cluster

```bash
docker build -t shop:lab app
kind load docker-image shop:lab --name lab
```

### Step 4: Install monitoring

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm upgrade --install monitoring prometheus-community/kube-prometheus-stack --version 92.18.0 -n monitoring --create-namespace -f deploy/monitoring-values.yaml --wait --timeout 8m
```

Grafana: http://localhost:30300 (dashboard "Liveness Probe Restart Storm"). Prometheus: http://localhost:30090.

### Step 5: Deploy the shop

```bash
kubectl apply -f deploy/dashboard.yaml
kubectl apply -f deploy/shop.yaml
kubectl -n shop rollout status deployment/storefront --timeout=2m
kubectl -n shop get deployment storefront -o jsonpath='{.spec.template.spec.containers[0].livenessProbe}'; echo
```

### Step 6: Measure the baseline

```bash
# Wait 75 seconds
./scripts/verdict.sh 60
```

### Step 7: Send a spike

Predict first: what happens to the RESTARTS column?

```bash
kubectl -n shop set env deployment/customers RPS=160
# Wait 2 minutes
./scripts/verdict.sh 60
kubectl -n shop get pods -l app=storefront
kubectl -n shop get events --sort-by=.lastTimestamp | grep -E 'Unhealthy|Killing|BackOff' | tail
```

### Step 8: Try a longer probe timeout

```bash
kubectl -n shop patch deployment storefront --type json -p '[{"op":"replace","path":"/spec/template/spec/containers/0/livenessProbe/timeoutSeconds","value":3}]'
kubectl -n shop rollout status deployment/storefront --timeout=3m
# Wait 2 minutes
./scripts/verdict.sh 60
kubectl -n shop get pods -l app=storefront
```

Read the probe failure message in the events. Is it a timeout?

### Step 9: Fix the probes

Liveness asks only whether the process is alive, on a route that never waits for the limiter. A startup probe covers the warm-up.

```bash
cat deploy/storefront-fixed.yaml
kubectl apply -f deploy/storefront-fixed.yaml
kubectl -n shop rollout status deployment/storefront --timeout=3m
# Wait 2 minutes
./scripts/verdict.sh 60
kubectl -n shop get pods -l app=storefront
```

### Step 10: Clean up

```bash
kind delete cluster --name lab --kubeconfig .kubeconfig
```

## Challenges

Predict the result before each run.

1. Keep `/livez` behind the limiter, but set `failureThreshold: 10`. How long until the first restart?
2. Point the readiness probe at `/livez` instead. What happens to the endpoints during the spike?
3. Raise `MAX_INFLIGHT` to 12. Does the spike still fail the SLO?

## Safety

The lab never changes your default Kubernetes context. Grafana allows anonymous viewing and its ports are for local use. Do not expose them.

## License

MIT

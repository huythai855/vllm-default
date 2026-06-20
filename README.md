# vLLM Helm chart

A small Helm chart that deploys an OpenAI-compatible vLLM server with GPU
support. The model and common runtime options are injected into the pod as
environment variables.

## Install

```bash
helm upgrade --install vllm ./helms/vllm \
  --set vllm.model=Qwen/Qwen2.5-7B-Instruct \
  --set vllm.tensorParallelSize=1
```

The corresponding container variables are `MODEL`, `SERVED_MODEL_NAME`,
`HOST`, `PORT`, `TENSOR_PARALLEL_SIZE`, `GPU_MEMORY_UTILIZATION`,
`MAX_MODEL_LEN`, `DTYPE`, and `TRUST_REMOTE_CODE`.

For a gated model, create a Secret and reference it from the chart:

```bash
kubectl create secret generic huggingface-token --from-literal=token=hf_xxx
helm upgrade --install vllm ./helms/vllm \
  --set vllm.model=meta-llama/Llama-3.1-8B-Instruct \
  --set huggingFaceTokenSecret.name=huggingface-token
```

Use `vllm.extraArgs` for flags not represented by a dedicated value, and
`extraEnv` for arbitrary environment variables. Enable `persistence.enabled`
to retain the Hugging Face model cache between pod restarts.

CPU-based autoscaling is enabled by default:

```yaml
autoscaling:
  enabled: true
  minReplicas: 1
  maxReplicas: 3
  targetCPUUtilizationPercentage: 70
```

The cluster must have Metrics Server available, and every new replica needs
its own GPU or MIG resource. Set `autoscaling.enabled: false` to use the fixed
`replicaCount` instead.

Select a full GPU or a MIG profile with `gpu.resourceName`:

```bash
helm upgrade --install vllm ./helms/vllm \
  --set gpu.resourceName=nvidia.com/mig-2g.12gb \
  --set gpu.count=1
```

The selected resource name must already be advertised by the NVIDIA device
plugin on the cluster. Check the node's allocatable resources before choosing
a MIG profile:

```bash
kubectl get nodes -o jsonpath='{range .items[*]}{.metadata.name}{"\\n"}{.status.allocatable}{"\\n\\n"}{end}'
```

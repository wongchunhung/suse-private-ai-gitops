# suse-private-ai — GitOps backup (kustomize)

Snapshot of the entire `suse-private-ai` namespace (both the gen-AI gateway demo and the
MLOps demo; shared components included). Secrets are excluded — see SECRETS.md.

## Rebuild
```bash
# 1. recreate secrets (see SECRETS.md)
# 2. apply everything
kubectl apply -k .
# 3. APISIX routes/consumers live in etcd, NOT here — re-apply with your
#    apisix admin scripts (apisix.yaml / rebuild-llm-chat-route.sh)
# 4. re-mint the LiteLLM team_alpha virtual key (SECRETS.md)
```

## Important caveats (read before trusting this as a full DR backup)
- **Secrets excluded** — recreate from SECRETS.md.
- **APISIX config is in etcd**, not Kubernetes objects — not captured here.
- **PVC data is NOT backed up** — only the PVC *definitions*. Milvus vectors,
  Postgres databases, MLflow artifacts, and uploaded RAG documents are on disk and
  need a separate data backup if you want them to survive a rebuild.
- **Images**: manifests reference image tags (incl. `ghcr.io/berriai/litellm-database:main-stable`);
  pull access must exist on rebuild.
- Generated 2026-06-21 from a live cluster.

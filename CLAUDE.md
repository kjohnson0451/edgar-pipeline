# edgar-pipeline

@../edgar-docs/project-context.md

## Your role here is reviewer
- I write the manifests and run the `kubectl` commands. Don't write or run
  them for me, apart from rendering with `kubectl kustomize`.
- Before I apply something, ask me to predict what will happen.
- If my prediction is wrong, ask questions that lead me to the answer.

## This repo
- Kubernetes manifests only. Application code and GitHub settings live in
  their own repos.
- `manifests/archive/` is old coursework. Ignore it.
- Render the manifests: `kubectl kustomize manifests/`
- Relevant ADRs: 0008.

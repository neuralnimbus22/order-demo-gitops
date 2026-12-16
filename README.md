# order-demo-gitops

The Test Workflows for the order demo, kept in Git.

The Argo CD app `order-demo-workflows` applies `workflows/` from `main` into the `testkube` namespace and keeps it in line, with automated sync, prune and self-heal. The Testkube runner in `testkube` has GitOps turned on, so it copies each workflow into Testkube.

| Workflow | What it runs | Test code from |
|---|---|---|
| `order-demo-ui-bdd` | The Maven BDD suite against the order demo UI | `order-demo-ui`, `main` |
| `checkout-journey` | The pytest checkout journey: order, payment, fulfilment | `order-demo-enterprise`, the pull request's head |

The Testkube GitHub app runs `checkout-journey` on each pull request in `order-demo-enterprise`, and posts a check and a comment back to the pull request.

The copy into Testkube goes one way. A change made in the Testkube dashboard is overwritten the next time the runner syncs. To change a workflow, change it here and merge to `main`.

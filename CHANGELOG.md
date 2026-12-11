### What's changed in v1.4.3

* chore(deps): update unbounded-tech/workflow-vnext-tag action to v1.22.4 (#42) (by @renovate[bot])

  Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>

* chore(deps): update unbounded-tech/workflow-simple-release action to v2.1.4 (#41) (by @renovate[bot])

  Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>

* chore(deps): update helm release base to v1.30.8 (#43) (by @renovate[bot])

  Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>

* chore(deps): update helm release base to v1.30.9 (#44) (by @renovate[bot])

  Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>

* fix: pull Istio charts from blob.istio.io (#45) (by @patrickleet)

  fix: pull Istio charts from blob.istio.io

  Istio is retiring its Google-hosted release artifacts. The chart repo at
  istio-release.storage.googleapis.com/charts now returns 403 AccessDenied,
  so fresh installs of this stack cannot install base, istiod, cni or
  ztunnel. Point all four Releases and the Renovate hints at the new HTTPS
  repository.

  Implements [[tasks/knative-ambient-gateway-api]]


See full diff: [v1.4.2...v1.4.3](https://github.com/hops-ops/istio-stack/compare/v1.4.2...v1.4.3)

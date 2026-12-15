# Changelog

## Unreleased

- Security: bump the `go` directive from `1.27.4` to `1.27.5`, clearing the Go standard library advisories reported by the `Vulnerability Scan` run, and refresh dependencies (`golang.org/x/net` `v0.63.0` → `v0.65.0` for GO-2026-7051, Kubernetes libraries to `v0.37.4`, Ginkgo, OTel, gRPC, Prometheus, etc.). Bump `govulncheck` to `v1.11.0`, `controller-gen` to `v0.23.0`, `kustomize` to `v5.8.3`, `golangci-lint` to `v2.16.0`, and the Docker/devcontainer images to Go `1.27.5`.
- Security: bump `go.opentelemetry.io/otel/*` from `v1.45.0` to `v1.47.0` (and `otelhttp` `v0.69.0` → `v0.70.0`), clearing GO-2026-6974 (`AttributeValueLengthLimit` bypass in `otel/sdk` and `otel/trace`). Also bump the `go` directive to `1.27.4` (matching `golang:1.27` and clearing the `go1.27.0` stdlib advisories introduced by the `k8s.io/*` `v0.37.2` / `controller-runtime` `v0.25.3` / `gateway-api` `v1.7.0` dependency bump), `govulncheck` to `v1.10.0`, and `golangci-lint` to `v2.15.0` for Go 1.27 support (replacing deprecated `ctrl.Result{Requeue: true}` with `RequeueAfter`).
- Security: bump `golang.org/x/net` from `v0.60.0` to `v0.62.0`, and the siblings that release requires (`x/sync` `v0.23.0` → `v0.24.0`, `x/sys` `v0.48.0` → `v0.49.0`, `x/term` `v0.46.0` → `v0.47.0`, `x/text` `v0.42.0` → `v0.43.0`, `x/tools` `v0.49.0` → `v0.51.0`; `x/mod` stayed `v0.41.0`), clearing GO-2026-6866 (CVE-2026-97045) and GO-2026-6860 (CVE-2026-78661) in `golang.org/x/net/html`.
- Security: bump the `go` directive from `1.26.10` to `1.26.11`, clearing GO-2026-6859 in `net/http` (CVE-2026-97054). The image builder `golang:1.27` already resolves to `1.27.4`, which includes the same fix.
- Security: bump the `go` directive from `1.26.9` to `1.26.10` and pin `govulncheck` to `v1.9.0`, clearing GO-2026-6809 in `crypto/x509` (CVE-2026-111943). The image builder `golang:1.27` already resolves to `1.27.3`, which includes the same fix.
- Security: bump the `go` directive from `1.26.7` to `1.26.9` and `golang.org/x/net` from `v0.58.0` to `v0.60.0` (and the `x/mod`, `x/sync`, `x/sys`, `x/term`, `x/text` versions that release requires), clearing the `govulncheck` findings in `net/http`, `net/textproto`, `crypto/tls`, and `html/template`.
- Security: resolve all Dependabot/`govulncheck` findings by upgrading vulnerable transitive dependencies — `golang.org/x/net` `v0.49.0` -> `v0.58.0`, `golang.org/x/text` `v0.33.0` -> `v0.41.0`, `golang.org/x/mod` `v0.32.0` -> `v0.40.0`, `golang.org/x/sys` `v0.42.0` -> `v0.47.0`, `google.golang.org/grpc` `v1.79.3` -> `v1.83.1`, and `github.com/google/cel-go` `v0.26.0` -> `v0.30.0`.
- Security: bump the `go` directive from `1.25.6` to `1.25.14`, picking up the Go standard library fixes in `crypto/tls`, `crypto/x509`, `net/http`, `net/url`, `net/textproto`, `mime`, `encoding/asn1`, and `html/template`.
- Add `.github/dependabot.yml` covering Go modules, GitHub Actions, the Docker base image, and the dev container, with grouped weekly version updates and separately grouped security updates. Major bumps of `k8s.io/*` and `sigs.k8s.io/controller-runtime` are excluded from automation.
- Add `SECURITY.md` with supported versions, private vulnerability reporting, and the dependency/supply-chain policy (remediation SLAs, SHA-pinned actions, alert dismissal rules).
- Add a `Vulnerability Scan` workflow running `govulncheck` on push, pull request, and weekly, covering both dependencies and the pinned Go standard library.
- Fix the failing `Lint` and `Tests` workflows (red on `main` since v0.1.3): extract the Gateway/ListenerSet/HTTPRoute reconciliation out of `reconcileCoreResources` into a new `reconcileNetworking` method, bringing cyclomatic complexity back under the `gocyclo` threshold. Behaviour is unchanged.
- Align `GOLANGCI_LINT_VERSION` in the Makefile (`v2.8.0`) with the version the `Lint` workflow installs (`v2.12.2`), so `make lint` and CI agree.

## v0.1.3

- Add a third networking mode: `spec.networking.listenerSet.parentGateway` makes the operator create and manage a Gateway API `ListenerSet` (gateway.networking.k8s.io/v1) that attaches the instance's listener (hostname + TLS) to a shared Gateway, and points the HTTPRoute at that `ListenerSet` — so the shared Gateway is never patched. Takes precedence over `parentRefs`.
- Upgrade `sigs.k8s.io/gateway-api` from `v1.4.1` to `v1.5.1` (where `ListenerSet` graduated to the standard channel). The `Gateway`/`HTTPRoute` modes still use only GA fields shared by the `1.3.x`/`1.4.x`/`1.5.x` standard CRD bundles, so existing clusters remain supported.
- ListenerSet support is opt-in and auto-detected: the operator only watches/reconciles `ListenerSet` when its CRD is installed, and reports `GatewayReady=False` (reason `ListenerSetCRDMissing`) when an instance requests it on a cluster without the CRD. Requires Gateway API `1.5+` and an implementation such as NGINX Gateway Fabric `2.6+`.
- Extend `make test-gateway-api-compat` to also cover Gateway API `v1.5.1`; ListenerSet specs skip automatically under the `1.3.x`/`1.4.x` bundles.

## v0.1.2

- Upgrade `sigs.k8s.io/gateway-api` from `v1.3.0` to `v1.4.1`.
- Keep the reconciler on the GA `gateway.networking.k8s.io/v1` `Gateway`/`HTTPRoute` field set shared by Gateway API `1.3.x` and `1.4.x`, so clusters on either standard CRD bundle remain supported.
- Add `make test-gateway-api-compat` plus envtest CRD version overrides to exercise the controller against both Gateway API compatibility paths.
- Document that NGINX Gateway Fabric `2.4.x` installation changes such as `snippetsFilters` -> `snippets` apply to the NGF deployment, not to this operator.

## v0.1.1

- Add `spec.networking.gatewayAnnotations` with a default `cert-manager.io/cluster-issuer: letsencrypt-prod-rfc2136`, applied to each per-instance Gateway; users can override or disable by setting a custom map or `{}`.
- Controller now upserts Gateway annotations on reconcile while keeping owner refs and spec in sync.
- Docs refreshed (README, getting-started) to describe the per-instance Gateway behavior, cert-manager default, and how to override it in sample manifests.
- Tests updated to cover default and custom gateway annotations.

## v0.1.0 (initial release)

- ConvexInstance CRD with defaults/validation for backend, dashboard, networking, storage, and maintenance (upgrade strategy).
- Core reconciliation: ConfigMap/Secrets/PVC/Service/StatefulSet with owner refs and status conditions.
- Dashboard Deployment/Service and Gateway API (Gateway/HTTPRoute) wiring with configurable GatewayClass (default `nginx`) and host/TLS support.
- Upgrade flows: in-place and export/import with status conditions for upgrade/export/import progress and cleanup of temporary artifacts.
- Envtest suites covering lifecycle, validation failures, dashboard toggle, Gateway/HTTPRoute creation, and upgrade job flows; unit coverage for config/secret helpers.
- CI: gofmt, govet, golangci-lint, and `make test` with module caching.
- Docs: CRD quick reference, troubleshooting, local kind/minikube guide, RBAC/security notes.

# Changelog

## Unreleased

- Edge Proxy 1.2.1 docs: an account with allowed audiences needs `EDGE_PROXY_TOKEN_PARAMS=audience=<value>`,
  which ScrambleID gives you. Troubleshooting now explains `invalid_target` and `invalid_scope`.
- ScrambleID Edge Proxy 1.2.1: Each consent token is now spent once at ScrambleID, so it works once across every proxy: the `decisions` account needs the scope `consent.spend`. The start log shows the key thumbprint and warns when `EDGE_PROXY_KEY_ID` is another key's thumbprint. Node 24.24.0.
- README: the edge proxy image is only on its release pages. Removed the note that it is also on
  GitHub Container Registry, which customers cannot pull from.
- ScrambleID Edge Proxy 1.2.0: Works with GCP Agent Gateway (the `ext_proc` adapter of `decisions`) and accepts consent tokens on `POST /decisions`. New guide: `customer-gcp-agent-gateway.md`.
- Edge proxy images are now downloaded as a tarball from each version's release page, with `SHA256SUMS`
  and the SBOM. The registry image is no longer published for new versions. Versions up to 1.2.0 stay on
  GitHub Container Registry. The deployment runbook of each new version describes the download.
- ScrambleID Edge Proxy 1.2.0: works with GCP Agent Gateway (the `ext_proc` adapter of `decisions`),
  and accepts consent tokens on `POST /decisions`. New guide: `customer-gcp-agent-gateway.md`. The
  checksums (`SHA256SUMS`: image digest and tarball checksum) come with the delivery bundle, not
  in the version folder.
- Archived the Consent Notification Proxy (callback proxy): its folder moved to
  `archive/callback-proxy/`, unchanged. The edge proxy with `callbacks` on replaces it.
- ScrambleID Edge Proxy 1.0.1: same features and settings as 1.0.0. The offline image tarball and the
  registry image are now the same image, with one digest in `SHA256SUMS`. Use 1.0.1 rather than
  1.0.0, whose tarball and registry image were built separately. The 1.0.1 SBOM will be added here
  shortly.
- Each version now has its own folder with its guides, templates, checksums and SBOM:
  `edge-proxy/releases/<version>/` and `callback-proxy/releases/<version>/`. The top-level `docs/`
  and `deploy/` folders are gone. Use the folder of the version you run. The deployment runbooks
  (edge proxy 1.0.0, callback proxy 1.0.4) now point to these paths; nothing else in them changed.
- Edge proxy 1.0.0: `SHA256SUMS` now also lists the checksum of the offline image tarball.
- ScrambleID Edge Proxy 1.0.0: guides, deployment templates, checksums and SBOM. It does the work of
  both the decision proxy and the callback proxy.
- Consent Notification Proxy 1.0.4: guides, deployment templates, checksums and SBOM.
- Removed the Policy Decision Proxy. The edge proxy replaces it.

# zer0d4y5.github.io

Security research by Elias Hasas ([@zer0d4y5](https://github.com/zer0d4y5)).

The write-ups are published on the [Brickell Technologies blog](https://brickell-tech.com/blog). This site
is a link page, and the old post URLs redirect to the matching articles there.

- [CVE-2026-122311: A Namespaced Kyverno Policy Could Take Over the Cluster](https://brickell-tech.com/blog/kyverno-namespaced-cel-policy-path-traversal-cve-2026-122311)
- [Plus One: Extra Kubernetes Groups in Liqo Peering Certificates (GHSA-rcxf-p9vr-pqpq)](https://brickell-tech.com/blog/liqo-csr-extra-groups-ghsa-rcxf-p9vr-pqpq)
- [Double Booked: Two Pangolin Organizations, One Hostname (GHSA-w92q-9g55-f4r2)](https://brickell-tech.com/blog/pangolin-cross-org-hostname-collision-ghsa-w92q-9g55-f4r2)
- [Prefix Not Found: Pre-Auth RCE in Kestra Behind a Context Path (GHSA-f9fr-gp36-h528)](https://brickell-tech.com/blog/kestra-context-path-auth-bypass-ghsa-f9fr-gp36-h528)
- [One Parser Out of Eleven: Unauthenticated XXE in openHAB's Sonos Binding (GHSA-vcqg-wx36-5j6j)](https://brickell-tech.com/blog/openhab-sonos-binding-xxe-ghsa-vcqg-wx36-5j6j)
- [Bring Your Own State: Immich OAuth Account Takeover (CVE-2026-155284)](https://brickell-tech.com/blog/immich-oauth-state-cookie-account-takeover-ghsa-7j23-rprg-3g5q)
- [CVE-2026-123802: SuperTokens SAML Accepted Assertions Issued to Other Service Providers](https://brickell-tech.com/blog/supertokens-saml-audience-bypass-cve-2026-123802)
- [CVE-2026-91182: OCM's gRPC Broker Authorized One Cluster and Wrote to Another](https://brickell-tech.com/blog/open-cluster-management-grpc-broker-cve-2026-91182)
- [SuperTokens Dashboard Admins Restriction Bypassed With a Query String](https://brickell-tech.com/blog/supertokens-dashboard-admins-query-string-bypass)
- [CVE-2026-110720: A ServiceAccount Name Was Enough to Become Consul Admin](https://brickell-tech.com/blog/consul-k8s-cross-namespace-acl-bypass-cve-2026-110720)
- [FZ-2026-008: Firezone Gateways Trusted the Proxy IPs Clients Sent Them](https://brickell-tech.com/blog/firezone-gateway-proxy-ip-bypass-fz-2026-008)
- [CVE-2026-114615: A Leading Newline Bypassed Authlib's JWT Algorithm Confusion Fix](https://brickell-tech.com/blog/authlib-algorithm-confusion-incomplete-fix-cve-2026-114615)
- [CVE-2026-105937: Reading Another Tenant's Messages Through an Apache Pulsar Shadow Topic](https://brickell-tech.com/blog/apache-pulsar-shadow-topic-cross-tenant-cve-2026-105937)
- [CVE-2026-112947: Reading Past Vite's server.fs Boundary Through a WebAssembly Error](https://brickell-tech.com/blog/vite-wasm-instance-fs-bypass-cve-2026-112947)
- [CVE-2026-110779 and CVE-2026-110780: Two Memory-Safety Bugs in Netatalk's Spotlight RPC](https://brickell-tech.com/blog/netatalk-spotlight-cve-2026-110779-cve-2026-110780)
- [CVE-2026-96615: Cross-Namespace Agent Impersonation in NGINX Gateway Fabric](https://brickell-tech.com/blog/nginx-gateway-fabric-agent-impersonation-cve-2026-96615)
- [CVE-2026-85184: @fastify/middie Auth Bypass With Absolute-Form Requests](https://brickell-tech.com/blog/fastify-middie-auth-bypass-cve-2026-85184)
- [CVE-2026-41992: Incomplete Fix in gzip's LZH Decoder](https://brickell-tech.com/blog/gzip-incomplete-patch-cve-2026-41992)

| Old URL | Redirects to |
|---|---|
| `/posts/middie-cve-2026-85184/` | the @fastify/middie article |
| `/posts/gzip-cve-2026-41992/` | the gzip article |
| `/posts/gzip-lzh-walkthrough/` | the gzip article |

Static HTML, no build step. `.nojekyll` is present so GitHub Pages serves the files as-is.

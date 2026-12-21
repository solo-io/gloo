---
title: Post-quantum cryptography
weight: 60
description: Configure post-quantum key exchange and stopgap certificates.
---

{{< readfile file="static/content/pqc-concepts.md" markdown="true" >}}

## PQC support in Gloo Gateway

The following table shows what you can configure in the latest patch release of each version. The gateway proxy in each version uses a different Envoy version, and the Envoy version decides most of the TLS behavior. Gloo Gateway comes with two sets of images: the standard images, and the FIPS images, whose gateway proxy uses a FIPS 140-3 validated cryptographic module. Unless a row says otherwise, the table describes the standard images. For the FIPS images, see [Use FIPS images](#use-fips-images).

| Capability | 1.20.x | 1.21.x | 1.22.x | 1.23.x |
| --- | --- | --- | --- | --- |
| Hybrid key exchange for clients (L1) | ✅ Opt-in | ✅ Opt-in | ✅ Opt-in | ✅ Opt-in |
| Require hybrid key exchange for clients (L2) | ✅ | ✅ | ✅ | ✅ |
| Hybrid key exchange to Upstreams (L1, L2) | ✅ Opt-in | ✅ Opt-in | ✅ Opt-in | ✅ Opt-in |
| P-384 and RSA-3072 certificates (Stopgap) | ✅ | ✅ | ✅ | ✅ |
| ML-DSA certificates (L3) | ❌ | ❌ | ❌ | ❌ |
| ML-DSA JWT validation (L3) | ❌ | ❌ | ❌ | ❌ |
| Hybrid key exchange on FIPS images | ❌ | ❌ | ❌ | ❌ |
| Pure ML-KEM key exchange (`MLKEM1024`) | ❌ | ❌ | ✅ Standard images only | ✅ Standard images only |
| CNSA 2.0 | ❌ | ❌ | ❌ | ❌ |

By default, the gateway proxy uses only classical key exchange in every version. You must turn on hybrid key exchange, as described in the following sections.

For TLS 1.3, the gateway proxy supports the AES-128-GCM, AES-256-GCM, and ChaCha20-Poly1305 cipher suites. The FIPS images support only the two AES-GCM suites. All of these suites use strong authenticated encryption, so you do not need to configure them. The cipher suite setting applies only to TLS 1.2 and earlier.

## Use hybrid key exchange for clients (L1)

This setup works with the standard images only. With this setup, the gateway offers the hybrid `X25519MLKEM768` group to clients of a Virtual Service that serves HTTPS. Clients that support the hybrid group and TLS 1.3 use it. Clients that do not support it still connect with X25519 or P-256, as long as they shared a group with the gateway before the change. Test the change with your clients before you roll it out, because some old middleboxes fail on the larger TLS ClientHello message of the hybrid group.

Add the `ecdhCurves` field to the `sslConfig.parameters` of the Virtual Service. List the hybrid group first.

{{< highlight yaml "hl_lines=13-18" >}}
apiVersion: gateway.solo.io/v1
kind: VirtualService
metadata:
  name: example
  namespace: gloo-system
spec:
  sslConfig:
    secretRef:
      name: example-com-tls
      namespace: gloo-system
    sniDomains:
    - example.com
    parameters:
      maximumProtocolVersion: TLSv1_3
      ecdhCurves:
      - X25519MLKEM768
      - X25519
      - P-256
  virtualHost:
    domains:
    - example.com
    routes:
    - matchers:
      - prefix: /
      routeAction:
        single:
          upstream:
            name: my-backend
            namespace: gloo-system
{{< /highlight >}}

| Setting | Description |
| --- | --- |
| `sslConfig.parameters.ecdhCurves` | The key exchange groups. The gateway prefers the groups in the order that you list them. If you do not set this field, the gateway uses the Envoy default of `X25519` and `P-256`, which does not include the hybrid group. Gloo Gateway does not validate the group names. A name that Envoy does not know can make Envoy reject the listener. |
| `sslConfig.parameters.maximumProtocolVersion` | The highest TLS version. Use `TLSv1_3` or leave the field unset. If you set `TLSv1_2`, no client can use the hybrid group. |

Each Virtual Service with an `sslConfig` becomes a separate filter chain on the HTTPS listener, selected by SNI. Set the parameters on every Virtual Service that serves HTTPS.

{{% notice warning %}}
Check every group name before you apply it. Gloo Gateway does not validate group names, and an unknown name can make the proxy reject the listener or the Upstream cluster. After a change, check the proxy logs and run `glooctl check`.
{{% /notice %}}

## Require hybrid key exchange for clients (L2)

This setup works with the standard images only. With this setup, the gateway accepts only connections that use the hybrid group for the hostnames of the Virtual Service. Clients that do not support the hybrid group cannot connect. Before you use this setup, make sure that all clients of the Virtual Service support `X25519MLKEM768`, such as current browsers, and clients built with OpenSSL 3.5 or later, or Go 1.24 or later.

Set the hybrid group as the only group. Also set TLS 1.3 as the minimum version, so that the Virtual Service refuses all TLS 1.2 connections, even if you later add cipher suites that do not need a key exchange group.

Add the following parameters to the existing `sslConfig` of the Virtual Service. Keep the `secretRef` and `sniDomains` fields.

```yaml
  sslConfig:
    parameters:
      minimumProtocolVersion: TLSv1_3
      maximumProtocolVersion: TLSv1_3
      ecdhCurves:
      - X25519MLKEM768
```

| Setting | Description |
| --- | --- |
| `sslConfig.parameters.ecdhCurves` | Set `X25519MLKEM768` only. A client that does not offer this group fails the handshake. |
| `sslConfig.parameters.minimumProtocolVersion` | Set `TLSv1_3`. The Virtual Service refuses TLS 1.2 connections, which cannot use the hybrid group. |

To roll out this setup safely, first use the L1 setup and check which group your clients negotiate, as described in [Verify the key exchange group](#verify-the-key-exchange-group).

## Require pure ML-KEM key exchange for clients

This setup works with the standard images only. With this setup, the gateway accepts only connections that use the pure `MLKEM1024` group for the hostnames of the Virtual Service, which CNSA 2.0 requires for key exchange. Few clients support this group. Current browsers do not offer it. Clients that do not offer `MLKEM1024` cannot connect.

In the `sslConfig.parameters` of the Virtual Service, set `MLKEM1024` as the only group, and set TLS 1.3 as the minimum version.

{{< highlight yaml "hl_lines=13-16" >}}
apiVersion: gateway.solo.io/v1
kind: VirtualService
metadata:
  name: example
  namespace: gloo-system
spec:
  sslConfig:
    secretRef:
      name: example-com-tls
      namespace: gloo-system
    sniDomains:
    - example.com
    parameters:
      minimumProtocolVersion: TLSv1_3
      ecdhCurves:
      - MLKEM1024
  virtualHost:
    domains:
    - example.com
    routes:
    - matchers:
      - prefix: /
      routeAction:
        single:
          upstream:
            name: my-backend
            namespace: gloo-system
{{< /highlight >}}

In the FIPS images, the gateway proxy uses only the FIPS-approved groups P-256 and P-384, whatever groups you list.

## Use hybrid key exchange to an Upstream

This setup works with the standard images only. The gateway proxy is the TLS client when it connects to an Upstream over TLS. By default, the proxy uses TLS 1.2 as the maximum version for Upstream connections. With TLS 1.2, the proxy cannot use the hybrid group, even if you list it. To use the hybrid group, set TLS 1.3 as the maximum version and list the hybrid group.

To use the hybrid group, the Upstream server must also support `X25519MLKEM768` and TLS 1.3. For the general Upstream TLS setup, see [Client TLS]({{% versioned_link_path fromRoot="/guides/security/tls/client_tls/" %}}).

{{< highlight yaml "hl_lines=18-23" >}}
apiVersion: gloo.solo.io/v1
kind: Upstream
metadata:
  name: my-backend
  namespace: gloo-system
spec:
  kube:
    serviceName: my-backend
    serviceNamespace: default
    servicePort: 443
  sslConfig:
    secretRef:
      name: my-backend-ca
      namespace: gloo-system
    sni: my-backend.default.svc
    verifySubjectAltName:
    - my-backend.default.svc
    parameters:
      maximumProtocolVersion: TLSv1_3
      ecdhCurves:
      - X25519MLKEM768
      - X25519
      - P-256
{{< /highlight >}}

| Setting | Description |
| --- | --- |
| `sslConfig.parameters.ecdhCurves` | The key exchange groups that the proxy offers to the Upstream, in order of preference. To require the hybrid group (L2), list only `X25519MLKEM768`. |
| `sslConfig.parameters.maximumProtocolVersion` | Set `TLSv1_3`. Without this setting, the proxy uses TLS 1.2 to the Upstream and cannot use the hybrid group. |
| `sslConfig.parameters.minimumProtocolVersion` | For L2, also set `TLSv1_3`. |
| `sslConfig.secretRef` | A TLS Secret with the CA certificate (`ca.crt` key) that the proxy uses to verify the Upstream certificate. Gloo Gateway rejects a generic Secret. To create a TLS Secret with only the CA certificate, run `glooctl create secret tls --name my-backend-ca --namespace gloo-system --rootca ca.crt`. |
| `sslConfig.sni` | The server name that the proxy sends to the Upstream. SNI alone does not verify the identity of the Upstream. |
| `sslConfig.verifySubjectAltName` | The subject alternative names (SANs) that the Upstream certificate must contain. Set this field so that the proxy verifies the identity of the Upstream, not only the CA. |

{{% notice note %}}
An `sslConfig` that gets its certificates from SDS (`sslConfig.sds`) ignores `parameters`, on Virtual Services and on Upstreams. The settings on this page do not apply to it. Use `secretRef` where you need post-quantum key exchange.
{{% /notice %}}

To apply the same settings to every Upstream that does not set its own `parameters`, set a default in the Settings resource. In the Helm values of the `gloo-ee` chart:

```yaml
gloo:
  settings:
    kubeResourceOverride:
      spec:
        upstreamOptions:
          sslParameters:
            maximumProtocolVersion: TLSv1_3
            ecdhCurves:
            - X25519MLKEM768
            - X25519
            - P-256
```

| Setting | Description |
| --- | --- |
| `upstreamOptions.sslParameters` | The default TLS parameters for Upstreams that use TLS. An Upstream that sets its own `sslConfig.parameters` block does not use the default. Gloo Gateway does not merge the two blocks, so repeat every value that you need in the Upstream. |

## Use stopgap certificates

Gloo Gateway does not support ML-DSA certificates. The control plane rejects TLS Secrets with ML-DSA keys. Use larger classical keys instead:

1. Issue your CA certificates, including intermediate CAs, with a P-384 or an RSA-3072 or larger key. [Chrome announced](https://blog.google/security/keeping-https-connections-safe-in-chrome/) that, as of March 15, 2027, it intends to stop trusting CA keys that use ECDSA P-256 in certificate chains to a root in the Chrome Root Store. If you use a public CA, ask it which chain it issues.
2. Issue the server certificates for your Virtual Services with a P-384 or an RSA-3072 or larger key. Store each certificate in a Kubernetes TLS Secret and reference it in the `sslConfig.secretRef` of the Virtual Service, as for any other certificate.
3. If your Upstreams use mTLS, issue the client certificate of the gateway with a P-384 or an RSA-3072 or larger key. Store the certificate and the key as the `tls.crt` and `tls.key` keys of the Secret that the `sslConfig.secretRef` field of the Upstream references.
4. If your clients and Upstreams support P-384 key exchange, prefer it over P-256 when the hybrid group is not used. List `P-384` before `P-256` in the `sslConfig.parameters.ecdhCurves` field of Virtual Services and Upstreams, such as `X25519MLKEM768`, `P-384`, `X25519`, `P-256`. To allow only `P-384` for classical key exchange, remove `X25519` and `P-256` from the list.

Keep the following points in mind:

- **Use one certificate per hostname.** Each `sslConfig` holds one certificate. To serve different certificates on one listener, use separate Virtual Services with different `sniDomains`. You cannot serve two certificates, such as a P-256 and a P-384 certificate, for the same hostname.
- **TLS 1.2 clients with P-384 key exchange only** cannot connect to a Virtual Service that serves a P-256 ECDSA certificate. Use a P-384 ECDSA certificate or an RSA certificate for these clients.

## Use FIPS images

The gateway proxy in the FIPS images uses a FIPS 140-3 validated cryptographic module. To install the FIPS images, see [FIPS Compliant Data Plane]({{% versioned_link_path fromRoot="/installation/advanced_configuration/fips/" %}}). This section describes the TLS behavior of the gateway proxy only.

{{% notice note %}}
No Gloo Gateway build is FIPS validated and post-quantum at the same time. The validated module in the gateway proxy of the FIPS images does not include ML-KEM, so any use of ML-KEM is outside the validated boundary of that module. If you need FIPS, use the FIPS images and the stopgap. If you need post-quantum key exchange, use the standard images. Discuss with your compliance team which requirement comes first.
{{% /notice %}}

In the following patch releases of the FIPS images, the gateway proxy applies a FIPS policy to every TLS connection: 1.20.25, 1.21.16, 1.22.8, 1.23.1, and later. The policy limits each connection to the following algorithms:

| Setting | FIPS image behavior |
| --- | --- |
| TLS versions | TLS 1.2 and TLS 1.3. Upstream connections can use TLS 1.3 without a `maximumProtocolVersion` setting. |
| Key exchange groups | P-256 and P-384 only. No X25519 and no hybrid group. |
| `ecdhCurves` field | Ignored on Virtual Services and Upstreams. The proxy negotiates P-256 with every client that supports P-256, even if you list P-384 first. A client that offers only P-384 gets P-384. |
| Cipher suites | AES-128-GCM and AES-256-GCM only, for TLS 1.2 and TLS 1.3. No ChaCha20-Poly1305. |
| `cipherSuites` field | Ignored. The proxy accepts a TLS 1.2 cipher list but does not apply it, so you cannot remove AES-128 or change the order. A ChaCha20 name in the list is accepted but never used. A TLS 1.3 cipher name in the list makes the proxy reject the update of the listener or the Upstream. The proxy keeps its previous configuration, and the Virtual Service status does not show the rejection, so check the proxy logs. |
| Signature algorithms | The policy decides the signature algorithms. |
| Certificates | RSA and ECDSA P-256 and P-384. |

Earlier patch releases of the FIPS images do not apply this policy. If you run FIPS images, use one of the patch releases in the list, or a later one.

To get as close to the stopgap as possible with FIPS images:

1. Use P-384 or RSA-3072 or larger certificates, as described in [Use stopgap certificates](#use-stopgap-certificates).
2. Configure your clients to offer only P-384 for key exchange, if your clients support that setting. The FIPS images ignore the group list and use P-256 with every client that offers it.

## CNSA 2.0 requirements

Gloo Gateway cannot meet CNSA 2.0:

- Only a CNSA compliance policy can limit TLS 1.3 connections to AES-256, and Gloo Gateway does not expose such a policy. The `sslConfig.parameters.cipherSuites` field applies only to TLS 1.2 and earlier, so the proxy can still negotiate `TLS_AES_128_GCM_SHA256` in TLS 1.3.
- The pure `MLKEM1024` group, which CNSA 2.0 requires for key exchange, is available in the standard images only.
- ML-DSA-87 certificates are not available.
- The FIPS images do not apply the group and cipher suite settings. For the details, see [Use FIPS images](#use-fips-images).

What you can configure in the standard images:

- For TLS 1.2 connections, limit the cipher suites to AES-256-GCM with the `sslConfig.parameters.cipherSuites` field of Virtual Services and Upstreams, such as `ECDHE-ECDSA-AES256-GCM-SHA384` and `ECDHE-RSA-AES256-GCM-SHA384`. Do not add TLS 1.3 cipher names, such as `TLS_AES_256_GCM_SHA384`, to the field: the proxy rejects the update of the listener or the Upstream. The FIPS images ignore this field and keep AES-128 available.
- Require the `MLKEM1024` group, as described in [Require pure ML-KEM key exchange for clients](#require-pure-ml-kem-key-exchange-for-clients).
- Use P-384 or RSA-3072 or larger certificates.

## JWT and JWKS

The gateway validates JWTs that are signed with RSA or ECDSA keys, which identity providers use today. Keep your identity provider on RSA or ECDSA signing keys. Where your requirements ask for SHA-384, use ES384 or RS384 or stronger.

The gateway does not validate JWTs that are signed with ML-DSA. The following known issues apply to the JWT filter of the gateway proxy (the `jwt` option), for example when your identity provider adds an ML-DSA key (`"kty": "AKP"`), or another key type that the gateway does not support, to its JSON Web Key Set (JWKS).

| Key source | Behavior | What to do |
| --- | --- | --- |
| Remote JWKS (`jwks.remote`) | The proxy skips the keys that it cannot use. Tokens that are signed with a supported key still validate. | No action needed. |
| Local JWKS (`jwks.local.key`) with an unsupported key type | Gloo Gateway cannot parse the key set and rejects the JWT configuration. | Use a remote JWKS, or leave unsupported keys out of the local key set. |
| Local PEM public key | Gloo Gateway labels every ECDSA PEM key as `ES256`. | For a P-384 key, use a local JWK with `"crv": "P-384"` and `"alg": "ES384"` instead of PEM. |

JWT and OIDC validation in the external auth server (`extauth` with an AuthConfig) use a different implementation. Test a key set with a new key type in a non-production environment before your identity provider publishes it.

## Encrypt the other connections

Post-quantum key exchange protects only connections that use TLS. The Virtual Service and Upstream settings on this page do not cover internal connections, such as from the gateway proxy to the external auth and rate limit servers. These connections use the defaults of each component. Keep them inside the cluster network, or protect them with a service mesh. A connection without TLS gets no protection from the settings on this page.

## Verify the key exchange group

Check the key exchange of each Virtual Service and Upstream after a change. Run a positive test, which must succeed, and negative tests, which show what the gateway refuses.

### Test with OpenSSL

Use OpenSSL 3.5 or later, which supports the hybrid group. Each command verifies the server certificate against your CA and the hostname, and prints the OpenSSL exit status. Get the address of the proxy with `glooctl proxy address --name gateway-proxy --port https`, and set `$PROXY_ADDRESS` to it.

1. Positive test: connect with the hybrid group only.
   ```sh
   openssl s_client -connect $PROXY_ADDRESS -servername example.com \
     -verify_hostname example.com -CAfile ca.crt -verify_return_error \
     -tls1_3 -groups X25519MLKEM768 -brief </dev/null; echo "exit=$?"
   ```
   The handshake succeeds, the exit status is `0`, and the output names `X25519MLKEM768` as the negotiated group. A failure has several possible causes, such as a wrong SNI, a certificate that does not verify, a FIPS image, or an `sslConfig` that gets its certificate from SDS. Check the error before you change the configuration.

2. Negative test: connect with TLS 1.3 and classical groups only.
   ```sh
   openssl s_client -connect $PROXY_ADDRESS -servername example.com \
     -verify_hostname example.com -CAfile ca.crt -verify_return_error \
     -tls1_3 -groups X25519:P-256:P-384 -brief </dev/null; echo "exit=$?"
   ```
   With the L1 setup, the connection succeeds with a classical group. With the L2 setup, the handshake fails and the exit status is not `0`.

3. Negative test: connect with TLS 1.2.
   ```sh
   openssl s_client -connect $PROXY_ADDRESS -servername example.com \
     -verify_hostname example.com -CAfile ca.crt -verify_return_error \
     -tls1_2 -brief </dev/null; echo "exit=$?"
   ```
   With the L1 setup, the connection succeeds with a classical group. With the L2 setup, the handshake fails, because the minimum version is TLS 1.3.

To test the [pure ML-KEM setup](#require-pure-ml-kem-key-exchange-for-clients), connect with the `MLKEM1024` group only. The handshake succeeds, the exit status is `0`, and the output names `MLKEM1024` as the negotiated group. With this setup, the positive test with `X25519MLKEM768` fails, because the Virtual Service accepts only `MLKEM1024`.

```sh
openssl s_client -connect $PROXY_ADDRESS -servername example.com \
  -verify_hostname example.com -CAfile ca.crt -verify_return_error \
  -tls1_3 -groups MLKEM1024 -brief </dev/null; echo "exit=$?"
```### Test with curl

Use a curl version that is built with OpenSSL 3.5 or later. The verbose output shows the negotiated group in the line that starts with `SSL connection using`. `--connect-to` sends the request to the proxy address and keeps the hostname for SNI and certificate verification. For a numeric IP address, you can use `--resolve example.com:443:<IP>` instead.

```sh
curl -sv --cacert ca.crt --curves X25519MLKEM768 \
  --connect-to example.com:443:$PROXY_ADDRESS https://example.com -o /dev/null 2>&1 | grep "SSL connection"
```

### Check the proxy stats

The gateway proxy counts the handshakes per key exchange group. Use the counters to see how many clients already use the hybrid group before you require it. The counters add up all handshakes since the proxy started, for all hostnames on a listener and for Upstream clusters. To check one change, compare the counters before and after you send new test traffic to the same pod.

1. Pick one pod of the gateway proxy, and port-forward its admin port in a separate terminal.
   ```sh
   kubectl get pods -n gloo-system -l gloo=gateway-proxy
   kubectl port-forward -n gloo-system pod/<gateway-proxy-pod> 19000
   ```

2. Save the key exchange counters.
   ```sh
   curl -s localhost:19000/stats | grep "ssl.curves" > before.txt
   ```

3. Send test traffic to the IP address of that pod, for example with the OpenSSL commands in the previous section.

4. Compare the counters.
   ```sh
   curl -s localhost:19000/stats | grep "ssl.curves" | diff before.txt -
   ```
   Example output, where `<address>` is the listener address:
   ```
   < listener.<address>.ssl.curves.X25519MLKEM768: 12
   > listener.<address>.ssl.curves.X25519MLKEM768: 13
   ```

### Check a backend connection

The OpenSSL and curl tests check the connection from the client to the gateway. To check the connection from the gateway proxy to an Upstream, use the `cluster` counters in the proxy stats.

1. Port-forward the admin port of one gateway proxy pod, and save the counters, as described in [Check the proxy stats](#check-the-proxy-stats).

2. Send requests through that pod to a route that uses the Upstream.

3. Compare the counters of the clusters.
   ```sh
   curl -s localhost:19000/stats | grep "^cluster\..*ssl.curves" | diff <(grep "^cluster\." before.txt) -
   ```
   Example output, where `<cluster>` is the Envoy cluster of the Upstream, such as `kube-upstream_my-backend_gloo-system_default_my-backend_443`:
   ```console
   < cluster.<cluster>.ssl.curves.X25519MLKEM768: 41
   > cluster.<cluster>.ssl.curves.X25519MLKEM768: 42
   ```
   If only a classical counter of the cluster grows, such as `cluster.<cluster>.ssl.curves.X25519`, the connection to the Upstream does not use the hybrid group. Check the maximum version and the group list in the `sslConfig.parameters` of the Upstream, and check that the Upstream supports the hybrid group and TLS 1.3.

The counters grow only when the proxy opens a new TLS connection to the Upstream. The proxy reuses open connections, so a request does not always open a new connection.### Check for a FIPS build

To check whether the gateway proxy runs a FIPS build, read its version string while the port-forward from the previous section runs. The version string ends with `BoringSSL-FIPS` on a FIPS image.

```sh
curl -s localhost:19000/server_info | grep '"version"'
```

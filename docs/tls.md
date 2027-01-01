# TLS

The ingress controller that comes with the MicroK8s [ingress addon](https://canonical.com/microk8s/docs/addon-ingress)
terminates TLS sessions. The ingress exposes hosts that are part of my
personal DNS zone `jgrothe.org`.
Certificates for hosts under that zone are issued by Let's Encrypt and
automatically rotated with cert-manager. A certificate issued by Let's Encrypt
removes the burden of trusting self-signed certificates on clients to enable
encrypted traffic.
cert-manager knows about which certificates to handle based
on specific annotations on `Ingress` resources:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: ingress-abc
  annotations:
    cert-manager.io/cluster-issuer: "letsencrypt-issuer"
spec:
  tls:
    - hosts:
      - "myservice.example.com"
      secretName: myservice-tls

```

The above annotation lets cert-manager know that it should refer to Let's
Encrypt for certificate issuance for hosts defined in `spec.tls[].hosts[]`

## Certificate Rotation

Certificates are rotated by leveraging the Automatic Certificate Management
Environment (ACME) as defined in [RFC 8555](https://www.rfc-editor.org/info/rfc8555/#section-1).
ACME defines a completely autonomous workflow for certificate issuance and
domain validation.
cert-manager serves as the ACME client and triggers a certificate
issuance/renewal. This happens when a certificate approaches its expiration date
by cert-manager triggering an ACME order.

### Challenge Types

To confirm the ownership of domain names specified in the ingress resources,
cert-manager needs to solve a [challenge](https://letsencrypt.org/docs/challenge-types).
There are different types of challenges. The most common one is HTTP-01. However, this
requires some part of the home lab to be publicly accessible, otherwise, there
is no way for Let's Encrypt servers to retrieve an HTTP-01 challenge token.
This leaves DNS-01 as the challenge type of choice.

The basic idea is to put a TXT record under the domain in question. The record
is located at `_acme-challenge.<YOUR_DOMAIN>` and contains a specific value
derived from a token provided by the issuer and a Let's Encrypt account key. The
domain `jgrothe.org` is managed by Cloudflare. cert-manager uses a narrowly
scoped Cloudflare API token saved in the secret `cloudflare-api-token` to handle
the automatic creation of TXT records. It was manually created and needs to have
some [basic permissions](https://cert-manager.io/docs/configuration/acme/dns01/cloudflare/#api-tokens)
to correctly interact with the Cloudflare API. The This is defined as part of the
`ClusterIssuer` resource in [infrastructure/config](../infrastructure/config/base/issuer.yaml).

> [!NOTE]
> **TXT cleanup:** Let's Encrypt will reject DNS responses when they become too big.
> cert-manager should remove records after a finished challenge.

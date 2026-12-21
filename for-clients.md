# Post-Quantum Web PKI for Clients Beyond Browsers

[Merkle Tree Certificates](https://github.com/ietf-plants-wg/merkle-tree-certs) (MTCs), the post-quantum solution for the Web PKI, are designed to support browser needs: transparency enforcement and taking advantage of an update channel to optimize certificates. However, non-browser clients often have less infrastructure to lean on, but also simpler needs.

To accommodate this, MTCs were designed to allow clients to be able to be compatibly support only a subset of the functionality. This subset is directly analogous to how X.509 certificates work today. Non-browser clients can start, if not stay, at that subset. This document is a guide for such clients to navigate MTCs and the post-quantum transition in general.

A minimal post-quantum-ready client should:

* Support [standalone-only](#standalone-certificates) MTC verification, requiring [only a CA cosignature](#ca-only-cosigner-policy)
* Connect trusted roots to the TLS stack, to [signal supported CAs](#trust-anchor-ids) to the server
* Support [embedded post-quantum opt-out certificates](#downgrade-protection)
* Be prepared to [remove or deactivate legacy roots](#managing-trust-anchors) once the server ecosystem is ready

## Merkle Tree Certificates

An MTC certificate is just an X.509 certificate. The TBSCertificate still encodes information about the subject (DNS names and public key), and the signature value still authenticates the TBSCertificate. The CA can still be described by an X.509 certificate, typically a certificate in your trusted roots.

Where MTCs differ is that the signature value does not directly sign the TBSCertificate with the CA public key. Instead, it contains:

* An [inclusion proof](https://www.ietf.org/archive/id/draft-ietf-plants-merkle-tree-certs-09.html#name-subtree-inclusion-proofs) to some [subtree](https://www.ietf.org/archive/id/draft-ietf-plants-merkle-tree-certs-09.html#name-subtrees) of the Merkle Tree
* Zero or more [cosignatures](https://www.ietf.org/archive/id/draft-ietf-plants-merkle-tree-certs-09.html#name-cosigners) over the subtree hash

[Verifying](https://www.ietf.org/archive/id/draft-ietf-plants-merkle-tree-certs-09.html#name-verifying-certificate-signa) this “signature” has two core steps:

1. [Evaluate](https://www.ietf.org/archive/id/draft-ietf-plants-merkle-tree-certs-09.html#name-evaluating-a-subtree-inclus) the inclusion proof to get a subtree hash. This is a purely local computation.
2. Check the subtree hash is authentic and meets the client’s requirements.

MTC’s flexibility comes from the second step. The specification discusses checking hashes against predistributed [landmarks](https://www.ietf.org/archive/id/draft-ietf-plants-merkle-tree-certs-09.html#name-landmark-tree-sizes) or some [cosigner policy](https://www.ietf.org/archive/id/draft-ietf-plants-merkle-tree-certs-09.html#name-trusted-cosigners), but the baseline support needed for a client is just standalone-only verification, which requires only a minimal CA-only cosigner policy comparable to what clients do today.

### Standalone Certificates

MTC has two certificate profiles: [standalone certificates](https://www.ietf.org/archive/id/draft-ietf-plants-merkle-tree-certs-09.html#name-standalone-certificates-2), based on checking cosignatures, and much smaller [landmark-relative certificates](https://www.ietf.org/archive/id/draft-ietf-plants-merkle-tree-certs-09.html#name-landmark-relative-certificat), based on extra predistributed information in the client.

Landmark-relative certificates are interesting to browsers, who already have out-of-band [update mechanisms](https://chromium.googlesource.com/chromium/src/+/main/components/component_updater/README.md), but they are optional. Every server will deploy *at least* a standalone certificate. (Even browsers can’t be guaranteed up-to-date.)

This means a non-browser client can implement standalone-only verification and be fully compatible. A client should never receive a landmark-relative certificate unless it specifically signals support in TLS. Like regular X.509 certificates, a standalone MTC can be verified with only the CA certificate. No side information is needed. When reading the specification, a standalone-only verifier corresponds to one with [no trusted subtrees](https://www.ietf.org/archive/id/draft-ietf-plants-merkle-tree-certs-09.html#name-trusted-subtrees), so the corresponding [verification step](https://www.ietf.org/archive/id/draft-ietf-plants-merkle-tree-certs-09.html#name-verifying-certificate-signa) is skipped.

A non-browser client *could* [implement landmark distribution](https://github.com/rustls/upki/issues/304), but this is purely optional.

### CA-Only Cosigner Policy

Standalone certificates authenticate their subtrees with one or more cosignatures. Verifiers have some flexibility to pick their own [cosigner policy](https://www.ietf.org/archive/id/draft-ietf-plants-merkle-tree-certs-09.html#name-trusted-cosigners). This flexibility is designed to support browsers who enforce transparency requirements. For example, [Chrome’s policy](https://googlechrome.github.io/chromerootprogram/cqrp/policy/#245-criteria-for-chrome-usability) looks for a CA cosignature and an independent mirror cosignature. This is directly analogous to the current [Chrome Certificate Transparency (CT) policy](https://googlechrome.github.io/CertificateTransparency/ct_policy.html).

Today, non-browser clients typically do not check CT. CT log artifacts in the certificate are just ignored. Analogously, non-browser MTC clients can implement a minimal cosigner policy: require a cosignature from the issuing CA and ignore all other cosignatures.

This policy can be implemented with only the CA certificate. Adding basic MTC support to an X.509 stack is then as simple as supporting a slightly different signature algorithm.

While, in principle, a non-browser client *could* enforce a mirroring cosigner policy, doing so adds complexities and interoperability risks, especially if the client is unupdated for a long time. At this time, most non-browser clients are recommended to stick to the CA-only policy. Implementors looking to require additional cosignatures should work with [the broader community](https://groups.google.com/a/chromium.org/g/mtcs) for guidance.

## Trust Anchor IDs

Supporting some CA is only useful if servers know to send the client those certificates. Servers will need to support many kinds of clients, including legacy and post-quantum clients, so they need sufficient ClientHello signals to pick the appropriate certificates.

The most robust and future-proof way to signal Merkle Tree CA support is with [TLS Trust Anchor IDs](https://www.ietf.org/archive/id/draft-ietf-tls-trust-anchor-ids-08.html). The server deployment guide discusses [some challenges for servers](https://github.com/tlswg/tls-trust-anchor-ids/blob/main/certificate-agility.md#tls-trust-anchor-ids) in transitioning to post-quantum certificates without it.

Trust Anchor IDs use short identifiers to name individual CAs or a group of CAs. The simplest deployment for a client is to simply send one ID for each supported CA. In a Merkle Tree CA, the ID can be [extracted from the root certificate](https://www.ietf.org/archive/id/draft-ietf-tls-trust-anchor-ids-08.html#name-pkix-distinguished-name) without additional configuration.

More complex clients might send [IDs that represent groups of CAs](https://www.ietf.org/archive/id/draft-ietf-tls-trust-anchor-ids-08.html#name-trust-anchor-groups) or [signal landmark-relative certificates](https://www.ietf.org/archive/id/draft-ietf-plants-merkle-tree-certs-09.html#name-landmark-relative-certificat), but these are optional.

## Downgrade Protection

Once a client implements MTC support and trusts MTC CAs, it can accept post-quantum certificates from web servers. Unfortunately, this is only half the battle. Merely adding post-quantum certificate support does *not* secure the connection.

As long as the client trusts *even one* legacy CA, an attacker that can compromise legacy keys can forge a certificate for any website. Even if the website doesn’t use the legacy CA and has no legacy certificates at all, all CAs can broadly sign for all websites.

This presents a challenge: removing support for legacy CAs will break any sites that still rely on them, but waiting for the slowest 0.01% to move will leave early adopters unprotected for years if not decades.

For browsers, the short-term strategy is a post-quantum variant of [HSTS](https://www.rfc-editor.org/info/rfc6797/). The durable strategy is to transition legacy sites to embed [“post-quantum opt-out certificates”](https://www.ietf.org/archive/id/draft-davidben-lamps-turducken-certs-03.html). The short-term strategy is probably not attainable for most non-browser clients, but clients should prepare for the long-term “post-quantum opt-out certificate” strategy.

### Protecting Individual Websites

To quickly protect as many sites as possible, browsers will likely deploy [post-quantum variations](https://datatracker.ietf.org/doc/draft-sheffer-tls-pq-hsts/) on [HSTS](https://www.rfc-editor.org/info/rfc6797/), either via a static list of post-quantum sites, a dynamically-discovered header, or both. This is attractive because it works without changing legacy servers, but it will likely be infeasible for most non-browser clients and the long tail of servers:

* A static list must be shipped in every enforcing client and quickly [updated for removals](https://hstspreload.org/removal/) in case of site operator mistakes. As the number of post-quantum sites grows, an uncurated list will become too big for browsers to ship, much less non-browsers, while a curated list means some otherwise post-quantum sites will not be protected.

* A stateful, dynamic mechanism is also likely out of reach for most non-browsers. Command-line tools are often stateless. State cannot generally be pushed to low-level TLS libraries and can have [privacy implications](https://webkit.org/blog/8146/protecting-against-hsts-abuse/). Dynamic mechanisms also do not protect the first visit to a website.

These strategies can still be appropriate for clients that speak to a limited set of servers, such as the mobile app for some particular service. TLS and HTTP libraries should consider options to configure post-quantum authentication for some set of sites, so that those clients can configure themselves.

Still, it’s likely that most non-browser clients would be unable to participate in this stage, especially general-purpose ones that talk to a wide range of services. For a durable solution, clients should prepare for the next, more robust stage of the transition:

### Post-Quantum Opt-Out Certificates

For durable post-quantum security, all clients need to [remove the legacy CAs](#preparing-for-legacy-ca-removal). But this is only possible when all servers have certificates issued by a post-quantum CA. It is impractical for the slowest 0.01% of websites to be [post-quantum-capable](https://github.com/tlswg/tls-trust-anchor-ids/blob/main/certificate-agility.md) before *any* websites are post-quantum-secure.

However, it is sufficient to reach a state where:

* Post-quantum servers have a post-quantum TLS key, signed by a trusted post-quantum CA
* Legacy servers still use a legacy TLS key, *but* still signed by a trusted post-quantum CA
* Relying parties allow post-quantum or legacy TLS keys, but only trust post-quantum CAs

The certificate served by legacy servers is a *post-quantum opt-out certificate*. It is a post-quantum-secure signal that *this* service is not yet ready to be post-quantum secure. To keep legacy servers working with their own legacy clients, the post-quantum opt-out must be [embedded in a classical certificate](https://www.ietf.org/archive/id/draft-davidben-lamps-turducken-certs-03.html).

On the server ecosystem side, we have some hope of completing this transition quickly if the CAs automatically embed post-quantum opt-outs in legacy certificates when they renew. Once this is done, clients can drop the legacy CAs and protect post-quantum sites without needing extra state or large lists.

This is the transition path that non-browsers (and browsers) should target. To prepare for this, clients should implement support for [FOWL Certificates](https://www.ietf.org/archive/id/draft-davidben-lamps-turducken-certs-03.html) (Fitting Other Witnesses in Legacy Certificates) to extract the opt-out signal. Then, once the server ecosystem has transitioned and browsers have removed classical CAs, non-browser clients can [ship a matching change](#preparing-for-legacy-ca-removal).

## Managing Trust Anchors

Finally, support for all these client capabilities does nothing if not configured with a concrete set of trusted CAs, known as *trust anchors*. These are sometimes also called root certificates. The exact choice of trusted anchors is out of scope for this document. Many browsers and operating systems maintain root programs that curate and set policies on CAs (e.g. [Apple](https://github.com/apple/apple-root-program), [Chrome](https://googlechrome.github.io/chromerootprogram/), [Microsoft](https://learn.microsoft.com/en-us/security/trusted-root/), [Mozilla](https://wiki.mozilla.org/CA)).

### Representing Trusted Anchors

Once a set of CAs is chosen, they must be represented in the application. While browsers often have [complex configuration](https://chromium.googlesource.com/chromium/src/+/main/net/cert/root_store.proto), many non-browser client applications simply collect a list of certificates. These certificates may be PEM files in [some directory](https://docs.openssl.org/3.2/man3/SSL_CTX_load_verify_locations/) or APIs that take [a list of certificates](https://pkg.go.dev/crypto/x509#CertPool.AddCert).

MTCs are compatible with this certificate-based representation. There is an [X.509 certificate representation](https://www.ietf.org/archive/id/draft-ietf-plants-merkle-tree-certs-09.html#name-representing-certification-) for an MTC CA, just as with a conventional X.509 CA. When used to represent a trust anchor, a CA certificate’s issuer and signature are superfluous. Legacy trust anchors are often self-signed, but an MTC CA will typically be [unsigned](https://www.rfc-editor.org/info/rfc9925/) to save bytes. (See [RFC 9925](https://www.rfc-editor.org/info/rfc9925/) for more discussion on this.)

This means that, once the underlying X.509 implementation supports MTCs, an application should be able to reuse all of its existing trust anchor configuration pathways for MTC CAs. Broader architectural changes are not necessary.

### Updating Trust Anchors

Clients are *strongly* recommended to make sure their trust anchors are updatable. The Web PKI contains CAs operated by third-party operators. Such a PKI has to handle unpredictable incidents including:

* A CA’s key or infrastructure was found to be compromised or [weak](https://blog.google/security/protecting-chrome-and-android-users-from-compromised-emudhra-intermediate-ca-certificates/)
* A CA operator was found to be untrustworthy
* A cryptographic algorithm was found to be weak

Mitigating such incidents ultimately requires reconfiguring the client. If some CA operator or key is compromised, the client *must* somehow distrust that CA key to restore security. With third-party CAs, these incidents are unpredictable and cannot be avoided ahead of time. This means every client that uses the Web PKI must have a trust anchor update plan to remain secure. For example, a browser’s [component updater](https://chromium.googlesource.com/chromium/src/+/main/components/component_updater/README.md), more frequent [operating system updates](https://packages.debian.org/stable/ca-certificates), or [upki](https://github.com/rustls/upki).

This need has always been present, but it is particularly pronounced for the post-quantum transition:

* When the ecosystem is ready, post-quantum clients will need to take an update to remove legacy CAs. Until this happens, they are not post-quantum-secure. See discussion [below](#preparing-for-legacy-ca-removal).
* As post-quantum CA keys [rotate](https://googlechrome.github.io/chromerootprogram/cqrp/policy/#263-ca-cosigner-key-lifecycle-and-rotation), stale clients may fall behind.

As clients reevaluate their PKIs for the post-quantum transition, this is an ideal time to also think about how to update.

Note that, although it is important for post-quantum Web PKI clients to update their trust anchors, realistically, *some* out-of-date clients will exist. As PKI incidents go unmitigated in these clients, they will become increasingly insecure. Still, servers often need to keep working with these insecure clients. Provided these clients [implement trust anchor IDs](#trust-anchor-ids) and older CA keys continue to issue certificates, a server can continue to support them indefinitely by [configuring multiple certificates](https://github.com/tlswg/tls-trust-anchor-ids/blob/main/certificate-agility.md), from both the old and new iterations of the PKI.

This, in turn, means if a client cannot be *sure* it will *always* be up-to-date and wishes to remain functional (albeit insecure) when very out-of-date, trust anchor IDs are particularly important to leave *some* rescue path available.

### Preparing For Legacy CA Removal

Finally, clients must plan ahead for how they will remove legacy CAs, once the server ecosystem is ready.

As [discussed above](#downgrade-protection), if the client trusts even *one* legacy CA, the attacker has a path in. Removing legacy CAs will not be practical immediately. Once every server has *either* deployed a post-quantum MTC *or* been automatically upgraded to a [post-quantum opt-out certificate](#post-quantum-opt-out-certificates), browsers will update their root stores to remove legacy Web PKI CAs. At this point, non-browser clients must *each* make the same change to also be protected.

How to do this will vary by application. For some applications, this may be shipping a new binary, e.g. if the roots are shipped with the binary. Other applications may get their trust anchors from the platform, such as [various default file paths](https://cs.opensource.google/go/go/+/refs/tags/go1.27.5:src/crypto/x509/root_linux.go) on Unix-like platforms, [language-specific packages](https://pypi.org/project/certifi/), or certificate verification APIs on [Android](https://developer.android.com/reference/javax/net/ssl/X509TrustManager), [macOS](https://developer.apple.com/documentation/security/sectrustevaluatewitherror\(_:_:\)?language=objc), or [Windows](https://learn.microsoft.com/en-us/windows/win32/api/wincrypt/nf-wincrypt-certgetcertificatechain). In these cases, the platform should make plans.

Although removal is risky for backwards compatibility, it is important to emphasize: *As long as the client trusts any legacy CA, it is vulnerable to legacy cryptography.* A client that cannot reach this final stage has gained nothing from post-quantum certificate support.

#### Unix-like Platforms

The [default file paths](https://cs.opensource.google/go/go/+/refs/tags/go1.27.5:src/crypto/x509/root_linux.go) on Unix-like platforms warrant special discussion. As these files are consumed by a wide range of software, distributions may be concerned about a mix of post-quantum and legacy client software both looking at the same paths. If legacy CAs are removed, this will protect post-quantum software, but it will break legacy software that cannot even parse the post-quantum CAs. If legacy CAs remain, legacy software will keep working, but post-quantum software will remain unprotected.

Distributions will need to decide on conventions for client software to navigate this. Possibilities include:

* Distributions might make sure all distribution-packaged software is ready, and decide to *only* support post-quantum-capable software consuming those file paths. Completing the transition is then straightforward.

* Distributions might decide (e.g.) `/etc/ssl/certs` will forever be the legacy trust anchor set, and that post-quantum trust anchors go in a separate (e.g.) `/etc/ssl/pq-certs` path. Initially, the new directory will contain legacy and post-quantum CAs. After the flag date, legacy CAs are removed from `/etc/ssl/pq-certs`. This path is only viable if post-quantum clients not only know to look in `/etc/ssl/pq-certs` but also *ignore* `/etc/ssl/certs` if `/etc/ssl/pq-certs` is present.

* Distributions might decide they will keep legacy CAs configured, but push some separate revocation signal (e.g. via [upki](https://github.com/rustls/upki)) to make them effectively removed. For this to work, post-quantum clients must know to check this signal, while legacy clients must all ignore it.

In all of these cases, the distribution is introducing a new convention for clients that consume their default file paths. These conventions must be set early enough that software has time to prepare.

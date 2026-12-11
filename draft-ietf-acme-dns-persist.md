---
title: "Automated Certificate Management Environment (ACME) Challenge for Persistent DNS TXT Record Validation"
abbrev: "ACME Persistent DNS Challenge"
category: std
submissionType: IETF
docname: draft-ietf-acme-dns-persist-latest
ipr: trust200902
area: "Security"
workgroup: "Automated Certificate Management Environment"
keyword:
 - acme
 - dns
 - validation
 - persistent

venue:
  group: "Automated Certificate Management Environment"
  type: "Working Group"
  mail: "acme@ietf.org"
  arch: "https://mailarchive.ietf.org/arch/browse/acme/"
  github: "ietf-wg-acme/draft-ietf-acme-dns-persist"

author:
 -
   name: "Shiloh Heurich"
   org: Fastly
   email: "sheurich@fastly.com"
 -
   name: "Henry Birge-Lee"
   org: "Crosslayer Labs, Inc."
   email: "henry@crosslayerlabs.com"
 -
   name: "Michael Slaughter"
   org: "Amazon Trust Services"
   email: "slghtr@amazon.com"

informative:
  FIPS180-4:
    title: "Secure Hash Standard (SHS)"
    author:
      org: "National Institute of Standards and Technology (NIST)"
    date: 2015-08
    seriesinfo:
      "FIPS PUB": "180-4"
    target: https://doi.org/10.6028/NIST.FIPS.180-4
  birgelee-sc082-security:
    title: "Security of SC-082 Redux"
    author:
      -
        ins: H. Birge-Lee
        name: Henry Birge-Lee
        org: "Princeton University"
    date: 2025
  cabf-br:
    title: "Baseline Requirements for the Issuance and Management of Publicly-Trusted TLS Server Certificates"
    target: https://cabforum.org/baseline-requirements-documents/
    date: 2025

--- abstract

This document specifies "dns-persist-01", an Automated Certificate Management Environment (ACME) challenge that verifies domain or IP address control using a persistent DNS TXT record. The record identifies a certification authority (CA) and binds validation to an ACME account. It can be published before certificate requests and reused without per-request DNS changes, including when different parties perform DNS publication and ACME operation. Use under a certificate policy or trust program remains subject to that policy's requirements.

--- middle

# Introduction {#introduction}

The Automated Certificate Management Environment (ACME) protocol {{!RFC8555}} defines mechanisms for automating certificate issuance and domain validation. For a new "http-01" or "dns-01" challenge, the ACME client publishes a response derived from a per-challenge token. Preparing that response can be difficult when the client cannot promptly update the domain's HTTP or DNS infrastructure.

Examples include:

- Edge compute and multi-tenant hosting platforms where the entity managing the DNS zone is distinct from the tenant subscribing to the certificate.
- Organizations that wish to prepare DNS validation records before later certificate requests.
- Environments with strict change management processes where DNS modifications require approval workflows.
- Deployments requiring repeated wildcard issuance without repeated DNS changes.
- Internet of Things (IoT) deployments where devices may not be able to host an HTTP service or coordinate DNS updates during challenge fulfillment.

This document defines a new ACME challenge type, "dns-persist-01". This method proves control over a fully qualified domain name (FQDN) by confirming the presence of a persistent DNS TXT record containing certification authority (CA) and account identification information. Because the record's value is derived from account, domain, and CA parameters rather than from a per-challenge token, the record can be published before any certificate request and by a party other than the ACME client (see {{pre-provisioning-records}}).

The record format is based on the "issue-value" syntax of Certification Authority Authorization (CAA) records {{!RFC8659}}, incorporating an `issuer-domain-name` and a mandatory `accountdigest` parameter whose value is defined in {{validation-record-format}}. The `accountdigest` parameter carries a hash-algorithm identifier and an account-binding digest; it does not contain a Uniform Resource Identifier (URI). The ACME account URL remains an input to the digest.

## Policy Applicability {#robustness-and-alignment}

The dedicated label and the account binding do not by themselves establish compliance with a CA's certificate policy or applicable trust program requirements. Those requirements determine whether the method is permitted and which additional controls apply.

# Conventions and Definitions {#conventions-and-definitions}

{::boilerplate bcp14-tagged}

**DNS TXT Record Persistent DCV Domain Label**
:   The label "_validation-persist" as specified in this document. In this term, DCV means domain control validation.

**Authorization Identifier (`A`) and Record Domain (`R`)**
:   For a `dns` authorization, `A` is the authorization object's `identifier.value` (with any `*.` wildcard prefix already removed per {{!RFC8555}}, Section 7.1.3), and `R` is the domain name at which the persistent TXT record is provisioned and queried (`_validation-persist.<R>`). By default `R` equals `A`; when `ancestorDomain` is supplied in the challenge response ({{selecting-ancestor-domain}}), `R` is that proper ancestor of `A`. For an `ip` authorization ({{ip-address-validation}}), `R` is the normalized Reverse Zone Domain Name queried at `_ip-validation-persist.<R>`.

**Validation Domain Name**
:   The domain name that the CA queries for the validation TXT record. For `dns` identifiers, it is formed by prepending the DNS TXT Record Persistent DCV Domain Label to the record domain `R` (`_validation-persist.<R>`). For `ip` identifiers ({{ip-address-validation}}), it is formed by prepending `"_ip-validation-persist"` to the normalized Reverse Zone Domain Name `R` (`_ip-validation-persist.<R>`, see {{ip-reverse-zone-mapping}}).

    This term follows the precedent set by {{!RFC8555}}, Section 8.4, which uses "validation domain name" for the analogous `_acme-challenge.<FQDN>` label in the dns-01 challenge. This document avoids the term "Authorization Domain Name" because the CA/Browser Forum Baseline Requirements {{cabf-br}} define it as the FQDN used to obtain authorization, without any label prepended.

**Issuer Domain Name**
:   A domain name disclosed by the CA in Section 4.2 of the CA's Certificate Policy and/or Certification Practices Statement to identify the CA for the purposes of this validation method.

    The directory and challenge-object fields that carry Issuer Domain Names, and their relationship to `caaIdentities`, are defined in {{directory-issuer-domain-names}} and {{challenge-object}}.

**Validation Data Reuse Period**
:   The period during which a CA may rely on validation data, as defined by the CA's practices and applicable requirements.

**persistUntil**
:   An optional parameter in the validation record that specifies the timestamp after which CAs no longer consider the validation record valid for new validation attempts. The value MUST be a base-10 encoded integer representing a UNIX timestamp (the number of seconds since 1970-01-01T00:00:00Z ignoring leap seconds). Client pre-flight guidance appears in {{client-implementation-guidelines}}.

This document follows {{!RFC8555}} in attributing DNS provisioning actions to the ACME client. A DNS action attributed to the client MAY instead be performed by another party acting on behalf of the domain owner, such as a DNS operator. This permission does not extend to a requirement that explicitly involves an ACME message exchange or the account's private key. {{pre-provisioning-records}} describes the values such a party needs. Requirements on the content of `_validation-persist` records apply to the published record regardless of which party publishes it.

# The "dns-persist-01" Challenge {#dns-persist-01-challenge}

The `dns-persist-01` challenge demonstrates control using a TXT record at the Validation Domain Name. The record identifies the CA and requesting account and can be reused for later validations.

## Challenge Object {#challenge-object}

In addition to the common challenge object fields defined in {{!RFC8555}}, Section 8 (including the optional `validated` and `error` fields), the challenge object for "dns-persist-01" contains the following fields:

- **type** (required, string): The string "dns-persist-01"
- **url** (required, string): The URL to which a response can be posted
- **status** (required, string): The status of this challenge
- **issuerDomainNames** (required, array of strings): A list of one or more Issuer Domain Names. The client MUST choose one of these domain names to include in the DNS TXT record. The challenge is successful if a valid TXT record is found that uses any one of the provided domain names.

  Each string in the array MUST be a domain name that complies with the following normalization rules:

  1.  The domain name MUST be represented in A-label format (Punycode, {{!RFC5890}}).
  2.  All characters MUST be lowercase.
  3.  The domain name MUST NOT have a trailing dot.

  The server MUST ensure the array is not empty. Servers MUST NOT send more than 10 Issuer Domain Names. This limit serves as a practical measure to prevent denial-of-service vectors against clients. Clients MUST consider a challenge malformed if the `issuerDomainNames` array is empty or if it contains more than 10 entries, and MUST reject such challenges. Each domain name MUST NOT exceed 253 octets in length.

The following shows an example challenge object:

~~~json
{
  "type": "dns-persist-01",
  "url": "https://ca.example/acme/chall/5678",
  "status": "pending",
  "issuerDomainNames": ["authority.example", "ca.example.net"]
}
~~~
{: #fig-challenge-object title="Example dns-persist-01 Challenge Object"}

## Directory Metadata for Issuer Domain Names {#directory-issuer-domain-names}

A CA offering the `dns-persist-01` challenge type MUST advertise an `issuerDomainNames` array in the `meta` object of its directory ({{!RFC8555}}, Section 7.1.1). This directory-level array lets a client discover Issuer Domain Names before opening any authorization, so it can pre-provision `_validation-persist` records per {{pre-provisioning-records}} without an interactive order.

The directory `issuerDomainNames` array MUST use the same normalization and length rules as the challenge object's `issuerDomainNames` array ({{challenge-object}}): each entry MUST be a lowercase A-label domain name with no trailing dot and MUST NOT exceed 253 octets. The array MUST NOT be empty and MUST NOT contain more than 10 entries.

For each `dns-persist-01` challenge object the CA issues, the CA MUST satisfy these requirements across the directory `issuerDomainNames` array, the challenge object's `issuerDomainNames` array, and, when advertised, the directory `caaIdentities` array ({{!RFC8555}}, Section 7.1.1; this document does not require a CA to advertise `caaIdentities`, as a CA that does not perform CAA validation has no names to disclose there):

- **Directory baseline in every challenge:** Every value in the directory `issuerDomainNames` array MUST appear in the challenge's `issuerDomainNames` array. A client that pre-provisions a record using a directory-advertised name can therefore use that name to satisfy the `issuer-domain-name` requirement of later `dns-persist-01` challenges from that CA while the name remains advertised, subject to the stability requirement and migration-period guidance in {{pre-provisioning-records}}.
- **Challenge-specific additions:** The challenge's `issuerDomainNames` array MAY include values beyond the directory `issuerDomainNames` array while remaining within the 10-entry maximum in {{challenge-object}}, so a CA can offer challenge-specific names in addition to its pre-provisioning baseline.
- **Consistency with `caaIdentities`:** If the CA advertises `caaIdentities`, every value in the challenge's `issuerDomainNames` array MUST also appear in `caaIdentities`. This prevents a CA that participates in CAA validation from accepting an `issuer-domain-name` it has not also disclosed through `caaIdentities`.

For these subset comparisons, the CA MUST compare `caaIdentities` values, when advertised, after applying the same lowercase A-label and trailing-dot rules used for `issuerDomainNames`.

CA disclosure identifies the Issuer Domain Names a CA recognizes; it does not establish that each name is recognized by only one CA. For example, {{!RFC8657}}, Section 5.4, discusses a parent CA and a subsidiary that recognize a shared name and requires account URIs to be unambiguous within the relevant recognition scope. The `issuer-domain-name` check therefore does not replace the account-binding check in {{verification-procedure}}.

A client MUST treat a missing or nonconforming directory `issuerDomainNames` array as unavailable for pre-provisioning. A missing or nonconforming `caaIdentities` array does not affect pre-provisioning; it only makes the `caaIdentities` comparison unavailable. A client MAY still process an interactive `dns-persist-01` challenge. When the directory `issuerDomainNames` array is available, the client MUST consider a challenge malformed if any value in the directory `issuerDomainNames` array is absent from the challenge's `issuerDomainNames` array. When `caaIdentities` is available, the client MUST consider a challenge malformed if any value in the challenge's `issuerDomainNames` array is absent from `caaIdentities`.

# Challenge Response and Verification {#challenge-response-and-verification}

To respond to the challenge, the ACME client ensures that a DNS TXT record is provisioned at the Validation Domain Name of the domain being validated. Let `A` be the domain name in the `identifier.value` field of the ACME authorization object ({{!RFC8555}}, Section 7.1.4). For wildcard authorizations, `A` has the `*.` prefix removed per {{!RFC8555}}, Section 7.1.3. Let `R` be the FQDN whose Validation Domain Name the CA queries (the "domain being validated"). By default, `R` is `A`. When validating a subdomain or deeper wildcard authorization using a persistent record at a parent domain ({{subdomain-certificate-validation}}), `R` is the ancestor domain selected by the client. The Validation Domain Name is formed by prepending the label "_validation-persist" to `R`.

For example, if `R` is "example.com", the Validation Domain Name is "_validation-persist.example.com".

The client indicates it is ready for validation by POSTing a JSON response object to the challenge URL ({{!RFC8555}}, Section 7.5.1):

- To validate at the authorization's own identifier (`R = A`), the client POSTs an empty JSON object (`{}`).
- To validate against a persistent record provisioned at a proper ancestor of `A`, the client includes the optional `ancestorDomain` field (string) in the response payload (e.g., `{"ancestorDomain": "example.com"}`), setting `R` to that ancestor domain subject to the requirements in {{subdomain-certificate-validation}}.

The `ancestorDomain` field is defined only for the client's challenge response payload; the server does not add `ancestorDomain` to the challenge object resource ({{challenge-object}}). The first valid challenge-response POST accepted for a challenge fixes `R` for that validation attempt. While that attempt is outstanding (`pending` after acceptance or `processing`), a repeated POST carrying the identical `ancestorDomain` value (or identical `{}`) is idempotent. A CA MUST reject with an HTTP `malformed` error ({{!RFC8555}}, Section 6.7) any POST to an accepted `pending`, `processing`, or already-finalized challenge that attempts to change, add, or remove `ancestorDomain`. The CA MUST NOT overwrite the domain `R` associated with an in-flight or completed validation attempt. When the CA receives a challenge-response POST to a challenge that is already `valid` or `invalid`, it starts no new validation attempt and changes neither `R` nor the challenge state. The CA's response to such a POST is otherwise as specified in {{!RFC8555}}.

## Validation Record Format {#validation-record-format}

The RDATA of this TXT record MUST fulfill the following requirements:

1.  The RDATA value MUST conform to the issue-value syntax defined in {{!RFC8659}}, Section 4.2. CAs MUST recognize the parameter names `accountdigest`, `policy`, and `persistUntil` using ASCII case-insensitive comparison. This comparison applies only to parameter names; the value-comparison rules below are unchanged. Each of these recognized parameters MUST occur at most once within a single issue-value. If a recognized parameter occurs more than once, including with different casing, the CA MUST treat the record as malformed and reject it. If an issue-value contains a parameter named `accounturi`, compared ASCII case-insensitively, the CA MUST treat the record as malformed and reject it, whether or not the issue-value also contains `accountdigest`. A single TXT record therefore cannot satisfy both this revision and a validation method or earlier revision that requires `accounturi`. Separate TXT records at the same Validation Domain Name can ({{multiple-issuer-verification}}). To ensure forward compatibility, the server MUST ignore all other parameters whose names it does not recognize, including repeated occurrences of such parameters.

2.  The CA MUST parse the issue-value according to {{!RFC8659}}, Section 4.2, before comparing the issuer name. Surrounding whitespace permitted by that syntax is not part of the issuer name. The parsed `issuer-domain-name` MUST match an entry in the challenge object's `issuerDomainNames` array using Simple String Comparison ({{!RFC3986}}, Section 6.2.1). The CA MUST NOT apply case folding or other normalization when comparing these strings. If no entry matches, the CA MUST reject the record.

3.  The issue-value MUST contain an `accountdigest` parameter identifying the ACME account requesting validation. Its value consists of a hash-algorithm identifier, a single `/` separator, and the unpadded base64url encoding of the digest defined below. The digest binds the account URL, an account key, and the domain input without publishing the account URL in cleartext.

    ~~~
    <hash-alg>/<base64url-digest>
    ~~~

    Clients and CAs MUST construct the value in this form. Implementations MUST NOT apply URI parsing, percent decoding, case folding, or other normalization to this value.

    `<hash-alg>` MUST be the exact Hash Name String registered in the "Named Information Hash Algorithm Registry" defined by {{!RFC6920}}, Section 9.4. Both clients and CAs implementing dns-persist-01 MUST support the registered `sha-256` Hash Name String, which identifies SHA-256 {{FIPS180-4}}. A client MUST be able to compute, and a CA MUST accept, an `accountdigest` value that uses this token, so that every conforming implementation interoperates without prior negotiation. A CA MAY accept other registered algorithms and MUST document each additional algorithm it accepts. An additional algorithm MUST have a registered digest length of at least 256 bits and MUST remain collision resistant at the time of use. A client MAY use an optional algorithm only after establishing from the CA's documentation that the CA accepts it. This document defines no separate algorithm-negotiation mechanism.

    A CA MUST reject any `_validation-persist` record whose `<hash-alg>` token identifies a hash algorithm the CA no longer accepts, including records the CA previously validated under that algorithm, with a `malformed` or `incorrectResponse` error ({{!RFC8555}}, Section 6.7; {{error-handling}}). This rejection applies to the individual record; when several records are retrieved, the challenge-level error follows {{error-handling}}. If a CA deprecates or discontinues acceptance of an optional hash algorithm, domain owners MUST re-provision records using an accepted hash algorithm. Retiring the mandatory `sha-256` algorithm requires an update to this specification.

    `<base64url-digest>` is the base64url encoding {{!RFC4648}}, with trailing padding (`=`) omitted, of the hash digest computed with the identified algorithm over the following octet string:

    ~~~ abnf
    H(length_of_domain || domain_name || key || account_URL)
    ~~~

    where `H` is the identified hash algorithm and `||` denotes octet-string concatenation. The inputs are:

    1. `length_of_domain` is a single octet giving the length in octets of `domain_name`. A domain name is limited to 255 octets ({{!RFC1035}}, Section 2.3.4), so a single octet always suffices. This length prefix delimits `domain_name` from the fields that follow.
    2. `domain_name` is, by default, the FQDN being validated: the Validation Domain Name with its leading `_validation-persist` label removed and no trailing dot, in the lowercase ASCII presentation form produced by {{normalization-algorithm}}, using validated A-labels for internationalized labels. This is `R`, the FQDN whose Validation Domain Name the CA queries ({{normalization-algorithm}}), not the FQDN of the certificate ultimately requested; binding the record to its own domain is what makes the `accountdigest` value domain-specific (see {{hashed-uri-security}}).

       As an exception, a client MAY set `domain_name` to the single ASCII octet `*` (0x2a; `length_of_domain` is then 0x01) to opt out of the domain-correlation mitigation. The resulting `accountdigest` value does not depend on the domain and MAY therefore be reused across domains. Subject to all other validation requirements, a CA MUST accept an `accountdigest` value computed with `domain_name` set to `*`. The privacy trade-off of this opt-out is described in {{hashed-uri-security}}.
    3. `key` is the 43 ASCII octets of the unpadded base64url encoding {{!RFC4648}} of the SHA-256 JSON Web Key (JWK) Thumbprint {{!RFC7638}} of a public key associated with the ACME account. This is the encoding used for the thumbprint component of an ACME key authorization ({{!RFC8555}}, Section 8.1), so a client can reuse that component without decoding it. When provisioning a `_validation-persist` record, the client MUST use the account's current key (or a newly generated replacement key that the client controls ahead of a planned `keyChange`). Subject to all other validation requirements, a CA MUST accept an `accountdigest` generated with the account's current key. A CA MAY also accept an `accountdigest` generated with a prior key previously associated with that account, according to its policy as specified in {{verification-procedure}}. Acceptance across account-key rollover is not guaranteed. The security implications are described in {{hashed-uri-security}}.
    4. `account_URL` is the ACME account URL ({{!RFC8555}}, Section 7.3). A URI is ASCII per {{!RFC3986}}, so it is encoded as those ASCII octets.

    {{fig-hashed-uri-construction}} illustrates the hash preimage layout and resulting `accountdigest` structure:

    ~~~
    |<---------------------- Hash Preimage ---------------------->|
    +------------------+-------------------+----------+-----------+
    | length_of_domain | domain_name       | key      |account_URL|
    | 1 octet          | 1..253 ASCII      | 43 ASCII | Variable  |
    | (0x01..0xfd)     | (A-label or "*")  | octets   | ASCII     |
    +------------------+-------------------+----------+-----------+
                                    |
                                    v  H(...) (e.g., sha-256) +
                                    |  unpadded base64url
                                    v
                       <hash-alg>/<base64url-digest>
    ~~~
    {: #fig-hashed-uri-construction title="Account-Binding Digest Preimage and Construction"}

    The CA MUST verify that the `accountdigest` value in the DNS record authorizes the ACME account making the request, by recomputing it as described in {{verification-procedure}}; if no recomputation matches, the CA MUST reject the record.

4.  The issue-value MAY contain a `policy` parameter. If present, this parameter modifies the validation scope. The `policy` parameter follows the `tag=value` syntax from {{!RFC8659}}. Comparison of the values defined for this parameter MUST be case-insensitive (e.g., "WILDCARD" and "wildcard" are equivalent).

    Note: The requirement to ignore unrecognized parameters other than `accounturi` (item 1) ensures forward compatibility, allowing future extensions without breaking existing implementations, consistent with ACME's extensibility model ({{!RFC8555}}). Item 1 governs unrecognized parameter names. The rule below governs unrecognized `policy` values.

    The following value for the `policy` parameter is defined with respect to subdomain and wildcard validation:

    - `policy=wildcard`: If this value is present, the CA MAY consider this validation sufficient for issuing certificates for the validated FQDN, for specific subdomains of the validated FQDN (as covered by wildcard scope or specific subdomain validation rules), and for wildcard certificates (e.g., `*.example.com`). See {{wildcard-certificate-validation}} and {{subdomain-certificate-validation}}.

    If the `policy` parameter is absent, or if its value is anything other than `wildcard`, the CA MUST proceed as if the `policy` parameter were not present (i.e., the validation applies only to the specific FQDN).

5.  The issue-value MAY contain a `persistUntil` parameter. If present, the value MUST consist of one or more ASCII digits (`0` through `9`), with no sign or other characters, and represents a UNIX timestamp (the number of seconds since 1970-01-01T00:00:00Z ignoring leap seconds). If the value does not have this form, or exceeds 9223372036854775807 (2^63 - 1), the CA MUST treat the record as malformed and reject it.

    When a CA validates a `_validation-persist` record containing a `persistUntil` timestamp, the CA MUST NOT set the `expires` field of the resulting authorization object ({{!RFC8555}}, Section 7.1.4) later than that timestamp, and MUST NOT rely on that validation to issue certificates after that timestamp. Subject to all other validation requirements, the record can be valid for a validation attempt performed at or before its `persistUntil` timestamp; a CA MUST NOT consider it valid for a validation attempt performed after that timestamp. Already-issued certificates are unaffected by the expiration of a `persistUntil` timestamp.

    When more than one record satisfies all requirements, the CA relies on one of them and applies only that record's `persistUntil`; the CA MUST NOT combine parameters from different records. Relying on the record that permits the latest expiration (one without `persistUntil`, otherwise the one with the greatest `persistUntil` timestamp) makes the result independent of record order.

This specification defines the following case-handling rules for parameter values in dns-persist-01 records:

- `accountdigest`: CAs MUST compare the complete value with the value they recompute using exact, case-sensitive ASCII equality, with no case folding, percent decoding, or other normalization. An encoding that does not equal the specified unpadded base64url encoding does not match.
- `policy`: Case-insensitive, as specified in item 4 above.
- `persistUntil`: The value is a base-10 integer. Case does not apply.

The following TXT record validates `example.com` using Issuer Domain Name `authority.example` and the `accountdigest` value computed in {{hashed-uri-example}}:

~~~ dns
_validation-persist.example.com. IN TXT (
  "authority.example; accountdigest=sha-256/"
  "5SQm7n6tPh2-PlLbCKGnViTXX5z19SCN4cPGQHSk-kw")
~~~
{: #ex-basic-validation title="Basic Validation TXT Record"}

## Verification Procedure {#verification-procedure}

The ACME server determines the domain being validated (`R`) from the challenge response as specified in {{challenge-response-and-verification}} and {{subdomain-certificate-validation}}, then verifies the challenge by performing a DNS lookup for TXT records at the Validation Domain Name (`_validation-persist.<R>`). It iterates through the returned records to find one that conforms to the required structure. For a record to be considered valid, its `issuer-domain-name` value MUST match one of the values provided in the `issuerDomainNames` array from the challenge object. To be considered valid, the record's `accountdigest` parameter MUST also be an `accountdigest` value that identifies the requesting account. {{validation-record-format}} defines both requirements. The server MUST compare Issuer Domain Names using the Simple String Comparison specified in {{validation-record-format}}. The server also enforces any `policy` parameter requirements according to {{wildcard-certificate-validation}} and {{subdomain-certificate-validation}}. In particular, the record MUST contain `policy=wildcard` in each of the following cases:

- the authorization object has `wildcard` set to `true` ({{!RFC8555}}, Section 7.1.4);
- `subdomainAuthAllowed` is set to `true` ({{!RFC9444}}, Section 4.1); or
- `ancestorDomain` was supplied in the challenge response (`R` is a proper ancestor of `A`).

If no record meeting all requirements is found, the server MUST treat the challenge as failed.

To verify an `accountdigest` value, the CA uses the requesting account's URL and the domain being validated (`R`). The CA computes candidate values as defined in {{validation-record-format}} using the account's current key and any prior keys that are eligible for `dns-persist-01` acceptance under its current policy. For each eligible key, the candidate values use `R` and the domain-omitted opt-out form (`*`) as `domain_name`. The record satisfies the account-binding requirement if its `accountdigest` equals a candidate value under the comparison rules in {{validation-record-format}}. Satisfaction of this requirement does not replace any other validation requirement.

A CA MAY retain an association between an ACME account and the SHA-256 JWK Thumbprints of public keys previously associated with that account. A CA MAY accept records computed with those prior keys according to its policy. A prior key is eligible only if its association with the requesting account is known to the CA from authenticated account state and the CA's current policy permits its use for `dns-persist-01` verification. This specification requires neither historical thumbprint retention nor prior-key acceptance, and imposes no minimum number of prior keys or minimum retention or acceptance period. A CA can retain and accept no prior keys, impose limits based on their number or age, or retain and accept them for the lifetime of the account. Retaining a thumbprint for audit or another purpose does not itself make that key eligible for validation or require the CA to search it during validation.

CAs SHOULD document their prior-key retention and acceptance policies, including applicable count or duration limits. Without this information, clients and DNS publishers cannot reliably plan record republication around key rollover, and validation can fail unexpectedly.

A CA MUST NOT accept an `accountdigest` for an ACME account whose status is not `valid` (deactivated or revoked; {{!RFC8555}}, Section 7.1.2), regardless of the key used to compute the value or the CA's prior-key policy. The CA MUST evaluate account status from live account state at each validation attempt; an account proof or status observed at record publication time MUST NOT substitute for live validation-time account evaluation. Deactivating an account therefore stops its records from satisfying subsequent `dns-persist-01` validation attempts. Once an account is deactivated, the CA MAY prune all retained key thumbprints for that account.

A CA MAY cache computed or accepted `accountdigest` values. Such caching MUST NOT change any acceptance outcome: a cached match MUST NOT be accepted after its associated key ceases to be eligible under the CA's current policy, and MUST NOT replace the live account-status check or any other validation requirement.

The CA MUST evaluate `persistUntil`, `policy`, `issuer-domain-name`, and any unrecognized parameters from fresh DNS data retrieved during each validation attempt. No previously observed or cached value of these fields overrides the values read during the current validation.

When recomputing candidate values, the CA MUST evaluate the account's current key first. Evaluating eligible prior keys in reverse chronological order of their use can reduce the work needed to match a recently provisioned record.

## Multiple Issuer Support {#multiple-issuer-support}

A domain MAY authorize multiple CAs by provisioning a separate `_validation-persist` TXT record for each issuer.

### Coexistence of Records {#multiple-issuer-coexistence}

When multiple TXT records are present at the same DNS label (e.g., `_validation-persist.example.com`), each record functions as an independent authorization for the specified issuer. This follows a similar pattern to CAA records {{!RFC8659}}, where multiple records at the same label are permissible.

### CA Verification Process {#multiple-issuer-verification}

When a CA performs validation for a domain with multiple `_validation-persist` TXT records, it MUST follow these steps:

1.  **Query DNS**: Retrieve all TXT records from the Validation Domain Name.
2.  **Filter Records**: Iterate through the returned records to find those where the `issuer-domain-name` value matches, using the comparison specified in {{validation-record-format}}, one of the Issuer Domain Names the CA is configured to use for this validation. The CA MUST ignore all other records.
3.  **Validate Record**: For each matching record, the CA proceeds to validate it according to the requirements in this specification, including verifying the `accountdigest` and `persistUntil` parameters. If any matching record satisfies all requirements, the validation succeeds.
4.  **Handle No Match**: If no record with a matching `issuer-domain-name` is found, or if no matching record satisfies all validation requirements, the validation attempt MUST fail.

### Security and Management Considerations {#multiple-issuer-management}

Domain owners authorizing multiple issuers should consider:

**Auditing**
:   Regularly audit DNS records so that only intended CAs remain authorized. Remove records for CAs or ACME accounts that are no longer in use.

**Issuer and Account Checks**
:   Each record is checked against the validating CA's Issuer Domain Names and the requesting account, as specified in {{verification-procedure}}. These checks do not establish that the authorized CAs have independent infrastructure.

**Weakest Link**
:   The domain's overall security posture is influenced by the security practices of all authorized CAs. Domain owners should consider the practices of each CA they authorize.

**Authorization Removal**
:   To de-authorize a CA, the domain owner (or its delegated DNS operator) MUST delete the corresponding TXT record from the DNS zone.

### Example: Authorizing Two CAs {#multiple-issuer-example}

This example shows a domain owner authorizing two CAs, "ca1.example" and "ca2.example", to issue certificates for `example.org`. Each record uses `domain_name` `example.org` and the account key thumbprint from {{hashed-uri-example}}. The account URLs are `https://ca1.example/acct/123` at CA1 and `https://ca2.example/acct/456` at CA2.

~~~dns
_validation-persist.example.org. 3600 IN TXT (
  "ca1.example; accountdigest=sha-256/"
  "qGV7z_u4K-mcpnqe1n9rforNnuQWLcNZTidyrtOhWac;"
  " policy=wildcard")
_validation-persist.example.org. 3600 IN TXT (
  "ca2.example; accountdigest=sha-256/"
  "FoiSuymBL2Pk3iIpv5oPODm9wrZGRzLXBohP1QHVc2Y;"
  " persistUntil=1924992000")
~~~
{: #ex-multiple-ca-auth title="Multiple CA Authorization Records"}

Each CA retrieves both records and ignores the other CA's record. CA1 evaluates its record with the `policy=wildcard` scope; CA2 evaluates its record with the `persistUntil` restriction. Each CA verifies `accountdigest` and all other validation requirements as specified in {{verification-procedure}}.

## Just-in-Time Validation {#just-in-time-validation}

When processing a new authorization request, a CA MAY perform an immediate DNS lookup for `_validation-persist` TXT records at the Validation Domain Name corresponding to the authorization object's own domain identifier (`A`), without walking ancestor domains.

If one or more such records exist at `_validation-persist.<A>`, the CA MUST evaluate them according to the requirements specified in {{verification-procedure}} and {{multiple-issuer-support}}, including requiring `policy=wildcard` if the authorization object has `wildcard` or `subdomainAuthAllowed` ({{!RFC9444}}, Section 4.1) set to `true`. If at least one record meets all validation requirements for that authorization's scope, the CA MAY transition the authorization to the "valid" status, subject to item 7 (suffix-level authorizations) of {{subdomain-implementation-requirements}}, without returning a "pending" challenge to the client. When a CA makes an authorization `valid` through Just-in-Time validation, it includes the `dns-persist-01` challenge object with `status` `valid` and a `validated` time in the authorization's `challenges` array ({{!RFC8555}}, Section 7.1.4). This mechanism is an optimization and does not alter the ACME state machine defined in {{!RFC8555}}. The `newOrder` response is an order object containing authorization URLs; the client retrieves the referenced authorization objects using POST-as-GET requests ({{!RFC8555}}, Sections 7.4 and 7.5). If the CA offers the optional `newAuthz` resource, its response contains the authorization object directly ({{!RFC8555}}, Section 7.4.1).

If no DNS TXT record at `_validation-persist.<A>` meets the validation requirements, or if the records are absent, the CA MUST proceed with the standard authorization flow with a "pending" authorization and an associated `dns-persist-01` challenge object. This includes the case in which the domain owner has provisioned the record only at a parent domain. The standard flow allows the client to supply `ancestorDomain` in its challenge response ({{subdomain-certificate-validation}}).

CAs implementing Just-in-Time (JIT) validation SHOULD rate-limit JIT DNS lookups per domain identifier, independent of the requesting account, to prevent amplification attacks where multiple accounts trigger excessive queries against a target domain. CAs implementing Just-in-Time validation SHOULD provide account activity notifications or logging, as this path eliminates the challenge-response interaction that might otherwise provide a detection window for account compromise.

## Pre-Provisioning Records {#pre-provisioning-records}

Domain owners MAY provision `_validation-persist` TXT records before requesting any certificates, provided they can compute the `accountdigest` value. The earliest point at which this value can be computed is ACME account creation, because the account URL returned in the newAccount response ({{!RFC8555}}, Section 7.3) is an input to the hash. No order, authorization, or challenge object is required to compute or publish the record. A client, or a party publishing on its behalf, MUST use the following values when constructing a record without a challenge object:

- **accountdigest**: The `accountdigest` value, computed as specified in {{validation-record-format}}. A client knows its own ACME account URL (as returned in the `Location` header of the account creation response, {{!RFC8555}}, Section 7.3), the FQDN it is provisioning, and its current account key (or a newly generated replacement key that it controls ahead of a planned `keyChange`). It can therefore compute and publish the `accountdigest` value itself without a per-provisioning request to the CA. A client that wishes to reuse a single record across multiple domains MAY instead use the domain-omitted opt-out form (`domain_name` set to `*`, see {{validation-record-format}}). The client can publish the resulting value at each Validation Domain Name or publish it once and alias each Validation Domain Name to it with a CNAME record; a value computed over a specific `domain_name` cannot be shared this way, because it validates only for that `R` ({{normalization-algorithm}}).
- **issuer-domain-name**: A CA offering the dns-persist-01 challenge type advertises its Issuer Domain Names in the `issuerDomainNames` array of its directory `meta` object (see {{directory-issuer-domain-names}}). Clients pre-provisioning records SHOULD use one of these values; a value obtained elsewhere is not guaranteed to appear in a later challenge and can leave the record unusable.

The client obtains the CA's directory metadata over HTTPS as specified in {{!RFC8555}}, Sections 6.1 and 7.1.1. The client constructs the `accountdigest` value using its account URL and current key (or replacement key ahead of a planned `keyChange`), as specified in {{validation-record-format}}. Binding these inputs allows a record to be provisioned without an order or challenge-response exchange. The account check below verifies control of the account URL before delegated publication.

Computing the `accountdigest` value requires no private-key operation. A party that computes or publishes a record on the domain owner's behalf needs the following values: the account URL, the public JWK Thumbprint of the key used in the digest, the `domain_name` input (`R` or `*`), the hash-algorithm identifier, and the selected Issuer Domain Name, together with the `policy` and `persistUntil` parameters the domain owner chooses. The account holder can share all of these values with another party. A domain owner MAY therefore delegate computation and publication of a `_validation-persist` record to a party that does not operate the ACME client and holds no ACME credentials, such as a DNS operator. In this arrangement, the ACME client itself needs no DNS credentials.

Before delegating the computation or publication of a `_validation-persist` record, the account holder MUST verify the account URL by sending a POST-as-GET request authenticated with the account's current key to the exact account URL used in the digest. Per {{!RFC8555}}, Section 6.3, the payload of the JWS MUST be the empty octet string `""`. The client MUST follow no redirects and MUST verify that the returned account object has a `status` of `valid` ({{!RFC8555}}, Section 7.1.2). The client MUST NOT treat an account-update request (such as one with a JWS payload of `"{}"`) as satisfying this check. The account holder MAY reuse a successful proof for an unchanged (account URL, current account key) pair to satisfy later pre-publication checks, including when delegating a replacement-key record ahead of a planned `keyChange`.

This proof authenticates that the account's current key controls the exact account URL used in the digest. It detects account-URL or current-key misconfiguration before an unverified account URL is disclosed to a third party or an unusable record is published in DNS. Cross-account substitution resistance itself is enforced by the key-bound digest in {{hashed-uri-security}}. The proof does not authenticate the account to the domain name being validated; the domain owner establishes that by publishing the record in their DNS zone.

The domain owner and the delegated party MUST use an authenticated channel to transmit the values listed above outside the ACME channel. Sharing these values with such a party discloses the account URL, which the hashed form otherwise keeps out of public DNS, and enables that party to correlate the account's records across domains (see {{account-uri-privacy}}). The key binding described in {{hashed-uri-security}} is unaffected by which party performs the computation.

A domain owner that delegates computation or publication SHOULD also publish a CAA `accounturi` parameter ({{!RFC8657}}) specifying its account URL as an independent reinforcing authorization. A CAA `accounturi` discloses the account URL in public DNS and lets observers link domains that share it, so domain owners relying on the correlation mitigation in {{hashed-uri-security}} should weigh that disclosure or use separate accounts.

{{fig-delegated-preprovisioning}} illustrates the message sequence when a domain owner delegates `_validation-persist` record computation and publication to a DNS operator prior to submitting an order:

~~~
ACME Client                  DNS Operator               ACME Server
     |                             |                         |
     |--- 1. GET directory --------------------------------->|
     |<-- issuerDomainNames (D) -----------------------------|
     |                             |                         |
     |--- 2. POST newAccount ------------------------------->|
     |<-- 201 Location: acct_URL ----------------------------|
     |                             |                         |
     |--- 3. POST-as-GET "" -------------------------------->|
     |<-- 200 status: "valid" -------------------------------|
     |                             |                         |
     |--- 4. Share acct_URL, ----->|                         |
     |    key thumbprint, domain,  |                         |
     |    algorithm,               |                         |
     |    issuer, and any policy   |                         |
     |    or persistUntil          |                         |
     |    (authenticated channel)  |                         |
     |                             |-- [5. Publish TXT]      |
     |                             |   (_validation-persist) |
     |                             |                         |
     |--- 6. POST newOrder --------------------------------->|
     |<-- Order (URLs for valid or pending authorizations) --|
~~~
{: #fig-delegated-preprovisioning title="Delegated Pre-Provisioning and Order Sequence"}

Organizations pre-provisioning records SHOULD maintain an inventory of `_validation-persist` records and the ACME accounts they reference; without an inventory, operators can miss records during account-key rollover or leave stale authorizations published. Domain owners MAY include a `persistUntil` parameter to bound a record's effective lifetime (see {{persist-until-parameter-considerations}}). Domain owners SHOULD audit `_validation-persist` records after any DNS infrastructure security incident, as pre-provisioned records persist beyond the window of compromise.

CAs implementing `dns-persist-01` MUST maintain stable account URLs for the lifetime of an account once advertised, and MUST document their stability guarantees. This stability is required because the account URL is an input to the digest. A CA MUST NOT assign an account URL that has previously identified a different account, including a deactivated or revoked one. If a CA must change its account-URL structure, it MUST provide a migration period during which `accountdigest` values computed using both the old and new account URLs are accepted, subject to all other validation requirements, including the prior-key policy in {{verification-procedure}}. Similarly, while a name remains advertised in the directory `issuerDomainNames` array ({{directory-issuer-domain-names}}), the CA MUST continue to include that name in the `issuerDomainNames` array of every `dns-persist-01` challenge object it issues. If the CA removes a name from the directory, it SHOULD provide a migration period during which every `dns-persist-01` challenge object's array still includes the name; without a migration period, records pre-provisioned using that name fail validation as soon as it leaves challenge objects. During any migration period, the retained name still counts toward the 10-entry maximum in {{challenge-object}} and, if the CA advertises `caaIdentities`, still appears there ({{directory-issuer-domain-names}}).

## Combining Persistent DNS Validation with Certificate-Key Attestation {#certificate-key-attestation}

Some deployments, such as internal network devices and enterprise workloads that lack DNS write credentials and inbound HTTP connectivity, combine domain authorization via `dns-persist-01` with cryptographic proof that the certificate private key resides on an approved hardware device or module (for example, using `device-attest-01` as described in {{?I-D.ietf-acme-device-attest}}, Sections 5, 7.4, and 8).

DNS records alone cannot enforce that conjunction across CAs. Within a single ACME authorization object, listed challenges are alternatives ({{!RFC8555}}, Section 7.1.4). Similarly, a CAA `validationmethods` list ({{!RFC8657}}, Section 4) is disjunctive and authorizes issuance if any one listed method is used, and CAs ignore unrecognized parameters other than `accounturi` in `_validation-persist` TXT records ({{validation-record-format}}, item 1).

Instead, a deployment that requires both checks relies on CA order policy ({{!RFC8555}}, Sections 7.1.3 and 7.4). Under {{!RFC8555}}, Section 7.1.3, the authorizations required for an order are determined by server policy and need not have a one-to-one relationship with the requested certificate identifiers (for example, when a hardware identifier is validated for the order but omitted from the certificate signing request (CSR) and issued certificate; see {{?I-D.ietf-acme-device-attest}}, Section 7.4). In such a deployment, the CA includes both the domain authorization and a non-waivable attestation authorization on each order in scope (including orders for wildcard or subordinate names authorized via `policy=wildcard`). At finalization ({{!RFC8555}}, Section 7.4), the CA checks that all order authorizations are `valid` and that the CSR public key matches the attested public key even when `dns` validation used Just-in-Time validation ({{just-in-time-validation}}) or authorization reuse. When a renewal order uses a new CSR public key, the CA requires fresh attestation for that key. Because `_validation-persist` binds authorization to a specific `issuer-domain-name` and `accountdigest`, a domain owner needing this guarantee provisions `_validation-persist` (and any reinforcing CAA `accounturi` / `issue`) records only for CAs and accounts whose policy enforces both checks.

# Wildcard Certificate Validation {#wildcard-certificate-validation}

The `policy=wildcard` parameter extends a record's scope to wildcard certificates and to subdomains of the validated FQDN.

## Scope of `policy=wildcard` {#wildcard-scope}

When a DNS TXT record includes the `policy=wildcard` parameter value, it authorizes certificate issuance for:

1. **The validated FQDN itself** - The base domain for which the TXT record exists (e.g., `example.com`)
2. **Wildcard certificates** - Wildcard certificates for the validated FQDN or any of its subdomains (e.g., `*.example.com`, `*.dept.example.com`)
3. **Specific subdomains** - Any specific subdomain of the validated FQDN (e.g., `www.example.com`, `app.example.com`, `server.dept.example.com`)

For example, a TXT record at `_validation-persist.example.com` containing `policy=wildcard` can validate certificates for `example.com`, `*.example.com`, `www.example.com`, and any other subdomain of `example.com`.

If the `policy` parameter is absent, or if its value is anything other than `wildcard`, the validation applies only to the specific FQDN being validated. CAs MUST NOT consider such validation sufficient for wildcard certificates or subdomains.

# Subdomain Certificate Validation {#subdomain-certificate-validation}

When the `policy=wildcard` parameter is present (as described in {{wildcard-certificate-validation}}), CAs MAY validate an authorization for a subdomain or deeper wildcard identifier using a persistent TXT record provisioned at an ancestor domain. This section specifies the `ancestorDomain` challenge-response selector, its boundary and verification rules, and its interaction with {{!RFC9444}}.

## Selecting a Parent Validation Record with `ancestorDomain` {#selecting-ancestor-domain}

An ACME client that wishes to fulfill a `dns-persist-01` challenge for an authorization with `identifier.value` `A` using a persistent record at an ancestor domain `R` includes the `ancestorDomain` field in its challenge response payload ({{challenge-response-and-verification}}). The field lets the CA avoid blind multi-label DNS queries across the hierarchy. For example:

~~~json
{
  "ancestorDomain": "example.com"
}
~~~
{: #fig-ancestor-domain-response title="Challenge Response Selecting an Ancestor Record"}

For wildcard certificate requests, {{!RFC8555}}, Section 7.1.3 removes the `*.` prefix when constructing the authorization's `identifier.value` `A` and sets `wildcard` to `true` on the authorization object:

- For a base-level wildcard request `*.example.com` validated via `_validation-persist.example.com`, `A` is already `example.com`. The client MUST omit `ancestorDomain` and send `{}` ({{wildcard-certificate-validation}}).
- For a deeper wildcard request `*.dept.example.com` (or a non-wildcard subdomain request `server.dept.example.com`) validated via `_validation-persist.example.com`, `A` is `dept.example.com` (or `server.dept.example.com`), and the client sends `"ancestorDomain": "example.com"`.

{{tab-domain-scope-summary}} summarizes how the requested certificate identifier, the authorization object's `identifier.value` (`A`) and scope flags, the challenge response payload, and the required `policy` parameter relate when validating against a persistent record at `_validation-persist.example.com` (`R` = `example.com`):

| Identifier | Authorization A | Challenge Response | Required policy |
| :--- | :--- | :--- | :--- |
| `example.com` | `example.com` | `{}` | none or `wildcard` |
| `*.example.com` | `example.com` (`wildcard: true`) | `{}` | `wildcard` |
| `a.example.com` | `a.example.com` | `{"ancestorDomain": "example.com"}` | `wildcard` |
| `*.a.example.com` | `a.example.com` (`wildcard: true`) | `{"ancestorDomain": "example.com"}` | `wildcard` |
| `a.example.com` (RFC 9444) | `example.com` (`subdomainAuthAllowed: true`) | `{}` | `wildcard` |
{: #tab-domain-scope-summary title="Summary of Identifier, Authorization, and Record Domains"}

## Implementation Requirements {#subdomain-implementation-requirements}

CAs and clients MUST enforce the following requirements when `ancestorDomain` is used in a `dns-persist-01` challenge response (items 1 through 6), when `_validation-persist.<A>` would exceed the DNS length limits (item 2), or when the authorization itself covers names below a public suffix (item 7):

1. **Mandatory recognition:** Every CA implementing `dns-persist-01` MUST recognize the `ancestorDomain` field in a `dns-persist-01` challenge response and MUST NOT silently ignore it to query `_validation-persist.<A>`.
2. **Canonical syntax and DNS length limits:** The `ancestorDomain` value MUST be a lowercase A-label domain name ({{!RFC5890}}) with no trailing dot and no `*.` wildcard prefix. Both `ancestorDomain` and the complete constructed Validation Domain Name (`_validation-persist.<ancestorDomain>`) MUST conform to the 63-octet label limit and the 253-octet presentation / 255-octet wire-format total length limit of {{!RFC1035}}, Section 2.3.4. If `ancestorDomain` is not a JSON string or violates these syntax or length rules, the CA MUST reject the challenge with a `malformed` error ({{!RFC8555}}, Section 6.7). The same label and total-length limits apply to the Validation Domain Name for every `R`, including `R = A` when `ancestorDomain` is omitted. If `_validation-persist.<A>` would exceed them, the CA MUST reject the `{}` response with a `malformed` error without changing the challenge state. The CA MUST NOT perform a Just-in-Time lookup ({{just-in-time-validation}}) for that overlong name. The CA MUST NOT query that overlong name or any shortened form of it. The client can select an ancestor instead.
3. **Strict whole-label proper ancestor:** `ancestorDomain` (`R`) MUST be an Ancestor Domain of the authorization's `identifier.value` (`A`, normalized per {{normalization-algorithm}}) as defined in {{!RFC9444}}, Section 2: `R` MUST be a whole-label proper suffix of `A` containing strictly fewer labels than `A`. A domain is not an ancestor of itself; if `R` equals `A` or is not a whole-label suffix of `A`, the CA MUST reject the challenge with a `malformed` error.
4. **Public-suffix boundary:** The CA SHOULD NOT accept an `ancestorDomain` (`R`) that is a public suffix ({{!RFC9499}}, Section 9), or that is an Ancestor Domain of any public suffix that equals `A` or is an Ancestor Domain of `A`, as determined by the CA from a source such as the Public Suffix List. A qualifying record at or above such a suffix could be used to validate the bound account for names held by unrelated registrants. A CA can reasonably accept such a domain `R` where a single organization controls every name below `R`, such as a single-organization top-level domain (TLD) or a namespace used by a private public key infrastructure (PKI). If the CA declines an `ancestorDomain` under this item, or its policy does not permit subdomain validation at the requested `ancestorDomain`, the CA MUST reject the challenge with an `unauthorized` error ({{!RFC8555}}, Section 6.7).
5. **Record scope and digest binding:** When validating at `_validation-persist.<ancestorDomain>`, a record satisfies validation only if it also includes `policy=wildcard`. If the only records that would otherwise satisfy validation lack `policy=wildcard`, the CA MUST fail the validation attempt with an `incorrectResponse` error; other failure reasons are reported as described in {{error-handling}}. Both the client (or delegated DNS publisher) and the CA MUST compute the expected `accountdigest` value ({{validation-record-format}}) using the normalized `ancestorDomain` (`R`) as `domain_name` (or the `*` opt-out), not the child identifier `A`.
6. **Preservation of authorization scope:** Validating a challenge with `ancestorDomain` satisfies only that authorization object for `A`; it MUST NOT alter the authorization object's `identifier` field or its `subdomainAuthAllowed` value ({{!RFC9444}}, Section 4.1).
7. **Suffix-level authorizations:** The guidance in item 4 also applies when the authorization's `identifier.value` (`A`) is itself a public suffix and the authorization has `wildcard` or `subdomainAuthAllowed` set to `true`, so that validation at `R = A` would cover names below the suffix. In that case, the CA SHOULD NOT validate the authorization via `dns-persist-01` except in the circumstances item 4 describes. If the CA declines such an authorization, a Just-in-Time lookup ({{just-in-time-validation}}) MUST NOT transition it to `valid`; the CA proceeds with a `pending` challenge instead. If the CA declines a challenge response for such an authorization, it MUST reject the response with an `unauthorized` error ({{!RFC8555}}, Section 6.7).

Rejections of a challenge response under items 2 through 4 and 7 (syntax, length, proper-ancestor, and public-suffix checks) are HTTP errors on the challenge-response request ({{!RFC8555}}, Section 7.5.1) that leave the challenge's existing state unchanged; a challenge that has not yet accepted a response remains `pending`. In contrast, a failure under item 5 (record scope and digest binding) is a validation failure that transitions the challenge to `invalid` ({{!RFC8555}}, Section 7.1.6).

{:aside}
> Note: Because `ancestorDomain` is a request-only challenge-response field, the resulting challenge object does not echo `ancestorDomain`. A CA implementing an earlier draft of this specification ignores `ancestorDomain`, as {{!RFC8555}}, Section 7.5.1 requires for unrecognized response fields, and validates at `_validation-persist.<A>`. The result fails closed: validation succeeds only if a record at `_validation-persist.<A>` independently authorizes `A`. A client cannot tell this outcome from the challenge object.

See {{subdomain-validation-risks}} for important security implications of enabling subdomain validation.

## Interaction with RFC 9444 {#rfc9444-interaction}

{{!RFC9444}} defines an optional ACME extension in which a client requests an authorization object whose `identifier.value` is itself an ancestor domain and whose `subdomainAuthAllowed` field is set to `true` ({{!RFC9444}}, Sections 4.1 through 4.3). This extension allows a single validated ancestor authorization to be reused across subsequent orders for subordinate subdomains without additional challenge flows.

When a CA implements {{!RFC9444}} alongside `dns-persist-01`, the two mechanisms operate at different protocol layers and interact as follows:

- If an authorization object has `subdomainAuthAllowed` set to `true` for identifier `A`, a CA validating that authorization via `dns-persist-01` MUST require `policy=wildcard` on the `_validation-persist` record even when the client omits `ancestorDomain` from the challenge response (`R = A`). This requirement also applies to Just-in-Time validation ({{just-in-time-validation}}). Item 7 of {{subdomain-implementation-requirements}} applies when `A` is a public suffix. When `A` is not a public suffix, whether an authorization with `subdomainAuthAllowed` set to `true` covers subordinate names at or below a public suffix beneath `A` is governed by CA policy ({{!RFC9444}}, Section 7.3).
- Under {{!RFC9444}}, Section 4.3, `ancestorDomain` in a `newOrder` identifier object specifies an upper control boundary; this field is distinct from the challenge-response `ancestorDomain` field defined in {{selecting-ancestor-domain}}. The boundary allows the server to create the authorization object for any intermediate ancestor `A_mid` up to and including that boundary. If the domain owner pre-provisioned the `_validation-persist` record only at a higher ancestor `R`, a lookup at `_validation-persist.<A_mid>` will find no record. The client MAY then supply `{"ancestorDomain": "<R>"}` in the `dns-persist-01` challenge response for the `A_mid` authorization, since `R` is a proper ancestor of `A_mid`. The resulting authorization object's scope remains `A_mid` and its subordinate names.

## Example: Subdomain Validation {#subdomain-validation-example}

For a persistent TXT record provisioned at `_validation-persist.example.com` with `policy=wildcard`:

- Permitted: `example.com` and `*.example.com` (with challenge response `{}`), as well as `www.example.com`, `app.example.com`, `server.dept.example.com`, and `*.dept.example.com` (with challenge response `{"ancestorDomain": "example.com"}`, or under an {{!RFC9444}} ancestor authorization for `example.com` with `subdomainAuthAllowed` set to `true`)
- Not permitted without additional validation: `example.org`, `example.net`

# IP Address Validation via the Reverse Namespace {#ip-address-validation}

The `dns-persist-01` validation method MAY also be used to validate control of an IPv4 or IPv6 address represented as an ACME `ip` identifier ({{!RFC8738}}, Section 3) by provisioning a persistent DNS TXT record in the reverse DNS namespace.

## Reverse-Zone Mapping and Validation Domain Name {#ip-reverse-zone-mapping}

When an ACME authorization object has `identifier.type` set to `ip`, the client and CA construct the normalized Reverse Zone Domain Name (`R`) for the IP address in lowercase ASCII with no trailing dot. {{!RFC1035}}, Section 3.5 and {{!RFC3596}}, Section 2.5 write `IN-ADDR.ARPA` and `IP6.ARPA` in uppercase; per {{normalization-algorithm}}, this specification uses lowercase `.in-addr.arpa` and `.ip6.arpa`. The construction proceeds as follows:

- **IPv4 ({{!RFC1035}}, Section 3.5):** Represent the 32-bit IPv4 address as four decimal octet labels (0 to 255, with leading zeros omitted except for a single `0` octet) in reverse order, followed by the suffix `.in-addr.arpa`. For example, `192.0.2.1` maps to `"1.2.0.192.in-addr.arpa"`.
- **IPv6 ({{!RFC3596}}, Section 2.5):** Expand the 128-bit IPv6 address to all 32 hexadecimal digits (expanding any `::` zero compression). Represent them as 32 single-character lowercase hexadecimal (`0` through `9` and `a` through `f`) labels separated by dots in reverse order (low-order nibble first), followed by the suffix `.ip6.arpa`. The resulting Reverse Zone Domain Name is always 72 octets in length. For example, `2001:db8::1` maps to the Reverse Zone Domain Name used in {{ex-ipv6-validation}}.

For an `ip` identifier, the Validation Domain Name is formed by prepending the label `_ip-validation-persist` to the Reverse Zone Domain Name (`_ip-validation-persist.<R>`). This distinct underscore label separates IP-address validation from `dns`-identifier validation.

A CA MUST query `_ip-validation-persist.<R>` only when validating an authorization with `identifier.type` set to `ip`, and MUST query `_validation-persist` only when validating an authorization with `identifier.type` set to `dns`. When validating an `ip` identifier with `dns-persist-01`, the CA MUST NOT use a `PTR` lookup, or the `PTRDNAME` of a `PTR` record ({{!RFC1035}}, Section 3.3.12), as a substitute for querying `_ip-validation-persist.<R>`.

## Record Format, Digest Input, and Scope for IP Validation {#ip-record-and-scope}

The following requirements also apply to `ip` authorizations:

- Record format: {{validation-record-format}}.
- Verification and key retention: {{verification-procedure}}.
- Multiple issuers: {{multiple-issuer-support}}.
- Just-in-Time validation: {{just-in-time-validation}}.
- Pre-provisioning: {{pre-provisioning-records}}, excluding the `dns`-only CAA `accounturi` guidance because CAA does not govern IP address issuance.
- Certificate-key attestation: {{certificate-key-attestation}}.
- Validation-data reuse: {{validation-data-reuse}}.
- Revocation and invalidation: {{revocation-and-invalidation}}.
- Implementation requirements: {{implementation-considerations}}.

They apply by substituting `_ip-validation-persist.<R>` for `_validation-persist.<FQDN>` and the normalized Reverse Zone Domain Name `R` for the validated FQDN, subject to the following rules:

1. **Digest `domain_name` input:** By default, both the client (or delegated DNS publisher) and the CA MUST set `domain_name` in `H(length_of_domain || domain_name || key || account_URL)` ({{validation-record-format}}) to the normalized lowercase ASCII Reverse Zone Domain Name `R`. This is the Validation Domain Name with its leading `_ip-validation-persist.` removed and no trailing dot. As specified in {{validation-record-format}}, a client MAY instead set `domain_name` to the single ASCII octet `*` (`0x2a`; `length_of_domain` `0x01`) to opt out of per-address domain binding, and a CA MUST accept both forms.

   A CNAME record at `<R>` (such as a classless `in-addr.arpa` `PTR` alias) redirects only the owner name `<R>` and not child labels beneath it. Delegating `_ip-validation-persist.<R>` via CNAME therefore requires an explicit alias at `_ip-validation-persist.<R>` itself.

   Where `_ip-validation-persist.<R>` is aliased via CNAME to a target in a delegated zone, both the publisher and the CA MUST still compute `domain_name` using the normalized `in-addr.arpa` or `ip6.arpa` Reverse Zone Domain Name `R` (or `*`), never the CNAME target. That is, `R` is the reverse-mapping domain name of the IP address prior to following any CNAME aliases, not the DNS canonical name of the alias target in the sense of {{!RFC1035}}, Section 3.3.1.
2. **Exact-address scope:** Validation of `_ip-validation-persist.<R>` authorizes certificate issuance only for the single IPv4 or IPv6 address in the `ip` authorization's `identifier.value`. It grants no authority over any IP prefix, Classless Inter-Domain Routing (CIDR) range, or reverse-zone ancestor. Clients and DNS publishers SHOULD omit the `policy` parameter on `_ip-validation-persist` records. If `policy=wildcard` (or any other `policy` value) is present on an `_ip-validation-persist` record, the CA MUST ignore it and treat the validation as applying only to the single IP address.
3. **Challenge response for `ip` authorizations:** To respond to a `dns-persist-01` challenge for an `ip` authorization, the client POSTs an empty JSON object (`{}`) to the challenge URL ({{!RFC8555}}, Section 7.5.1). Ancestor selection does not apply to `ip` identifiers; if a client includes an `ancestorDomain` field in a challenge response for an `ip` authorization, the CA MUST reject the challenge with a `malformed` error ({{!RFC8555}}, Section 6.7). This is an HTTP error on the challenge-response request that leaves the challenge's existing state unchanged.
4. **Identifier-typed caching:** Any CA caching of computed `accountdigest` values or validation outcomes ({{verification-procedure}}) MUST remain scoped to the authorization's identifier type (`ip` versus `dns`) so that a digest or record evaluated for one identifier type is never treated as satisfying an authorization for the other identifier type.

## IPv4 and IPv6 Validation Examples {#ip-validation-examples}

Using the same Issuer Domain Name (`authority.example`), account URL (`https://ca.example/acct/123`), and account key thumbprint (`NzbLsXh8uDCcd-6MNwXF4W_7noWXFZAfHkxZsRGC9Xs`) as {{hashed-uri-example}}:

- **IPv4 example (`192.0.2.1`):**
  - `length_of_domain`: `0x16` (22 octets)
  - `domain_name`: `"1.2.0.192.in-addr.arpa"`
  - Unpadded base64url SHA-256 digest: `CnwSwHOHJbE-X_FSkydPTw6dGMovluSdRsY3_tmA-0E`

~~~ dns
_ip-validation-persist.1.2.0.192.in-addr.arpa. IN TXT (
  "authority.example; accountdigest=sha-256/"
  "CnwSwHOHJbE-X_FSkydPTw6dGMovluSdRsY3_tmA-0E")
~~~
{: #ex-ipv4-validation title="IPv4 Validation TXT Record"}

- **IPv6 example (`2001:db8::1`):**
  - `length_of_domain`: `0x48` (72 octets)
  - `domain_name`: the Reverse Zone Domain Name for `2001:db8::1`, formed by appending the `$ORIGIN` below to the relative owner name and removing the leading `_ip-validation-persist.` label and the trailing dot.
  - Unpadded base64url SHA-256 digest: `9RLd7iwi0v30KV01dsPwGvSBucGEYgsJhDNCxk8Nb9g`

~~~ dns
$ORIGIN 0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.8.b.d.0.1.0.0.2.ip6.arpa.
_ip-validation-persist.1.0.0.0.0.0.0.0 IN TXT (
  "authority.example; accountdigest=sha-256/"
  "9RLd7iwi0v30KV01dsPwGvSBucGEYgsJhDNCxk8Nb9g")
~~~
{: #ex-ipv6-validation title="IPv6 Validation TXT Record"}

If the client instead opts out of per-address binding by setting `domain_name` to `*` (`length_of_domain` `0x01`), both records use the same `accountdigest` value as the domain-omitted example in {{hashed-uri-example}} (`sha-256/NpDnSwUthQK8zCgFdefYxAdAVPnygMLbs9US6oO-5ug`).

# Implementation Status {#implementation-status}
{:removeinrfc}

This section records the status of known implementations of the protocol defined by this specification at the time of posting of this Internet-Draft, and is based on a proposal described in {{?RFC7942}}. The description of implementations in this section is intended to assist the IETF in its decision processes in progressing drafts to RFCs. Please note that the listing of any individual implementation here does not imply endorsement by the IETF. Furthermore, no effort has been spent to verify the information presented here that was supplied by IETF contributors. This is not intended as, and must not be construed to be, a catalog of available implementations or their features. Readers are advised to note that other implementations may exist.

According to {{?RFC7942}}, "this will allow reviewers and working groups to assign due consideration to documents that have the benefit of running code, which may serve as evidence of valuable experimentation and feedback that have made the implemented protocols more mature. It is up to the individual working groups to use this information as they see fit".

The entries below describe draft support and planned work. Conformance to this revision has not been verified.

Google Trust Services (CA server):
: Google Trust Services reports production support for draft-ietf-acme-dns-persist-01 with a documented TTL exception. Its published configuration uses a raw account URL in `accounturi`. Source: https://developers.google.com/public-key-infrastructure/updates/september2026-dns-persist-01

Boulder (CA server):
: Organization: Internet Security Research Group (ISRG). Boulder is the ACME server used by Let's Encrypt. Boulder includes support for draft-ietf-acme-dns-persist-01, added in [PR #8725](https://github.com/letsencrypt/boulder/pull/8725). An update to -03 is in progress in [PR #9174](https://github.com/letsencrypt/boulder/pull/9174) (tracking [issue #9127](https://github.com/letsencrypt/boulder/issues/9127)). Source: https://github.com/letsencrypt/boulder

Pebble (test CA server):
: Organization: ISRG. Pebble is a small ACME test server. It has supported `dns-persist-01` since release [v2.10.0](https://github.com/letsencrypt/pebble/releases/tag/v2.10.0), added in [PR #536](https://github.com/letsencrypt/pebble/pull/536). An update to -03 is in progress in [PR #566](https://github.com/letsencrypt/pebble/pull/566). Source: https://github.com/letsencrypt/pebble

DigiCert domain-control-validation (library):
: Organization: DigiCert. The domain-control-validation library added a `dns-persist-01` validation method based on draft-ietf-acme-dns-persist-02 in [PR #121](https://github.com/digicert/domain-control-validation/pull/121). Source: https://github.com/digicert/domain-control-validation

lego (client):
: lego is an ACME client and library written in Go. It has supported `dns-persist-01` since release [v5.0.0](https://github.com/go-acme/lego/releases/tag/v5.0.0), added in [pull request 2871](https://github.com/go-acme/lego/pull/2871). Source: https://github.com/go-acme/lego

cert-manager (client):
: cert-manager is a certificate controller for Kubernetes. A design proposal for `dns-persist-01` is under review as draft [PR #9487](https://github.com/cert-manager/cert-manager/pull/9487). Source: https://github.com/cert-manager/cert-manager

Posh-ACME (client):
: Posh-ACME is an ACME client implemented as a PowerShell module. It has supported draft-ietf-acme-dns-persist-02 since release [v4.35.0](https://github.com/rmbolger/Posh-ACME/releases/tag/v4.35.0). An update to -03 was merged in [PR #716](https://github.com/rmbolger/Posh-ACME/pull/716) and is not yet released. Source: https://github.com/rmbolger/Posh-ACME

Implementations of revisions -00 and -01 use the `dns-persist-01` challenge type with a raw account URL in `accounturi`. Revisions -02 and -03 use the same challenge type with a key-bound hashed URI in `accounturi`. This revision uses `accountdigest` with the same digest construction as -03 and without the URI prefix. These record formats are not interchangeable. Implementations of -03 need to update record construction, parsing, and published records for this revision. The incompatibility with raw-account-URL records predates this change.

This revision retains the `dns-persist-01` challenge identifier and does not define a format-negotiation mechanism. The absence of `accountHashPrefix` does not establish support for this revision, because early implementations also omit that field. Implementers and operators need to establish which revision their CA and client support when provisioning or migrating records. A record that contains an `accounturi` parameter does not satisfy validation under this revision ({{validation-record-format}}, item 1). Publishing a separate record for each format at the same name can support migration between formats, but each implementation enforces only the account-binding rules for the format it recognizes. A record that carries a raw account URL in `accounturi` discloses that URL, and an implementation that recognizes the raw form can accept that record without the domain and key binding that `accountdigest` provides.

RFC Editor: please remove this section, together with the reference to {{?RFC7942}}, before publication.

# Security Considerations {#security-considerations}

The requirement for CAs to ignore unrecognized parameter names other than `accounturi` ({{validation-record-format}}, item 1) means that a future extension must be designed so that a CA that ignores it does not create a security vulnerability. Extensions that require strict enforcement should use alternative mechanisms, such as separate record types or explicit version negotiation.

## Persistent Record Risks {#persistent-record-risks}

The persistence of validation records creates extended windows of vulnerability compared to traditional ACME challenge methods. If an attacker gains control of a DNS zone containing persistent validation records, they can potentially obtain certificates for the validated domains until the validation records are removed or modified.

Clients SHOULD protect validation records with DNS security measures, including:

- Using DNS providers with strong authentication and access controls
- Implementing DNS Security Extensions (DNSSEC) where possible
- Monitoring DNS zones for unauthorized changes
- Regularly reviewing and rotating validation records

## Account Binding Security {#account-binding-security}

The `accountdigest` parameter binds domain validation to the ACME account identified by the `accountdigest` value. This binding is only as secure as the account itself.

The security of this method depends on protecting the ACME account's current private key, which authenticates requests to the CA. An attacker who compromises that key can authenticate as the account and use qualifying persistent records without further DNS access, including dormant records computed with prior keys that remain eligible under the CA's current policy (see {{verification-procedure}}). The attacker does not need the corresponding old private keys. Still-valid authorizations can also support issuance within their existing scope and expiration. Issuance remains subject to the CA's authorization and policy checks; account-key compromise does not guarantee immediate issuance. The persistence of the records makes secure account-key management important throughout their effective lifetime.

CAs SHOULD protect accounts with measures including:

- Strong authentication requirements for ACME accounts
- Account activity monitoring and anomaly detection
- Rapid account revocation capabilities
- Regular account security reviews
- Account key rotation policies and procedures

Clients SHOULD protect their ACME account keys with the same level of security as they would protect private keys for high-value certificates.

### Account Key Rotation {#account-key-rotation}

When an account key rotates following the procedures defined in {{!RFC8555}}, Section 7.3.5, the ACME account URL remains unchanged. Recomputing `accountdigest` with the new account key produces a different value because `key` is an input to the hash. Published records remain unchanged until republication. Whether a record computed with the former key can satisfy a later validation attempt depends on the CA's prior-key acceptance policy ({{verification-procedure}}). Such a record can cease to qualify immediately after rollover, even if its `persistUntil` timestamp has not passed.

Clients SHOULD republish `_validation-persist` records with `accountdigest` recomputed under the new current key promptly after a successful rollover. Without republication, subsequent validation can fail when the CA no longer accepts the prior key. If the CA accepts no prior keys, even prompt republication can leave a validation gap while the new DNS data becomes available. Clients can plan republication with the DNS publisher before rollover using the CA's documented policy; this specification does not guarantee an overlap period. On a CA that accepts no prior keys, a subscriber can avoid a validation gap either by publishing an additional record computed with a replacement key alongside the current record sufficiently ahead of `keyChange` for the additional record to become available and cached RRsets lacking it to expire (removing the superseded record after successful rollover, or removing the replacement record and destroying the unused key if the rollover is aborted) or by migrating to a new ACME account.

These rules govern subsequent `dns-persist-01` verification and do not invalidate existing authorizations or orders merely because the account key changes. As specified in {{!RFC8555}}, Section 7.3.5, the server MUST NOT invalidate pending orders or authorization transactions based on a change of account key. A subsequent validation attempt still applies the requirements in {{verification-procedure}}.

### Account Identifier Privacy {#account-uri-privacy}

Because `_validation-persist` TXT records are publicly queryable and long-lived, the `accountdigest` value is visible to any party that queries DNS. With a cleartext account identifier, the same value appearing in records for multiple domains would let third parties infer that those domains share the same ACME account and likely share infrastructure; this correlation risk is noted in {{!RFC8657}}, Section 5.9. The `accountdigest` value defined in this document mitigates that risk by binding `domain_name` into the digest, so a given account produces a different `accountdigest` value for each domain (see {{hashed-uri-security}}).

Domain owners who require stronger privacy can additionally use separate ACME accounts for domains that should not be correlated. The domain-omitted opt-out form (`domain_name` set to `*`, see {{validation-record-format}}) deliberately forgoes the per-domain mitigation: the same value then appears in every record that uses it, so a bulk observer can link those domains. A domain owner who uses the opt-out to reuse one record across domains accepts that linkage.

### Account-Binding Digests {#hashed-uri-security}

The `accountdigest` value is the sole account-binding form ({{validation-record-format}}). It serves two purposes: it cryptographically binds the requesting account to the domain so that a record cannot be transferred to authorize a different account, preserving the non-transferability property of {{!RFC8555}}; and it reduces the correlation exposure described in {{account-uri-privacy}}. It does not hide the account from the CA, which necessarily learns the account URL when it recomputes and validates the record.

**Source of the authorization binding.** The account holder commits to the account URL by publishing a digest computed over `account_URL`. Because the hash is collision resistant, this commitment is comparable to publishing the account URL directly, while the digest also incorporates the account key and the domain, as described below.

**Non-transferability and substitution resistance.** A raw account URL is only a URL commitment: its integrity is only as good as the channel that delivered the URL to the domain owner. If that channel is poisoned, the record binds to an account the owner did not intend, so RFC 8555 non-transferability is not preserved. The `accountdigest` value closes this gap by additionally binding the account key. A CA recomputes the digest using the requesting account's current key or an eligible prior key whose association with that account the CA has established. A digest computed for the victim's account URL cannot validate for a different account URL. Substituting only the account URL while the client hashes its own account key does not produce a record that validates for the substituted account, provided the client's key is not also eligible for that substituted account, and the attacker cannot authenticate ACME requests as the victim's account without the victim's current private key. This substitution resistance is the reason this document defines only the `accountdigest` value and does not permit a raw account URL.

**Role of the account key (privacy).** ACME account URLs are frequently low in entropy (e.g., a short, sequential account identifier of only a handful of digits). An adversary who knows a CA's account-URL structure could enumerate all plausible account URLs, hash each against a target domain, and recover the account URL behind a published digest, defeating the privacy goal. The account key's JWK Thumbprint is included as a high-entropy input that raises the cost of this enumeration.

**HTTP-01 key exposure.** The key authorization for the `http-01` challenge ({{!RFC8555}}, Section 8.3) is transmitted over cleartext HTTP and contains the same unpadded base64url SHA-256 JWK Thumbprint used as the `key` input above. An on-path observer of an `http-01` validation for the account (or a party that obtains the thumbprint from a stateless `http-01` responder or published client logs) therefore learns the thumbprint. Only the account URL then remains unknown when evaluating a published `accountdigest` value. The observer must still enumerate candidate account URLs and recompute the digest, so the remaining protection for that observer is limited to the entropy of the account URL.

**Binding to the record's own domain.** The digest binds `domain_name`, which is `R`, the FQDN whose Validation Domain Name the CA queries, not the FQDN of the certificate ultimately requested. This has two effects. First, the same account produces a different `accountdigest` value in every domain's record, so a bulk observer cannot correlate domains by matching identical strings, as it could with a shared cleartext account URL. Second, the digest binds the pre-alias `R` ({{normalization-algorithm}}). The CA can therefore use a record computed over a specific `domain_name` only for validation attempts using that `R`, regardless of the CNAME target, and the record cannot be lifted to a different domain. A domain owner who deliberately wants one record to authorize many names uses the domain-omitted opt-out (`domain_name` set to `*`), accepting the correlation trade-off described in {{account-uri-privacy}}.

**Digest construction.** The digest is compared for exact equality against a value the CA recomputes over a fixed field structure ({{validation-record-format}}), so there is no attacker-controlled trailing input, and length-extension of the digest yields nothing an attacker can use. The `length_of_domain` prefix and the fixed 43-octet `key` make every field boundary unambiguous regardless of which octets appear in `domain_name` or `account_URL`, so no field can be shifted into another to construct a colliding preimage. The `key` uses the unpadded base64url thumbprint representation already present as the second component of an ACME key authorization ({{!RFC8555}}, Section 8.1), avoiding an unnecessary decode step.

**Uniqueness of the binding.** The digest commits to the exact account URL and account key input. Distinct account URLs or key inputs yield distinct bindings except with negligible collision probability under the accepted hash algorithm. Account URLs must not be reassigned, as specified in {{pre-provisioning-records}}. A single account can have multiple values because the domain, account key, or accepted hash algorithm can differ.

**Acceptance of prior keys.** Optional acceptance of records computed with prior account keys can preserve validation continuity across key rollover, subject to the CA's current policy and the live account-status requirements in {{verification-procedure}}. The record remains bound to the account URL used when it was provisioned. Retaining a historical public key thumbprint does not allow a retired private key to authenticate subsequent ACME requests. Registering a new account with that key produces a different account URL and therefore a different `accountdigest`.

A requester authenticating with the original account's current key can use an otherwise qualifying record computed with an eligible prior key, including a dormant record that was never previously validated, without possessing the corresponding old private key. This also applies to an attacker who compromises the current account key. Retiring prior keys from `dns-persist-01` acceptance limits which historical records qualify, but does not by itself contain an account compromise: other qualifying records and still-valid authorizations can remain usable. Account deactivation overrides acceptance of both current-key and prior-key records. DNS record removal and `persistUntil` have the timing and reuse effects described in {{revocation-and-invalidation}} and {{validation-data-reuse}}.

**Limits of the privacy protection.** This construction is a best-effort obfuscation, not a cryptographically strong privacy mechanism. It resists bulk correlation and casual enumeration of account URLs, but a determined adversary with a priori knowledge of candidate account URLs and their account keys can recover the true account URL. Domain owners who require stronger unlinkability SHOULD use separate ACME accounts for domains that must not be correlated.

## Subdomain Validation Risks {#subdomain-validation-risks}

The `policy=wildcard` value serves as the explicit mechanism for domain owners to opt in to broader validation scopes. Organizations using this feature SHOULD carefully control subdomain delegation and monitor for unauthorized subdomains.

Risks include:

- Subdomain takeover attacks where abandoned subdomains are claimed by attackers
- Unauthorized certificate issuance for subdomains controlled by different organizations
- Confusion about which entity has authority over specific subdomains

Organizations considering the use of subdomain validation SHOULD:

- Maintain strict control over subdomain delegation
- Implement monitoring for subdomain creation and changes
- Consider limiting subdomain validation to specific, controlled scenarios
- Provide clear governance policies for subdomain certificate authorization

Operators of shared parent domains whose provisioning interfaces let tenants create arbitrary child labels SHOULD reserve the `_validation-persist` and `_ip-validation-persist` labels so that no tenant can create them. A tenant-created `policy=wildcard` record at a shared parent would otherwise authorize that tenant's account for the parent and its other tenants.

## IP Address Validation Risks {#ip-validation-risks}

When `dns-persist-01` is used for an `ip` identifier ({{ip-address-validation}}), authorization derives from control of the `_ip-validation-persist.<R>` node in the `in-addr.arpa` or `ip6.arpa` reverse DNS tree. In many deployments, reverse-zone delegation is held by the upstream network provider, hosting operator, or address-space registrant rather than the operator of the individual host. {{!RFC8738}}, Section 7 prohibits `dns-01` for IP identifiers (see also Section 9.1 of that RFC). Unlike `dns-01`, `_ip-validation-persist` uses a dedicated underscore label (`_ip-validation-persist`), binds both the CA (`issuer-domain-name`) and the ACME account (`accountdigest`), forbids `PTR` target indirection, and ignores `policy=wildcard` so a single authorization covers only one IP address.

Because the reverse-zone operator controls all nodes within its delegated zone, it can still synthesize TXT responses for any address in that zone. For example, it can publish a DNS wildcard TXT record such as `*.2.0.192.in-addr.arpa` carrying a `domain_name=*` `accountdigest` value, which can answer both `_ip-validation-persist.<R>` and `_validation-persist.<R>` queries where no closer node intervenes.

If an IP address is reassigned while a persistent `_ip-validation-persist.<R>` record (or CNAME delegation) remains in place, the prior holder's account could continue to validate the address until the record is removed and any existing authorizations expire. The reverse-zone operator SHOULD remove `_ip-validation-persist.<R>` records upon address reassignment. The reverse-zone operator SHOULD also use `persistUntil` ({{persist-until-parameter-considerations}}) to bound persistent records to the expected address allocation period. Address holders and CAs SHOULD account for reverse-zone delegation boundaries in their threat models.

## Cross-CA Validation Reuse {#cross-ca-validation-reuse}

A CA MUST verify both the `issuer-domain-name` and the account binding as specified in {{verification-procedure}}. An Issuer Domain Name can be recognized by more than one CA ({{directory-issuer-domain-names}}). Including the exact account URL in the digest distinguishes account namespaces that use different URLs. The digest does not independently distinguish CAs that recognize the same issuer name and the same account URL and key. Deployments requiring separate authorizations for such issuance systems need Issuer Domain Names recognized separately by those systems, or distinct account URLs for their account namespaces.

## Record Tampering and Integrity {#record-tampering-and-integrity}

DNS records are generally not authenticated end-to-end, making them potentially vulnerable to tampering. CAs SHOULD implement additional integrity checks where possible and consider the overall security posture of the DNS infrastructure when relying on persistent validation records.

Additionally, CAs SHOULD protect their `ACME directory URL` with appropriate security measures. Using DNSSEC to protect the CA's `ACME directory URL` is RECOMMENDED. An attacker who compromises the DNS for a CA's `ACME directory URL` could disrupt validation or, in some cases, impersonate the CA. While this is a systemic DNS security risk that extends beyond this specification, it is amplified by any mechanism that relies on DNS for identity.

## Issuer Domain Name Normalization and Limits {#issuer-domain-name-limits}

The `issuerDomainNames` field requires lowercase ASCII domain names, with internationalized labels represented as A-labels and no trailing dot. Clients use these advertised names unchanged when constructing records. CAs compare the parsed issuer name using Simple String Comparison, as specified in {{validation-record-format}}. An issuer name that differs in case from an advertised name does not match. The issue-value syntax prohibits Unicode input and trailing dots in the issuer name. The order of names in the array has no significance.

The 10-entry limit on `issuerDomainNames` bounds the size of the advertised list and the work needed to process it.

## CAA Interaction {#caa-interaction}

The `dns-persist-01` validation method is a valid `validationmethods` parameter value for CAA records per {{!RFC8657}}. The `accountdigest` parameter in a `dns-persist-01` TXT record and the `accounturi` parameter in a CAA record are independent mechanisms. For ACME, CAA `accounturi` identifies the account using its account-object URL ({{!RFC8657}}, Section 3.1). The TXT `accountdigest` instead contains the algorithm identifier and digest defined in {{validation-record-format}}. A CA evaluates each mechanism under its own rules; this document does not change CAA `accounturi` syntax or processing. A comma-separated `validationmethods` list in CAA authorizes issuance when any one listed method is used ({{!RFC8657}}, Section 4). Combining `dns-persist-01` with a second mandatory check such as certificate-key attestation is therefore enforced through CA order policy rather than a CAA `validationmethods` list (see {{certificate-key-attestation}}).

## DNS Security Measures {#dns-security-measures}

### DNSSEC {#dnssec}

DNS Security Extensions (DNSSEC) {{!RFC9364}} provide cryptographic authentication of DNS data, ensuring that the validation records retrieved by a CA are authentic and have not been tampered with. CAs SHOULD use a DNSSEC-validating resolver when querying `dns-persist-01` TXT records. Without DNSSEC validation, the CA cannot detect invalid DNSSEC signatures and may accept forged responses even when the zone is signed. If a CA performs DNSSEC validation, it MUST treat validation failure (e.g., expired signatures, broken chain of trust) as a challenge failure and MUST NOT use the record for domain validation. This requirement is stricter than the general DNSSEC guidance in {{!RFC8555}} because `dns-persist-01` records are long-lived and a reusable record makes authentic DNS responses important throughout its lifetime.

### Multi-Perspective Validation {#multi-perspective-validation}

Multi-Perspective Issuance Corroboration (MPIC) is a technique to validate domain control from multiple network vantage points. This is a critical defense against localized network attacks, such as Border Gateway Protocol (BGP) hijacking and DNS spoofing, which could otherwise lead to certificate mis-issuance.

For CAs subject to requirements like the CA/Browser Forum Baseline Requirements, MPIC is essential to domain validation. For private PKI systems where the network topology is well-known and such localized attacks are not part of the threat model, operators might reasonably judge MPIC unnecessary.

More than one `accountdigest` value can qualify for the same account at a Validation Domain Name (for example, a domain-bound value and a domain-omitted `*` value), and qualifying records can carry different `persistUntil` timestamps and `policy` parameters. Perspectives can therefore select different qualifying records during the same validation attempt. An attacker on one perspective's network path can also alter a record, for example by removing `persistUntil` or adding `policy=wildcard`, while other perspectives observe the authentic record. This document does not specify how a CA corroborates observations across perspectives. The CA's MPIC policy and any applicable root program requirements govern corroboration. Such policy adds to, and does not replace, the requirements in {{validation-record-format}} and {{verification-procedure}} and the DNSSEC failure handling in {{dnssec}}. For example, a policy can require every corroborating perspective to observe the same `accountdigest` value, and any required `policy=wildcard` parameter, that the primary perspective relied on. Limiting the Validation Data Reuse Period (for example, to a few hours) also bounds exposure when perspectives observe different `persistUntil` values. This approach avoids comparing `persistUntil` timestamps across perspectives, where a single stale or manipulated perspective could otherwise shorten authorization lifetimes across a quorum.

## Validation Data Reuse {#validation-data-reuse}

This validation method is designed for persistence and reuse. The period for which a CA may rely on validation data is its `Validation Data Reuse Period` (as defined in {{conventions-and-definitions}}), bounded by the CA's own policy, applicable root program requirements, and any `persistUntil` constraint on the record ({{validation-record-format}}). The DNS TTL of the `_validation-persist` record governs caching at the DNS layer only; it is not a validation data reuse limit, and a CA MUST NOT derive the effective validation data reuse period from the record's observed TTL.

CAs MAY reuse validation data obtained through this method for the duration of their Validation Data Reuse Period, subject to the `expires` constraint established by any `persistUntil` parameter on the validated record (see {{validation-record-format}}). For a validation attempt that queries DNS, removing or changing the TXT record takes effect after resolver caches expire, as described in {{revocation-and-invalidation}}. Record removal or later modification of `persistUntil` in DNS does not retroactively invalidate or shorten previously obtained validation data before its established authorization expiration.

## persistUntil Parameter Considerations {#persist-until-parameter-considerations}

The `persistUntil` parameter provides domain owners with direct control over the validity period of their validation records. CAs and clients should be aware of the following considerations:

- Domain owners should set expiration dates for validation records that balance security and operational needs. To avoid unexpected validation failures during certificate renewal, domain owners are advised to:
   - Align `persistUntil` values with certificate lifetimes or planned maintenance intervals
   - Monitor or set reminders for `persistUntil` expirations
   - Document `persistUntil` practices in certificate management procedures
   - Automate updates to validation records with new `persistUntil` values during certificate renewal workflows
- CAs MUST parse and apply the `persistUntil` timestamp as specified in {{validation-record-format}}.

## Revocation and Invalidation of Persistent Authorizations {#revocation-and-invalidation}

The persistent nature of `dns-persist-01` authorizations means that a valid DNS TXT record can grant control for an extended period, potentially even if the domain owner's intent changes or if the associated account key is compromised.

There are two primary revocation and invalidation actions:

1. **Remove DNS record:** Removing the corresponding DNS TXT record from the Validation Domain Name prevents new `dns-persist-01` validations after resolver caches expire; it does not invalidate an existing authorization object. This action is available to the domain owner and does not require CA involvement.
2. **Deactivate ACME account:** If account-key compromise is suspected, the account bound by the record can be deactivated as specified in {{!RFC8555}}, Section 7.3.6. Per the deactivation rule in {{verification-procedure}}, a CA MUST NOT accept an `accountdigest` value computed from any key of a deactivated account; new validations fail without waiting for DNS caches to expire, and deactivation overrides current-key and prior-key acceptance.

   If an attacker who compromised the account key has already performed a key rollover ({{!RFC8555}}, Sections 7.3.5 and 11.1), the legitimate holder's prior key can no longer authenticate an in-band deactivation request. In that case, CAs SHOULD provide an out-of-band account deactivation mechanism ({{account-binding-security}}), subject to identity verification commensurate with the account's issuance capability. DNS record removal (item 1) remains directly available to the domain owner.

   RFC 8555 prohibits further requests authorized by the deactivated account's key, but cancellation of already-pending operations, such as certificate orders, is a SHOULD rather than an unconditional requirement. Deactivation therefore does not guarantee that every pending issuance operation is canceled. RFC 8555 also recommends against revoking already-issued certificates solely because the account was deactivated.

{{tab-revocation-actions}} summarizes the applicability and timing of these actions:

| Action | Effect |
|---|---|
| Remove DNS record | New validations fail after resolver cache expiry; domain-owner action, no CA involvement |
| Deactivate ACME account | New validations fail immediately; overrides current-key and prior-key acceptance (see {{verification-procedure}}) |
{: #tab-revocation-actions title="Effects of DNS Record Removal and Account Deactivation"}

ACME clients SHOULD provide clear mechanisms for users to perform the actions below; without those mechanisms, operators are more likely to leave stale or unintended authorizations published in DNS:

- Remove the `_validation-persist` DNS TXT record.
- Monitor the presence and content of their `_validation-persist` records to confirm that they reflect the intended authorizations.

CAs implementing this method MUST:

- During a validation attempt, fail validation if no retrieved TXT record satisfies all requirements of this specification (for example, because the record was removed, or because no record has a matching `issuer-domain-name`, a qualifying `accountdigest`, and any required `policy`).

- Respect the `persistUntil` constraint as specified in {{validation-record-format}}, setting authorization expiration to no later than the specified timestamp and rejecting new validation attempts after the timestamp elapses.

- Handle failed challenges as specified in {{verification-procedure}} and {{ca-implementation-guidelines}}; apply the fallback in {{just-in-time-validation}} when a Just-in-Time lookup finds no qualifying record.

While this method provides a persistent signal of control, the fundamental ACME authorization object (as defined in {{!RFC8555}}) remains subject to its own lifecycle, including expiration. A persistent DNS record can support repeated validation attempts. Each valid authorization object has its own `expires` timestamp; retaining the DNS record does not automatically extend that timestamp.

# Privacy Considerations {#privacy-considerations}

This section addresses the privacy considerations described in {{?RFC6973}}. A `_validation-persist` record is public and long-lived. Anyone who can query DNS can observe it for as long as it is published.

Correlation of domains through account identifiers:
: A cleartext account URL in many records would let an observer link the domains that share an ACME account. By default, the `accountdigest` value binds each value to its record domain, so a single account publishes a different value at each domain name, even when those names are in the same DNS zone ({{account-uri-privacy}}). Distinct values prevent linking by string comparison only. Records can still be linked through other shared features, such as identical `persistUntil` values or simultaneous republication after a key rotation ({{account-key-rotation}}). Removed records can remain visible in passive DNS archives. The mitigation is best-effort and has limits; see {{hashed-uri-security}}.

Choices that weaken the mitigation:
: The domain-omitted opt-out ({{validation-record-format}}) publishes the same value in every record that uses it. A CAA `accounturi` parameter ({{caa-interaction}}) publishes the account URL itself. Publishing a separate `accounturi` TXT record at the same Validation Domain Name for a validation method or earlier revision that uses raw account URLs similarly exposes the account URL in DNS. Sharing the account URL with a DNS operator or other third party lets that party link the account's records ({{pre-provisioning-records}}). Domain owners who need domains to stay unlinked can use separate ACME accounts.

Information revealed by the record's presence:
: A record reveals an intended CA authorization for its domain. Its optional `persistUntil` value reveals the record's stated cutoff for new validation attempts. Authorization objects created from earlier validations have their own expiration times ({{validation-data-reuse}}). Records under `_ip-validation-persist` reveal which addresses an operator has prepared for certificates. These facts may expose deployment structure that the domain or address holder considers private.

Information held by the CA:
: The CA learns which domains and addresses have authorized each account when it validates them, as with other ACME challenges. It knows each account's URL and current key and can retain prior key thumbprints under its policy ({{verification-procedure}}). These values let it test published records for an account match, including pre-provisioned records for which no order was placed, without a new action by the account holder. Thumbprints retained for audit or another purpose can still support this correlation even when the keys are no longer eligible for validation. Exposure of the stored associations can weaken the correlation mitigation described in {{hashed-uri-security}}.

Information returned in errors:
: Optional human-readable `detail` messages indicating `persistUntil` expiration are restricted in {{error-handling}} to otherwise qualifying records for the live requesting account and matching issuer so they do not disclose another account's or CA's record state.

# IANA Considerations {#iana-considerations}

## ACME Validation Methods Registry {#acme-validation-methods-registry}

IANA is requested to register the following entries in the "ACME Validation Methods" registry:

| Label | Identifier Type | ACME | Reference |
|---|---|---|---|
| dns-persist-01 | dns | Y | This document |
| dns-persist-01 | ip | Y | This document |
{: #tab-iana-validation-methods title="ACME Validation Methods Registrations"}

## Underscored and Globally Scoped DNS Node Names Registry {#dns-node-names-registry}

IANA is requested to register the following entries in the "Underscored and Globally Scoped DNS Node Names" registry defined in {{!RFC8552}}:

| RR Type | _NODE NAME | Reference |
|---|---|---|
| TXT | _validation-persist | This document |
| TXT | _ip-validation-persist | This document |
{: #tab-iana-node-names title="Underscored and Globally Scoped DNS Node Names Registrations"}

## ACME Directory Metadata Fields {#acme-directory-metadata-field}

IANA is requested to register the following entry in the "ACME Directory Metadata Fields" registry defined in {{!RFC8555}}, Section 9.7.6:

| Field Name | Field Type | Reference |
|---|---|---|
| issuerDomainNames | array of string | This document |
{: #tab-iana-directory-metadata title="ACME Directory Metadata Field Registration"}

# Implementation Requirements and Guidance {#implementation-considerations}

When designing future extensions to this specification, new parameters SHOULD be designed to degrade gracefully when ignored by CAs that do not recognize them. Parameters that fundamentally change the security properties of the validation SHOULD NOT be introduced without a version negotiation mechanism.

## DNS Record Size Considerations {#dns-record-size}

The RDATA of the TXT record, which contains the `issue-value`, may become large when the issuer name or optional parameters are long. With `sha-256`, the `accountdigest` value is 51 ASCII octets: eight for `sha-256/` and 43 for the unpadded base64url digest. While the total size of a TXT record's RDATA can be up to 65,535 octets, it must be formatted as a sequence of one or more character-strings, where each string is limited to 255 octets in length.

**Client Implementation Guidelines:**

- Clients MUST properly handle the creation of TXT records where the RDATA exceeds 255 octets. As specified in {{!RFC1035}}, Section 3.3.14, the RDATA MUST be published as one or more character-strings, each containing at most 255 octets; the issue-value is the concatenation of their contents in order, with no separators added. The example below uses quoted master-file syntax ({{!RFC1035}}, Section 5.1); the quotation marks are not part of the data. For example:

~~~ dns
_validation-persist.example.com. IN TXT ("first-255-bytes..."
" ...remaining-bytes")
~~~
{: #ex-long-txt-record title="Multi-String TXT Record Format"}

## Domain Name Normalization Algorithm {#normalization-algorithm}

Clients and CAs MUST derive `domain_name` from `R`: the Validation Domain Name that the CA queries, with its leading `_validation-persist` label removed. A CA follows CNAME aliases at the Validation Domain Name as for any TXT query; `domain_name` remains `R`, never a CNAME target. For `ip` identifiers, they MUST instead use the Reverse Zone Domain Name `R` specified in {{ip-record-and-scope}}. The input MUST be a valid DNS name in ASCII, with internationalized labels represented as valid A-labels ({{!RFC5890}} and {{!RFC5891}}). An optional trailing root-label dot is permitted.

Name selection and validation MUST occur before this procedure. Implementations MAY reuse validation performed when accepting an ACME identifier or selecting a name for provisioning. Any conversion of user-supplied Unicode to A-labels occurs during name selection, outside this procedure. Implementations MUST reject non-ASCII input to this procedure.

Clients and CAs MUST apply the following steps in order:

1. Replace each ASCII uppercase letter `A` through `Z` with its lowercase equivalent. Leave all other octets unchanged.
2. Remove the trailing root-label dot, if present.

The resulting ASCII octets are the `domain_name` input to {{validation-record-format}}. Clients and CAs MUST NOT perform Unicode mapping, normalization, or conversion during this procedure. It does not apply to the explicit `*` opt-out defined in {{validation-record-format}}.

For example, `EXAMPLE.com.` produces `example.com`, and `XN--FA-HIA.example.` produces `xn--fa-hia.example`. The names `xn--fa-hia.example` and `fass.example` remain distinct.

## CA Implementation Guidelines {#ca-implementation-guidelines}

CAs implementing this validation method should consider:

- Establishing clear policies for Issuer Domain Name disclosure in Certificate Policies and Certification Practice Statements
- Creating account security monitoring and incident response procedures
- Providing clear documentation for clients on proper record construction

### Error Handling {#error-handling}

Where this document does not mandate a specific error type, a CA implementing the "dns-persist-01" validation method SHOULD return the following ACME error types so that clients can tell validation failures apart. A CA that returns other error types can prevent clients from distinguishing syntax errors, challenge-response mismatches, and policy rejections.

- CAs SHOULD return a `malformed` error (as defined in {{!RFC8555}}) when the challenge response or TXT record has invalid syntax. Examples include:
   - an `ancestorDomain` value that is not a valid lowercase A-label proper ancestor within the DNS length limits ({{subdomain-implementation-requirements}});
   - a POST attempting to modify `ancestorDomain` on an accepted `pending`, `processing`, or finalized challenge ({{challenge-response-and-verification}});
   - a `{}` response for which `_validation-persist.<A>` would exceed the DNS length limits ({{subdomain-implementation-requirements}}, item 2);
   - duplicate occurrences of a recognized parameter;
   - invalid timestamp format in the `persistUntil` parameter;
   - missing mandatory `accountdigest` parameter;
   - an `accounturi` parameter in the record ({{validation-record-format}}, item 1);
   - an `accountdigest` value that does not have the required algorithm/digest form (for example, an algorithm identifier the CA does not accept or a digest that is not valid unpadded base64url of the expected length); and
   - other syntactic violations of the formats specified in this document.

   For syntax errors detected in retrieved DNS TXT records (rather than the client's HTTP request payload) where this specification does not mandate a specific error type, a CA MAY return `incorrectResponse` instead of `malformed`. This choice lets the CA maintain a uniform challenge-failure disclosure policy.

- CAs SHOULD return an `incorrectResponse` error (as defined in {{!RFC8555}}) when DNS validation completes and establishes that retrieved TXT records do not satisfy the challenge requirements, including:
   - a completed lookup establishes that no qualifying TXT record is present at the Validation Domain Name (DNS query, timeout, and DNSSEC validation failures SHOULD instead use the `dns` error type defined in {{!RFC8555}}, Section 6.7);
   - the `accountdigest` in the DNS TXT record does not match a candidate computed for the requesting account's current key or an eligible prior key ({{verification-procedure}}), including a record computed with a prior key the CA no longer accepts;
   - the `persistUntil` timestamp has expired;
   - the `issuer-domain-name` in the DNS TXT record does not match any of the values provided in the `issuerDomainNames` array of the challenge object; and
   - the record lacks `policy=wildcard` when required for a wildcard authorization, an {{!RFC9444}} `subdomainAuthAllowed` authorization, or a challenge response specifying `ancestorDomain`.

   When no record satisfies validation, a CA MAY include a human-readable `detail` message ({{!RFC8555}}, Section 6.7) on the `incorrectResponse` error indicating that `persistUntil` has expired if at least one retrieved record has valid syntax, uses an accepted hash algorithm, matches one of the challenge's `issuerDomainNames` ({{validation-record-format}}), matches the live requesting account's current key or an eligible prior key ({{verification-procedure}}), satisfies any applicable `policy=wildcard` requirement, and fails solely because its `persistUntil` timestamp has passed. A CA MUST NOT include a `detail` message indicating `persistUntil` expiration unless such a record is present, and any such detail MUST refer only to records meeting those conditions. This rule keeps expiration details from disclosing the state of another account's or CA's records.

- CAs SHOULD return an `unauthorized` error (as defined in {{!RFC8555}}) when a request is declined under item 4 or 7 of {{subdomain-implementation-requirements}}, or is otherwise disallowed by the CA's policy.

These error types apply to validation attempts on individual challenges. When multiple records in the same resource record set (RRset) fail validation for different reasons and no record satisfies validation, choosing between `incorrectResponse` and `malformed` according to CA policy (where this document does not mandate a specific error type) avoids requiring a fixed evaluation order between the two. Records that cannot be parsed to a matching `issuer-domain-name` are ignored as specified in {{multiple-issuer-support}}. In the case of Just-in-Time validation (see {{just-in-time-validation}}), a CA that finds a pre-existing DNS TXT record that does not meet validation requirements does not return an error. Instead, the CA proceeds with the standard authorization flow by issuing a new `pending` challenge.

{{tab-error-handling-summary}} summarizes the challenge-response, DNS validation, and Just-in-Time outcomes for common failure conditions. DNS-validation rows apply when no retrieved record satisfies validation after issuer filtering, and retain the normative strength specified above:

| Failure Condition | Stage | Challenge Outcome | Just-in-Time Outcome |
| :--- | :--- | :--- | :--- |
| Invalid `ancestorDomain` syntax, length, non-ancestor, or `R == A`; `ancestorDomain` sent for `ip` authorization; modifying `ancestorDomain` after acceptance; `{}` when `_validation-persist.<A>` is too long | Challenge POST (HTTP) | `malformed` (challenge state unchanged) | N/A |
| Request declined under the public-suffix guidance, or CA policy disallows ancestor | Challenge POST (HTTP) | `unauthorized` (challenge state unchanged) | Suffix-level refusal: no `valid` transition, `pending` challenge issued; ancestor-selection refusal: N/A |
| Discontinued `<hash-alg>` token in TXT record ({{validation-record-format}}, item 3) | DNS Validation | `malformed` or `incorrectResponse` (`invalid`) | Fall back to `pending` challenge |
| Other TXT syntax violation (duplicate recognized parameter, missing `accountdigest`, `accounturi` present, invalid `persistUntil` integer, malformed `accountdigest` value) | DNS Validation | `malformed` or `incorrectResponse` (`invalid`) | Fall back to `pending` challenge |
| Record matches syntax, hash algorithm, issuer, live requesting account (current or eligible prior key), and scope but fails solely due to expired `persistUntil` (no other record validates) | DNS Validation | `incorrectResponse` (`invalid`), optionally with a `detail` message indicating expiration | Fall back to `pending` challenge |
| Completed lookup finds no qualifying TXT record, `issuer-domain-name` mismatch, `accountdigest` mismatch under the current prior-key policy, or missing required `policy=wildcard` | DNS Validation | `incorrectResponse` (`invalid`) | Fall back to `pending` challenge |
| DNS query, timeout, or DNSSEC validation failure | DNS Validation | `dns` (`invalid`) | Fall back to `pending` challenge |
{: #tab-error-handling-summary title="Summary of Validation Failure Conditions and ACME Outcomes"}

To mitigate potential denial-of-service risks, including from accounts with retained key rollover history, CAs MUST rate-limit failed validation attempts per domain and account.

Failed-validation rate limits do not bound the computation of an individual validation attempt, including one that succeeds. A CA needs to examine only prior keys eligible under its current acceptance policy, not all thumbprints retained for other purposes. CAs SHOULD limit the storage and verification work associated with prior keys, using limits on retained and accepted history or other resource controls appropriate to their policy. Without such controls, repeated account-key rollover can cause excessive storage growth or validation work. A finite bound on the number of eligible prior keys limits the number of candidate computations per validation attempt; limits or quotas on `keyChange` operations and admitted validation attempts can provide additional protection. Within an individual attempt, implementations can avoid repeated hashing across multiple TXT records by computing candidate `accountdigest` values once per eligible key and comparing them across the RRset. A CA MUST NOT use retained prior-key thumbprints to authenticate ACME requests or to resolve a JWK to an account.

## Client Implementation Guidelines {#client-implementation-guidelines}

ACME clients implementing this validation method should consider:

- Implementing secure DNS record management practices
- Providing clear user interfaces for managing persistent validation records
- Implementing validation record monitoring and alerting
- Handling validation failures, including `incorrectResponse` responses when a record's `persistUntil` timestamp has passed
- Considering the security implications of persistent records in their threat models

Clients that delegate record publication to third parties (such as DNS providers) MUST perform the pre-publication account check specified in {{pre-provisioning-records}} before transmitting inputs.

Clients SHOULD account for the CA's documented prior-key acceptance policy when planning account-key rollover and record republication. Otherwise, a record that remains present in DNS and has not reached `persistUntil` can nevertheless fail validation after rollover. Clients cannot assume a minimum acceptance period for prior keys. Where another party publishes the records, the client needs to coordinate the update with that party; the rollover and publication timing considerations in {{account-key-rotation}} apply.

Clients that manage or provision `_validation-persist` records SHOULD inspect their own local provisioning state (rather than relying on a DNS lookup) before initiating a new order. Such clients SHOULD warn the operator if a record's `persistUntil` value has already expired or is likely to expire before validation completes. A client that skips this check risks initiating a validation attempt that the CA can reject with an `incorrectResponse` error (see {{ca-implementation-guidelines}}) instead of reporting an actionable, locally diagnosed cause. An unexpired `persistUntil` value does not establish that the record's account key remains eligible under the CA's current policy.

When using `ancestorDomain` for a `dns` authorization ({{selecting-ancestor-domain}}), using the record domain `R` recorded in configuration or local provisioning state avoids extra DNS queries and ambiguity when multiple ancestors carry records. A client that instead searches DNS for an existing `_validation-persist` record can walk upward from the immediate parent of `A` (most-specific ancestor first) with a small step limit, avoiding queries at or above known public suffixes, single-label TLDs, and the DNS root unless configured for a single-organization suffix. Before submitting the challenge response, checking locally that a candidate record has an `issuer-domain-name` matching an entry in the challenge's `issuerDomainNames` ({{validation-record-format}}), includes `policy=wildcard`, does not contain an `accounturi` parameter, and has not passed any `persistUntil` timestamp avoids failing the challenge against unrelated or planted records on shared parent domains ({{subdomain-validation-risks}}). When the current account key provisioned the record, the client can also check that its `accountdigest` matches the expected value for `R` or `*`. A record provisioned under an earlier account key can still be accepted if that key remains eligible under the CA's current policy ({{verification-procedure}}), even though the record will not match a hash computed from the client's current key alone. A client cannot infer prior-key acceptance merely from the continued presence of the record in DNS. Ancestor discovery applies only to `dns` authorizations ({{ip-record-and-scope}}).

## DNS Provider Considerations {#dns-provider-considerations}

DNS providers supporting this validation method should consider:

- Restricting who can create, change, or delete validation records
- Providing audit logging for validation record changes
- Considering dedicated interfaces or APIs for ACME validation record management
- Supporting workflows in which the provider computes and publishes `_validation-persist` records on a domain owner's behalf from the shareable values listed in {{pre-provisioning-records}}, none of which include private key material
- Never requesting or storing ACME account private keys, which no record-management operation described in this document requires
- Providing inventory and audit views of `_validation-persist` records to support the inventory practices described in {{pre-provisioning-records}}
- Removing the record previously published for an ACME account when publishing a replacement record for a different account on the domain owner's behalf, unless the owner asks to keep both ({{multiple-issuer-coexistence}}, {{multiple-issuer-management}})

# Examples {#examples}

## Basic Validation Example (FQDN Only) {#basic-validation-example}

For validation of "example.com" by a CA using "authority.example" as its Issuer Domain Name, where the validation should only apply to "example.com":

1.  CA provides challenge object with a list of valid Issuer Domain Names:

    ~~~ json
    {
      "type": "dns-persist-01",
      "url": "https://ca.example/acme/chall/5678",
      "status": "pending",
      "issuerDomainNames": ["authority.example", "ca.example.net"]
    }
    ~~~
    {: #ex-basic-challenge-object title="Basic Validation Challenge Object"}

2.  Client chooses one of the provided Issuer Domain Names (e.g., "authority.example"), computes its `accountdigest` value as shown in {{hashed-uri-example}}, and provisions a DNS TXT record (note the absence of a `policy` parameter for scope):

    ~~~ dns
    _validation-persist.example.com. IN TXT (
      "authority.example; accountdigest=sha-256/"
      "5SQm7n6tPh2-PlLbCKGnViTXX5z19SCN4cPGQHSk-kw")
    ~~~
    {: #ex-basic-txt-record title="Basic Validation Record"}

3.  CA validates the record through DNS queries. This validation is sufficient only for "example.com".


## Account-Binding Digest Example {#hashed-uri-example}

This example validates "example.com" using an `accountdigest` value ({{validation-record-format}}) and serves as a test vector. The hash inputs are:

- `length_of_domain`: `0x0b` (the domain `example.com` is 11 octets)
- `domain_name`: `example.com`
- `key`: the 43 ASCII octets of `NzbLsXh8uDCcd-6MNwXF4W_7noWXFZAfHkxZsRGC9Xs`, the unpadded base64url encoding of the account's current SHA-256 JWK Thumbprint {{!RFC7638}} (the example thumbprint from {{!RFC7638}}, Section 3.1)
- `account_URL`: `https://ca.example/acct/123`

Computing `SHA-256(length_of_domain || domain_name || key || account_URL)` and applying unpadded base64url encoding to the 32-octet digest yields:

~~~
5SQm7n6tPh2-PlLbCKGnViTXX5z19SCN4cPGQHSk-kw
~~~

With the `sha-256` algorithm identifier, the `accountdigest` value is `sha-256/5SQm7n6tPh2-PlLbCKGnViTXX5z19SCN4cPGQHSk-kw`. Using Issuer Domain Name "authority.example", the client provisions:

~~~ dns
_validation-persist.example.com. IN TXT (
  "authority.example; accountdigest=sha-256/"
  "5SQm7n6tPh2-PlLbCKGnViTXX5z19SCN4cPGQHSk-kw")
~~~
{: #ex-hashed-uri title="Account-Binding Digest Validation Record"}

To instead opt out of the domain-correlation mitigation ({{validation-record-format}}), the client sets `domain_name` to the single octet `*` (so `length_of_domain` is `0x01`), keeping the same `key` and `account_URL`. Computing `SHA-256(0x01 || "*" || key || account_URL)` and applying unpadded base64url encoding to the digest yields:

~~~
NpDnSwUthQK8zCgFdefYxAdAVPnygMLbs9US6oO-5ug
~~~

The resulting `accountdigest` value, `sha-256/NpDnSwUthQK8zCgFdefYxAdAVPnygMLbs9US6oO-5ug`, does not depend on the domain and can be reused across domains (see {{validation-record-format}}).

For a record provisioned at `_validation-persist.XN--FA-HIA.example.`, {{normalization-algorithm}} produces `domain_name` `xn--fa-hia.example`. Keeping the `key` and `account_URL` of the "example.com" example, the hash inputs are:

- `length_of_domain`: `0x12` (the domain `xn--fa-hia.example` is 18 octets)
- `domain_name`: `xn--fa-hia.example`

Computing `SHA-256(length_of_domain || domain_name || key || account_URL)` and applying unpadded base64url encoding to the 32-octet digest yields:

~~~
dc3zyKBvsc9_vyWQoZSyM4fgcN0d7jnr61730r7ekAw
~~~


## Pre-Provisioned Validation Example {#pre-provisioned-validation-example}

This example illustrates the pre-provisioning flow described in {{pre-provisioning-records}}: the `_validation-persist` record for "example.com" is computed and published before any order exists, by a party other than the ACME client.

1.  Prerequisite: the domain owner's ACME client has an account with the CA; the account URL `https://ca.example/acct/123` was returned in the `Location` header of the newAccount response. No order, authorization, or challenge object exists yet.

2.  The CA's directory `meta` object advertises the values needed to pre-provision a record:

    ~~~json
    {
      "meta": {
        "issuerDomainNames": ["authority.example", "ca.example.net"]
      }
    }
    ~~~
    {: #ex-preprovisioned-directory-meta title="Directory Metadata for Pre-Provisioning"}

    Per {{directory-issuer-domain-names}}, a name taken from this array satisfies the `issuer-domain-name` requirement of later `dns-persist-01` challenges from this CA while advertised, subject to the stability requirement and migration-period guidance in {{pre-provisioning-records}}.

3.  Before handing off the record inputs, the account holder satisfies the account check in {{pre-provisioning-records}} using an authenticated POST-as-GET request to the exact account URL used in the digest, `https://ca.example/acct/123`. The request has a zero-length payload: the JWS `payload` field is present and set to the empty string `""`, rather than carrying the JSON object `{}`. The client follows no redirects and verifies that the returned account object's `status` is `valid`. A successful proof for an unchanged (account URL, account key) pair can satisfy this later pre-publication check, as permitted in {{pre-provisioning-records}}. If the check is not satisfied, the handoff does not proceed.

    The domain owner then transmits the following values through an authenticated channel to the DNS operator managing the zone, a party distinct from the ACME client:

    - the account URL `https://ca.example/acct/123`;
    - the account key's public JWK Thumbprint (encoded as `NzbLsXh8uDCcd-6MNwXF4W_7noWXFZAfHkxZsRGC9Xs`, as in {{hashed-uri-example}});
    - the domain input `example.com`;
    - the algorithm identifier `sha-256`;
    - the selected Issuer Domain Name `authority.example`; and
    - the `policy` and `persistUntil` parameters the domain owner chooses (none in this example).

    The client retains the account private key; no private key material is shared. Using the same inputs and result as {{hashed-uri-example}}, that party computes the `accountdigest` value and publishes the TXT record:

    ~~~ dns
    _validation-persist.example.com. IN TXT (
      "authority.example; accountdigest=sha-256/"
      "5SQm7n6tPh2-PlLbCKGnViTXX5z19SCN4cPGQHSk-kw")
    ~~~
    {: #ex-preprovisioned title="Pre-Provisioned Validation Record"}

4.  Later, the client submits a newOrder request and receives an order object containing authorization URLs. The client retrieves the referenced authorization objects using POST-as-GET requests ({{!RFC8555}}, Section 7.5). If an authorization is pending with a `dns-persist-01` challenge, the client responds by POSTing `{}` to the challenge URL, and the CA validates the already-present record using fresh DNS data. No DNS change is needed at order time provided the record still satisfies the CA's current acceptance policy and all other validation requirements. A CA implementing Just-in-Time validation ({{just-in-time-validation}}) may instead complete the authorization's validation without a challenge-response exchange, subject to the restrictions in that section.


## Wildcard Validation Example {#wildcard-validation-example}

For validation of "*.example.com" by a CA using "authority.example" as its Issuer Domain Name:

1.  The CA provides a challenge object similar to the basic example, containing an `issuerDomainNames` array.

2.  Client chooses one of the provided Issuer Domain Names (e.g., "authority.example") and provisions a DNS TXT record at the base domain's Validation Domain Name, including `policy=wildcard`:

    ~~~ dns
    _validation-persist.example.com. IN TXT (
      "authority.example; accountdigest=sha-256/"
      "5SQm7n6tPh2-PlLbCKGnViTXX5z19SCN4cPGQHSk-kw;"
      " policy=wildcard")
    ~~~
    {: #ex-wildcard-validation title="Wildcard Policy Validation Record"}

3.  CA validates the record through DNS queries for the requested wildcard identifier. The resulting authorization has identifier value `example.com` and `wildcard` set to `true` ({{!RFC8555}}, Sections 7.1.3 and 7.1.4). The CA may also use this record to validate "example.com" and specific subdomains like "www.example.com", subject to {{wildcard-certificate-validation}} and {{subdomain-certificate-validation}}. Any required authorizations for those identifiers are handled separately; the record's applicability does not automatically complete them.

## Validation Example with persistUntil {#persist-until-example}

For validation of "example.com" with an explicit expiration date:

1.  The CA provides a challenge object similar to the basic example, containing an `issuerDomainNames` array.

2.  Client chooses one of the provided Issuer Domain Names (e.g., "authority.example") and provisions a DNS TXT record including `persistUntil`:

    ~~~ dns
    _validation-persist.example.com. IN TXT (
      "authority.example; accountdigest=sha-256/"
      "5SQm7n6tPh2-PlLbCKGnViTXX5z19SCN4cPGQHSk-kw;"
      " persistUntil=1924992000")
    ~~~
    {: #ex-persist-until title="Validation Record with Expiration Time"}

3.  CA validates the record. This validation is sufficient only for "example.com" and will not be considered valid after the specified timestamp (2031-01-01T00:00:00Z).

## Wildcard Validation Example with persistUntil {#wildcard-persist-until-example}

For validation of "*.example.com" with an explicit expiration date:

1.  The CA provides a challenge object similar to the basic example, containing an `issuerDomainNames` array.

2.  Client chooses one of the provided Issuer Domain Names (e.g., "authority.example") and provisions a DNS TXT record including `policy=wildcard` and `persistUntil`:

    ~~~ dns
    _validation-persist.example.com. IN TXT (
      "authority.example; accountdigest=sha-256/"
      "5SQm7n6tPh2-PlLbCKGnViTXX5z19SCN4cPGQHSk-kw;"
      " policy=wildcard; persistUntil=1924992000")
    ~~~
    {: #ex-wildcard-persist-until title="Wildcard Validation Record with Expiration Time"}

3.  CA validates the record for the requested wildcard identifier, with authorization scope as described in {{wildcard-validation-example}}. The record may also support validation for "example.com" and specific subdomains, but does not automatically complete authorizations for those identifiers. The validation will not be considered valid after the specified timestamp (2031-01-01T00:00:00Z).

--- back

# Acknowledgments {#acknowledgments}
{:unnumbered}

The authors acknowledge prior community work that directly informed this specification:

- The CA/Browser Forum ballot work on persistent / static DNS Domain Control Validation signals in the Baseline Requirements {{cabf-br}}. The authors acknowledge in particular Ballot SC-082 ("Clarify CA Assisted DNS Validation under 3.2.2.4.7", authored by Michael Slaughter) and Ballot SC-088 ("DNS TXT Record with Persistent Value DCV Method", also authored by Michael Slaughter). SC-088 was adopted on October 9, 2025, with an effective date of November 10, 2025. These efforts provided the policy framing and initial industry discussion motivating standardization of a reusable ACME DNS validation record.
- The formal and empirical security analysis of static / persistent DCV methods performed by Henry Birge-Lee ("Proof of static DCV security" presentation, the "Security of SC-082 Redux" paper {{birgelee-sc082-security}}, and related research). This analysis helped clarify the threat model and informed the security considerations in this document.
- The Delegated DNS Domain Validation (DDDV) Threat Modeling Tiger Team discussions and document ("Validation SC - Delegated DNS Domain Validation (DDDV) Threat Model"), whose participants contributed to broad threat enumeration. Notable contributors include Michael Slaughter (Amazon Trust Services), Corey Bonnell (DigiCert), Clint Wilson (Apple), and Martijn Katerbarg (Sectigo).

The authors also thank members of the ACME Working Group and CA/Browser Forum who provided early review, critique, and operational perspectives on persistent validation records.

# Change Log {#changelog}
{:unnumbered}

RFC Editor: please remove this section before publication.

## Since draft-ietf-acme-dns-persist-03
{:unnumbered}

- Replaced the TXT `accounturi` parameter with `accountdigest=<hash-alg>/<base64url-digest>` and removed `accountHashPrefix` and its proposed directory metadata registration ({{validation-record-format}}). The digest construction, algorithm identifiers, domain handling, and digest test vectors are unchanged. CAA `accounturi` is unchanged.
- Specified that a CA rejects a record that contains an `accounturi` parameter. One record cannot satisfy both parameter formats; separate records at the same Validation Domain Name can ({{validation-record-format}}, {{implementation-status}}).
- Retained the `dns-persist-01` challenge identifier and documented the format change from -03 and the existing incompatibility with deployed raw-account-URL revisions, including Google Trust Services' -01 implementation ({{implementation-status}}).
- Made retention and acceptance of prior account-key thumbprints optional under CA policy, while preserving current-key acceptance and live account-status checks. No minimum historical-key count or retention or acceptance period is required ({{verification-procedure}}).
- Distinguished validation eligibility from audit retention and caching, documented rollover-related record updates and possible validation gaps, and preserved {{!RFC8555}}, Section 7.3.5 account-key rollover behavior for pending orders and authorization transactions ({{account-key-rotation}}).
- Allowed a client to publish a record computed with a newly generated replacement key ahead of a planned `keyChange`, and described how a subscriber can avoid a validation gap on a CA that accepts no prior keys ({{validation-record-format}}, {{account-key-rotation}}).
- Removed the `persistExpired` error type introduced in -03, including its IANA registration. Completed DNS TXT validation failures, including an expired `persistUntil`, are now recommended to be reported using `incorrectResponse`, with `malformed` remaining an alternative for TXT syntax errors. The `unauthorized` error type remains for challenge responses declined by policy, and the `dns` error type applies to DNS query, timeout, and DNSSEC validation failures. A CA can include an optional human-readable `detail` message about expiration only when a record of the live requesting account fails solely because of expiration ({{error-handling}}).
- Allowed a CA to return either `malformed` or `incorrectResponse` for a record that uses a discontinued `<hash-alg>`, consistent with other TXT syntax errors ({{validation-record-format}}, {{error-handling}}).
- Specified that failed-validation rate limits address accounts with retained key rollover history ({{error-handling}}).
- Added an informative note on Multi-Perspective Issuance Corroboration when perspectives observe different qualifying records ({{multi-perspective-validation}}).
- Clarified multi-record validation failure handling ({{revocation-and-invalidation}}) and noted in Privacy Considerations that a separate raw-URL `accounturi` TXT record exposes the account URL in DNS ({{privacy-considerations}}).
- Updated the implementation status for Google Trust Services, Boulder, Pebble, DigiCert domain-control-validation, and Posh-ACME ({{implementation-status}}).

## Since draft-ietf-acme-dns-persist-02
{:unnumbered}

- Added the request-only `ancestorDomain` challenge-response field ({{subdomain-certificate-validation}}) to select a `policy=wildcard` validation record at a proper ancestor, with interaction rules for {{!RFC9444}}, public-suffix guidance (including nested public suffixes), DNS length checks on every `R` (including rejecting `{}` with `malformed` when `_validation-persist.<A>` exceeds 253 octets), and client discovery advice ({{client-implementation-guidelines}}).
- Added IP address validation ({{ip-address-validation}}) through `_ip-validation-persist.<R>` records in the reverse DNS namespace (`in-addr.arpa` and `ip6.arpa`), with per-address scope and pre-alias reverse-name digest inputs.
- Added the `persistExpired` error type ({{error-handling}}) for otherwise qualifying records of the live requesting account whose `persistUntil` has passed, with an `unauthorized` fallback and informative multi-record failure guidance.
- Added informative deployment guidance ({{certificate-key-attestation}}) on combining `dns-persist-01` with certificate-key attestation through CA order policy.
- Changed domain hash canonicalization ({{normalization-algorithm}}) from Unicode/IDNA processing to ASCII lowercasing and trailing-dot removal on validated A-label inputs, specified that CAs follow CNAME aliases at the Validation Domain Name while keeping `domain_name` bound to the pre-alias `R` (or `*`), and changed `issuer-domain-name` matching ({{validation-record-format}}) to exact Simple String Comparison (adding an `XN--FA-HIA.example.` test vector in {{hashed-uri-example}}).
- Changed recognized parameter-name matching (`accounturi`, `policy`, `persistUntil`) to ASCII case-insensitive comparison while rejecting duplicate occurrences of recognized parameter names, restricted `persistUntil` to unsigned ASCII digits not exceeding `2^63 - 1` (valid at or before that timestamp, expired after it), and specified that CAs evaluate each record individually without combining parameters across records ({{validation-record-format}}).
- Required clients and any delegated publishers to verify before constructing a hashed URI that `accountHashPrefix` is present in the directory and contains only {{!RFC8659}} `value` octets and `%` plus {{!RFC3986}} `reserved`/`unreserved` characters, with no fallback to another value ({{validation-record-format}}).
- Consolidated prior-key retention rules ({{verification-procedure}}, {{account-key-rotation}}): scoped the retention start point to when the CA began accepting key-bound `dns-persist-01` records, applied immediate override on any account status other than `valid`, required that CAs never reassign an account URL to a different account ({{pre-provisioning-records}}), noted `keyChange` / attempt rate limiting ({{error-handling}}), and removed the `-02` recommendation to restrict Just-in-Time validation to accounts with a prior `dns-persist-01` validation ({{just-in-time-validation}}).
- Extended {{pre-provisioning-records}} stability rules to names advertised in directory `issuerDomainNames` (requiring inclusion in issued challenges while advertised and recommending a migration period on removal), clarified that Just-in-Time validated authorizations include the `valid` `dns-persist-01` challenge object, and recommended reserving validation labels on shared parent domains ({{subdomain-validation-risks}}).
- Added Privacy Considerations ({{privacy-considerations}}) and Implementation Status ({{implementation-status}}, noting that earlier-draft deployments sharing the `dns-persist-01` label do not interoperate with `-03`), upgraded the DNSSEC reference to {{!RFC9364}}, added explanatory figures and summary tables, corrected the IANA directory metadata registry name, and edited the prose for clarity and consistent actor attribution.

## Since draft-ietf-acme-dns-persist-01
{:unnumbered}

- The `accounturi` is now a hashed URI that cryptographically binds the ACME account to the domain being validated. In -01 the `accounturi` was the ACME account URL, or another URI that uniquely and permanently identified a single account ({{!RFC8657}}, Section 5.4), with no cryptographic binding; that form is no longer accepted.
- Defined the hashed URI as `<accountHashPrefix><hash-alg>/<base64url hash value>`, advertised via the new `accountHashPrefix` directory metadata field and carrying an in-URI hash-algorithm identifier for algorithm agility (the registered `sha-256` Hash Name String is mandatory).
- Specified the digest as `H(length_of_domain || domain_name || key || account_URL)`, with a leading length octet delimiting the domain name.
- Added a mandatory domain-omitted opt-out (`domain_name` set to `*`) for correlation opt-out and cross-domain record reuse.
- Retired the temporal key rotation window mechanisms (keyRotationPeriod directory metadata and keyRolloverWindow); prior-key acceptance is governed by CA retention.
- Specified uniform witnessed-thumbprint retention as a MUST bounded only by account lifetime, with account deactivation immediately overriding acceptance and permitting pruning.
- Replaced the -01 reuse-unaffected text with a requirement that CAs clamp authorization `expires` to `persistUntil`.
- Upgraded `accountHashPrefix` and account-URL stability to a MUST with mandatory dual acceptance during migration periods.
- Added a pre-publication account-resource proof (authenticated POST-as-GET with empty payload `""` verifying `status=valid`) before delegating record publication.
- Mitigated recomputation denial-of-service by evaluating current keys first, evaluating historical keys in reverse chronological order, and rate-limiting failed validations.
- Renamed the challenge object's plural field from `issuer-domain-names` to `issuerDomainNames` to align with ACME's camelCase convention ({{!RFC8555}}); the singular DNS `issuer-domain-name` parameter and `persistUntil` are unchanged (#56).
- Clarified that `key` in the digest is the 43-octet unpadded base64url encoding of the SHA-256 JWK Thumbprint {{!RFC7638}}, not the 32 raw digest octets, matching the encoding already used in ACME key authorizations ({{!RFC8555}}, Section 8.1).
- Required `sha-256` support in both clients and CAs for interoperability, moved `<hash-alg>` to the Hash Name String registry defined by {{!RFC6920}}, excluded truncated digests shorter than 256 bits, and removed the document-local slash-to-hyphen substitution rule.
- Clarified the relationship between the CAA `accounturi` and the `dns-persist-01` `accounturi` in the Introduction and {{caa-interaction}}, citing {{!RFC8657}}, Section 3.1.
- Added a privacy caveat noting that a cleartext `http-01` key authorization exposes the same account-key thumbprint used in the hashed URI, leaving account-URL entropy as the remaining protection.
- Added client-side guidance ({{client-implementation-guidelines}}) to check `persistUntil` against local provisioning state before initiating an order (#38).
- Removed DNS TTL as a validation data reuse limit; reuse remains subject to `persistUntil` and the CA's Validation Data Reuse Period. Renamed {{validation-data-reuse}} accordingly and removed the related TTL-specific implementation guidance (#42).
- Corrected the stale Account Key Rotation text: the account URL is stable, but the hashed `accounturi` changes with the account key, and continued acceptance of a prior key is governed by {{verification-procedure}}.
- Added the required directory `issuerDomainNames` metadata field and the rule that D is a subset of C for the challenge object's `issuerDomainNames`; the rule that C is a subset of I against `caaIdentities` applies when the CA advertises `caaIdentities` (#60).
- Added a pre-provisioned validation example and clarified that computing and publishing a `_validation-persist` record requires no private-key operation and can be performed out of band by a party other than the ACME client, at any point after account creation.

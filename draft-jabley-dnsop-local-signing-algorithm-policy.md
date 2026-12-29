---
title: "Supporting Post-Quantum Algorithms in DNSSEC with Local Resolver Policy"
abbrev: "Post-Quantum Local Resolver Policy"
category: info

docname: draft-jabley-dnsop-local-signing-algorithm-policy-latest
submissiontype: IETF  # also: "independent", "editorial", "IAB", or "IRTF"
number:
date:
consensus: true
v: 3
area: "Operations and Management"
workgroup: "Domain Name System Operations"
keyword:
 - dnssec
 - local policy
 - algorithm
 - post-quantum
venue:
  group: "Domain Name System Operations"
  type: "Working Group"
  mail: "dnsop@ietf.org"
  arch: "https://mailarchive.ietf.org/arch/browse/dnsop/"
  github: "draft-jabley/draft-jabley-dnsop-local-signing-algorithm-policy"
  latest: "https://draft-jabley.github.io/draft-jabley-dnsop-local-signing-algorithm-policy/draft-jabley-dnsop-local-signing-algorithm-policy.html"

author:
 -
    fullname: "Joe Abley"
    organization: Cloudflare
    email: "jabley@cloudflare.com"

normative:

informative:
  SAC137:
    title: "Preparing DNSSEC for Post-Quantum Cryptography"
    author:
      org: ICANN Security and Stability Advisory Committee
    date: 2026-12-11
    refcontent: SSAC Report SAC137
    target: https://itp.cdn.icann.org/en/files/publications/sac-137-11-12-2026-en.pdf
  FIPS204:
    title: "Module-Lattice-Based Digital Signature Standard"
    author:
      org: National Institute of Standards and Technology
    date: 2024-08
    seriesinfo:
      FIPS: 204
      DOI: 10.6028/NIST.FIPS.204
  I-D.jabley-dnsop-pq-dnssec-transition:
    title: "A Transition Plan for Post-Quantum DNSSEC"
    author:
      fullname: Joe Abley
      organization: Cloudflare
    date: 2026
    seriesinfo:
      Internet-Draft: draft-jabley-dnsop-pq-dnssec-transition-02
    refcontent: Work in Progress
  I-D.jabley-dnsop-selective-rrsig:
    title: "Selective Inclusion of DNSSEC Signatures in Authoritative Responses"
    author:
      fullname: Joe Abley
      organization: Cloudflare
    date: 2026
    seriesinfo:
      Internet-Draft: draft-jabley-dnsop-selective-rrsig-01
    refcontent: Work in Progress

--- abstract

Security-aware resolvers validate signatures, where available, in
order to protect their clients from inauthentic data. DNSSEC treats
all algorithms as equal when it comes to validation, such that a
single valid signature is considered sufficient proof of authenticity,
and data are only to be judged to be inauthentic if all available
signatures are found to be invalid.

However, a resolver might have a different local policy, e.g. in its
handling of post-quantum signatures. This document discusses such
local policy and defines an Extended DNS Error that a resolver can use
to indicate to a client that a response failed validation because of
it.

--- middle

# Introduction {#intro}

DNS Security Extensions (DNSSEC) are specified in {{!RFC9364}}.

DNSSEC provides a mechanism to attach cryptographic signatures to
a subject RRSet.  Signatures are encoded in a DNS message alongside
the subject RRSet as one or more RRSIG RRs with the same owner name
and class, whose Type Covered field matches the type of the subject
RRSet ({{Section 3 of !RFC4034}}). Different RRSIG RRs covering the
same RRSet might correspond to different signing keys and different
signing algorithms.

In {{Section 5.3.3 of !RFC4035}} the process for determining the
authenticity of an RRSet with more than one associated signature (RRSIG)
is considered. The specification {{!RFC4035}} defers the matter of
whether every RRSIG needs to be checked individually to local policy:

>   If other RRSIG RRs also cover this RRset, the local resolver security
>   policy determines whether the resolver also has to test these RRSIG
>   RRs and how to resolve conflicts if these RRSIG RRs lead to differing
>   results.

This guidance is further clarified in {{Section 5.4 of !RFC6840}} as
follows:

<!-- The capitalised key words quoted from RFC 6840 in this section
     are spelled with a character reference (&#83;HOULD and so on) so
     that they are not tagged as BCP 14 key words. They are quotations,
     not requirements of this document. Please do not re-tag them. -->

>    This document specifies that a resolver &#83;HOULD accept any valid RRSIG
>    as sufficient, and only determine that an RRset is Bogus if all
>    RRSIGs fail validation.

The same section goes on to describe the costs of a more restrictive
policy, which are discussed in {{security}}.

{{Section 5.11 of !RFC6840}} makes a similar point about algorithms
signalled in a zone's DS RRSet:

>   Validators
>   &#83;HOULD accept any single valid path.  They &#83;HOULD NOT insist that all
>   algorithms signaled in the DS RRset work, and they &#77;UST NOT insist
>   that all algorithms signaled in the DNSKEY RRset work.

This document describes one such "more restrictive policy" relating
to the introduction of post-quantum algorithms in DNSSEC, and
defines a signal that can be used to inform a relying party that
validation failed because of such a policy.

Zones that adopt post-quantum algorithms will be signed with both
post-quantum and traditional algorithms for an extended period,
since few validators support the former and a validator that
supports none of the algorithms in a zone's DS RRSet treats the zone
as unsigned ({{Section 5.2 of !RFC4035}}). While a zone is signed
with both, a validator following {{Section 5.11 of RFC6840}} gains
no protection from the post-quantum signatures, since a valid
traditional signature is sufficient. The policy described here
is what lets such a validator benefit from them. The overall
transition, and the place of this policy within it, are described
in {{I-D.jabley-dnsop-pq-dnssec-transition}}.

{{SAC137}} (Action 2) asks the IETF to specify how validators'
algorithm preferences should interact with the incremental deployment
of post-quantum algorithms, so that a validator with a post-quantum
chain of trust need not accept a traditional algorithm. This document
describes such a policy as local policy rather than as a change to
{{RFC6840}}. It is too early to know which post-quantum algorithms
will succeed, or whether zones will eventually be signed with one
algorithm or several, and so too early for a general rule about
algorithm downgrade. The policy is an interim measure, intended to
provide the operational experience on which such a rule could later
be based.


# Conventions and Definitions

This document uses DNS terminology as described in {{!RFC9499}}.

This document specifies no requirements of its own. Capitalised key
words that appear in text quoted from other documents have the
meanings given to them in those documents.

This document uses the terms "post-quantum algorithm" and
"traditional algorithm" as defined in {{Section 2 of ?RFC9794}}.
Examples of post-quantum algorithms in DNSSEC are ML-DSA-44,
algorithm 18 {{?I-D.westerbaan-dnssec-mldsa}}, based on {{FIPS204}},
and MTL-ML-DSA-44, algorithm 19
{{?I-D.kaizer-dnsop-ml-dsa-mtl-dnssec}}. Examples of traditional
algorithms are ECDSA Curve P-384 with SHA-384 {{?RFC6605}} and
RSA/SHA-256 {{?RFC5702}}. A post-quantum or traditional signature is
one made with an algorithm of that kind.

An algorithm that combines a post-quantum component with a traditional
one, so that a signature is valid only if both components are, is a
post-quantum algorithm for the purposes of this document. {{RFC9794}}
calls this a "PQ/T hybrid composite"; examples are proposed in
{{?I-D.huque-dnsop-composite-mldsa}}.

Reference Algorithm Set:
: For a validator, the set of algorithms that it relies on to
  authenticate a zone's apex DNSKEY RRSet. Where the validator relies
  on locally configured trust anchors for the zone, as it does for the
  root zone, these are the algorithms of those trust anchors.
  Otherwise, they are the algorithms that appear in the authenticated
  DS RRSet in the zone's parent. Where both are available, which of
  them a validator uses is its own choice ({{Section 5.10 of RFC6840}}).

: The same definition is used for validators in
  {{I-D.jabley-dnsop-selective-rrsig}}.

Stream transport:
: DNS over TCP {{?RFC7766}}, DNS over TLS {{?RFC7858}}, DNS over HTTPS
  {{?RFC8484}} or DNS over QUIC {{?RFC9250}}: at the time of writing,
  every standardised transport for DNS messages other than UDP.


# A Local Policy for Post-Quantum Validation {#local_policy}

A validator that supports one or more post-quantum algorithms might
implement the following local policy.

For a zone whose Reference Algorithm Set includes a post-quantum
algorithm that the validator supports, a signature made using a
traditional algorithm is not considered sufficient to authenticate
any RRSet in that zone. Such an RRSet is authenticated only by a
valid signature made using a supported post-quantum algorithm in the
Reference Algorithm Set; if no such signature validates, the RRSet is
treated as Bogus, regardless of the validity of any signature made
using a traditional algorithm.

For a zone whose Reference Algorithm Set includes no supported
post-quantum algorithm, validation proceeds as specified in
{{!RFC4035}} and {{!RFC6840}}.

This policy departs from the guidance in {{Sections 5.4 and 5.11 of
RFC6840}} quoted in {{intro}}.

## Why the Policy is Keyed on the DS RRSet {#downgrade}

A simpler policy might ignore signatures made using traditional
algorithms whenever signatures made using post-quantum algorithms
are present in a response. Such a policy provides no protection
against the attack it is intended to address: an attacker able to
forge traditional signatures could simply remove the post-quantum
signatures from the response, leaving a forged traditional signature
that the validator would accept.

Keying the policy on the Reference Algorithm Set, which for most
zones is the set of algorithms in the authenticated DS RRSet, means
that the absence of a post-quantum signature is detected, rather
than silently tolerated.

## Dependency on the Chain of Trust {#chain}

The DS RRSet that signals the use of a post-quantum algorithm in a
zone is itself signed by the parent zone. If the parent zone is
signed only with traditional algorithms, an attacker able to forge
those signatures can also forge a DS RRSet for the child zone that
omits the post-quantum algorithm, and the downgrade attack described
in {{downgrade}} becomes possible again one level up.

The policy described in {{local_policy}} therefore provides protection
against a quantum-capable attacker only for zones where every DS
RRSet in the chain of trust, from the trust anchor down, is itself
protected by a post-quantum signature that the policy requires. For
other zones it adds the costs described in {{security}} without a
corresponding gain in security. The consequences for the order in
which zones adopt post-quantum algorithms are discussed in
{{I-D.jabley-dnsop-pq-dnssec-transition}}.

## Responses Without Post-Quantum Signatures {#omitted}

Signatures made using post-quantum algorithms can be large, and an
authoritative server might omit them from responses sent over UDP
{{I-D.jabley-dnsop-selective-rrsig}}. A validator implementing the
policy described in {{local_policy}} obtains them over a stream
transport, encrypted where available {{?RFC9539}}, as described in
that document, before concluding that an RRSet is Bogus. Protection
against downgrade is for validators that choose it, and those
validators use stream transports; UDP is best-effort support for
validators that do not.

A validator that sends its queries through another resolver cannot
choose the transport used to query authoritative servers, and might
have no way to obtain a signature that was omitted. The policy is not
suitable for such a validator unless the resolvers it depends on are
known to obtain every signature, or it can query authoritative servers
itself. This is discussed further in
{{Section 4.4 of I-D.jabley-dnsop-selective-rrsig}}.

# Signals to Clients of Resolvers {#signal}

The local policy described in {{local_policy}} would have the effect
of turning some DNS responses that might otherwise have been returned
to a client into SERVFAIL responses: in particular, when validation of
a traditional signature over some RRSet succeeded while validation
of a post-quantum signature over the same RRSet did not. This applies
to negative responses {{?RFC2308}} whose NSEC or NSEC3 RRSets fail
validation under the policy, as well as to positive responses.

A resolver that returns a SERVFAIL response for this reason can
include the Extended DNS Error (EDE) {{!RFC8914}} "DNSSEC Bogus
(Local Policy)", defined in {{ede}}, to distinguish the failure from
one that would have occurred without the policy.

## Extended DNS Error: DNSSEC Bogus (Local Policy) {#ede}

A resolver can return this Extended DNS Error when a response fails
validation under a local policy that is more restrictive than the
guidance in {{Sections 5.4 and 5.11 of RFC6840}}, and would not have
failed validation without that policy. The policy described in
{{local_policy}} is one example of such a policy; this Extended DNS
Error is not specific to it.

This Extended DNS Error differs from "DNSSEC Bogus" (6), which
reports a validation failure under the usual rules and gives the
client no reason to expect a different result from another resolver,
and from "Unable to conform to policy" (28), which a DNS client proxy
returns when it cannot meet transport requirements requested by its
client {{?I-D.homburg-dnsop-codcp}}. A resolver uses this code only
when a validation failure is caused by its own local policy.

A human-readable explanation of the specific policy in force can be
included in the EXTRA-TEXT field, as described in
{{Section 2 of RFC8914}}.


# Security Considerations {#security}

The protection the policy offers depends on how it is keyed and on
the chain of trust above the zone concerned, as described in
{{downgrade}} and {{chain}}. A policy that is triggered only by the
presence of post-quantum signatures in a response offers no protection
against a quantum-capable attacker.

The policy protects against weaknesses in traditional algorithms, not
in post-quantum ones. An attacker able to forge signatures made with a
supported post-quantum algorithm in a zone's Reference Algorithm Set
can produce data that the policy accepts, and a valid traditional
signature is not required as a second check. A composite algorithm,
such as those in {{I-D.huque-dnsop-composite-mldsa}}, is intended to
remain secure if either of its components does. That benefit is lost,
however, if the Reference Algorithm Set also includes a supported
post-quantum algorithm without a traditional component, such as
ML-DSA-44, since the policy accepts a valid signature made with either.
It is also lost if any zone higher in the chain of trust can be
validated using such an algorithm. A validator could adopt a stricter
policy that requires the composite signature where both are available;
that policy is not described here.

{{Section 5.4 of RFC6840}} lists the costs of a validation policy
that is more restrictive than accepting any valid signature. They
apply here:

* A validator applying this policy is vulnerable to the insertion of
  invalid post-quantum signatures by an attacker able to modify
  responses, which can cause authentic data to be treated as Bogus.
  An attacker in that position can generally deny service in other
  ways, but the policy adds one more.

* Cache timing issues can cause properly signed data to fail
  validation, for example when a post-quantum algorithm is added to
  or removed from a zone and cached DS, DNSKEY and RRSIG RRSets of
  different ages are combined during validation. Zone operators
  introducing post-quantum algorithms need to follow the timing
  considerations for algorithm rollovers in {{?RFC6781}} and
  {{?RFC7583}}.

Local policy is often no friend of interoperability. In this case
the parties affected by local policy decisions might well have made
an informed decision to use a resolver with a particular, desirable
local policy, in which case resulting differences in validation
behaviour will presumably be well-aligned with the relying parties. However,
particular resolvers are also commonly assigned to devices without
an informed decision-making process with an end user, in which case
differences in behaviour might be surprising.

The Extended DNS Error described in {{signal}} provides a
mechanism for a resolver operator to communicate the existence of
local policy to a client such that the reason for the different
behaviour can be better understood. Like other Extended DNS Errors,
it is not authenticated and can be forged by an attacker able to
modify responses ({{Section 6 of RFC8914}}).

# IANA Considerations {#iana}

IANA is requested to register the following entry in the "Extended
DNS Error Codes" registry {{!RFC8914}}, in the First Come First
Served range:

INFO-CODE:
: TBD1

Purpose:
: DNSSEC Bogus (Local Policy)

Reference:
: {{ede}} of this document

--- back

# Change History

This section is intended to be removed before publication.

## draft-jabley-dnsop-local-signing-algorithm-policy-01

Changed the title, and adopted the terms "post-quantum" and
"traditional" from RFC 9794.

Keyed the policy on the algorithms in the authenticated DS RRSet or
trust anchors, instead of on the signatures present in a response,
which an attacker could remove. Described the dependency on the chain
of trust, and the use of stream transports to obtain signatures
omitted from responses sent over UDP. Expanded the security
considerations.

Requested a new Extended DNS Error, "DNSSEC Bogus (Local Policy)",
instead of using the existing "DNSSEC Bogus" code.

Referred to draft-jabley-dnsop-pq-dnssec-transition for the overall
transition. Cited SSAC report SAC137, and explained why this is
described as an interim local policy.

Added a note on the use of AI tools in preparing the document.

## draft-jabley-dnsop-local-signing-algorithm-policy-02

Redefined the Reference Algorithm Set according to what a validator
relies on, so that locally configured trust anchors are considered
where a validator uses them, to match
draft-jabley-dnsop-selective-rrsig.

Spelled RRSet consistently, named the models used in the note on the
use of AI tools, and added this change history.

Explained when the policy is not suitable for validators that send
their queries through other resolvers. Acknowledged Philip Homburg,
who raised the problem.

Split the abstract into paragraphs. Updated the references to
companion drafts.

## draft-jabley-dnsop-local-signing-algorithm-policy-03

Said that an algorithm combining post-quantum and traditional
components counts as a post-quantum algorithm. Explained that the
policy does not protect against weaknesses in post-quantum algorithms,
and when a composite algorithm does.


# Acknowledgments
{:numbered="false"}

Philip Homburg described the difficulties that arise for validators
that send their queries through other resolvers.

This document was prepared with the help of two AI tools. Claude Code
(Claude Opus 5.5 and 5.6, Anthropic) was used to explore ideas, to research prior work, to
check statements about other documents and IANA registries, and to
check the document for internal consistency. Lumo (Lumo Max 2.0, Proton) was
used for an independent review of the document before submission. The
text was written and edited by the author and by both tools, and it is
difficult to assess precisely how much each contributed. The author
reviewed the final text and is responsible for its content.

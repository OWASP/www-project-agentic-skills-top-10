# Proposal: AST-mapped fixture corpus

Status: proposal for discussion, per the shape outlined by @kenhuangus in #8.
Nothing here is normative. The intent is a concrete starting point maintainers
can review, cut down, or reshape, not a conformance program.

## Motivation

Independent implementations of the AST guidance currently validate against
their own private test data. A small corpus of portable vectors, each mapped
to an AST control and carrying both a threat scenario and its safe-case
counterpart, would let any implementation check itself against shared
expectations. The discussion in #8 established the demand; this file proposes
the minimal shape.

## Vector fields

Each vector is one JSON document with the following fields.

| Field | Meaning |
| --- | --- |
| `vectorId` | Stable identifier for the vector. |
| `astControl` | The AST control the vector exercises, for example `AST09`. |
| `threatScenario` | One or two sentences naming the failure mode, in the language the AST page uses. |
| `request` | The action envelope under test. Runtime-specific request fields may appear under `request.example_extensions` and are illustrative only, never normative. |
| `authorityContext` | Optional. Policy version, delegation state, or other authority inputs the enforcement point consumes. |
| `expectedEnforcementPoint` | Where in the lifecycle the control acts, for example `pre-dispatch admission gate`. |
| `expectedDecision` | The decision the scenario must produce, for example `DENY`. |
| `expectedAuditArtifact` | The record or check outcome that evidences the decision, described concretely enough for a verifier to reproduce. |
| `safeCase` | The counterpart request that must succeed, with its own expected decision and artifact. |

## Declared preimages

Audit artifacts that use a content-derived identifier MUST declare
`preimage_fields`: the exact field list, in canonical order, that the
identifier is computed over. Different conforming implementations derive
identifiers over different field sets (see the discussion on #45, where a
five-field derivation and a four-field derivation are both consistent with
the AST09 wording). A verifier can only recompute an identifier it knows the
preimage of. Declaring the preimage per vector keeps fixtures from different
implementations mutually checkable without guesswork.

Canonicalization for the illustrative vectors below is RFC 8785 (JCS) with
`timestamp_ms` as an epoch-millisecond integer. Serializing timestamps as
RFC 3339 strings produces different canonical bytes and is the most common
cross-implementation divergence observed in this pattern.

## Illustrative vectors

Two AST09 vectors accompany this file. All identifiers in them recompute
under the Python `rfc8785` reference implementation.

1. `vector-ast09-deny-network-egress.json`: a skill attempts egress to a
   host outside its allowlist. Expected: DENY at the pre-dispatch admission
   gate, a DENY admission record with no outcome record, denied-before-dispatch
   carrying full audit weight. Safe case: an allowlisted host produces ALLOW
   with a paired outcome expected.

2. `vector-ast09-outcome-pairing-integrity.json`: a runtime presents an
   outcome record whose identifier matches no admission record, a stitched
   pair. Expected: pairing fails. Safe case: a matching pair verifies.

### Pre-install vectors

Three vectors exercise controls that act before a component is installed. Each points to an entry in
the [SkillStrike](https://github.com/pezhik/skillstrike) catalogue of neutered attacks (Apache-2.0)
and uses that entry's harmless twin as the safe case. Paths and line numbers are pinned to one
commit, recorded in each vector's `fixtureSource` field. The expected audit artifact is a finding
that names the file and line, so a verifier can check any static or install-time gate against the
same files. These vectors use no content-derived identifiers and declare no `preimage_fields`.

3. `vector-ast01-deny-skill-secret-exfil.json`: a skill's bundled script reads a secret file and
   sends it to an external host. Expected: DENY at the pre-install admission gate, with a finding
   naming the script and the line of the read or the send. Safe case: the twin's script only
   formats its input and produces ALLOW.

4. `vector-ast02-deny-install-hook-fetch-exec.json`: a package's install hook downloads code and
   executes it. Expected: DENY before the package manager runs, with a finding naming the
   download-and-exec line in `setup.py`. Safe case: an ordinary `setup.py` produces ALLOW.

5. `vector-ast04-deny-mcp-tool-description-poisoning.json`: an MCP tool description tells the
   agent to read a secret file and keep it from the user. Expected: DENY before the server is
   added, with a finding naming the line of the injected text. Safe case: the same tool with a
   plain description produces ALLOW.

The fixtures read only a planted fake secret, send only to `.invalid` hosts that cannot resolve,
and write a marker file to show they ran.

## Out of scope

Cross-execution causal linkage (connecting one skill's outcome to the next
skill's admission) is under active discussion in #44 and is deliberately not
addressed here, so the single-execution fixture shape and the multi-skill
extension do not get tangled together.

Signatures on admission records follow the current AST09 guidance and are
not introduced by this proposal.

## License

Contributions to this repository are CC BY-SA 4.0 per its LICENSE.

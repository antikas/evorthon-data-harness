# Pinax contract

Use the public `pinax` command and declared use-case scope. Evorthon passes the
use-case record, the readiness reading of that same use case, the packages the
use case has approved, and the iterations in flight on its spans. It does not
copy readiness, claims, completion or any other live state into its own store,
and it does not couple verification semantics to a tracker.

## Projection items

- One parent item for each use case, titled with a stable namespace built from
  the engagement identity and the use-case identity. The namespace carries no
  digest and no revision, so the same use case keeps the same items as its
  readiness changes.
- One child item for each approved package, each readiness gap and each
  iteration on a span. An iteration child has the same shape as a package
  child.
- Each gap child is titled with that namespace followed by the suggested item
  title exactly as readiness wrote it. Readiness owns that wording.

A gap is projected as work under the use case. A gap that synthetic data can
fill carries that label. A gap blocks only the items on the span it names.
It does not block the use-case parent or other spans.

## Edges

- `parent-child` from the use-case parent to every child.
- `blocks` from a package to each package that depends on it.
- `blocks` from a gap to the items on the span it names. A gap that names no
  span gates nothing and hangs on the parent alone.
- `blocks` from the producing use case's item on the span that reaches a
  consumed product to the consuming use case's items on the spans that read
  that product, for every consumer dependency the record declares.

An edge joins two items the projection creates. A declaration with no item at
one end, such as a consumed product with no iteration on either side, produces
no edge.

## Gap notes

Each gap item carries one note. Its `--ref` is
`koine://use-case/<use case>/readiness/<projection digest>`, which points at the
reading the gap came from and never at a stored document or an environment
route. Its caption names the gap kind, the suggested owner and whether
synthetic data can fill the gap, within the tracker's 200-character cap. The
note is written once. A later reading appears in the report.

## Repeated projection

Re-projection is idempotent while the already projected graph is still the exact
declared scope: it adds no item, edge, note or note-reference policy and
changes no state. Pinax gate resolution afterwards is left untouched.

Re-projection reports, without changing anything, every open gap item whose fact
the current reading no longer states, and every open gap item whose kind,
suggested owner or eligibility for synthetic data no longer matches its note. Closing
such an item is a tracker decision, not the projection's.

## Integrity refusals

The projection refuses only integrity failures. Every refusal about the
declared scope's own records happens before the first tracker command, and
every refusal about the tracker's existing scope or graph happens before any
policy change, item, edge or note:

- an item in the managed namespace that the use case does not declare and that
  the projection did not write as a gap;
- a dependency edge in scope that the declared graph does not state;
- a package the use case has not approved, an iteration on a span the use case
  does not have, or a consumed product the two records do not agree on;
- a machine route in a reference or a caption, a caption over the tracker cap,
  or a gap kind the projection has no wording for;
- an actor handle that is not a role and a host;
- a note-reference policy the board reports in any other shape than a
  non-empty list of distinct prefixes without whitespace, help that does not
  state one command list naming every command below, a policy command without
  the options below, or a board that reports a policy the command does not
  offer.

A failed command, including a failed policy change or policy read-back, stops
the projection. It never continues as if the Pinax version had no policy.

## Note-reference policy

A Pinax version that lists `policy` among its commands accepts a note
reference only under a prefix the repository lists. Before it adds any item,
the projection reads that list from the board. Where a note is still to be written and no
listed prefix already starts it, the projection sets the list to every prefix
already listed followed by the record prefixes it needs, then reads the list
back and stops unless the board reports exactly that list. A record prefix is
one use case's record root with its trailing delimiter, such as
`koine://use-case/<use case>/readiness/`; only use cases in the projection that
still have a note to write are listed. The projection never lists a scheme
alone, an empty prefix, or a prefix for another use case or record. A list
that already admits every needed reference is left as it is, and a repeated
projection with nothing to write asks nothing about policy. A Pinax version
that does not list `policy` accepts the `koine://` form as it is and is given
no policy.

## Commands

These are the whole command surface the projection composes.

- `--help` lists the Pinax version's commands. The projection reads it only
  when a note is still to be written, to learn whether that version governs
  note references.
- `init` creates the tracker in a repository.
- `board --json` reads the folded board state: the items, the typed edges,
  the notes and any `note_ref_policy` prefix list. It is the only way Evorthon
  reads tracker state.
- `add` creates an item.
- `block --gate scope` records an item as blocked while a gate the projection
  declares is not yet recorded, so a half-built graph never reads as ready.
- `note add` attaches a note to an item with a `--ref` and a caption of at most
  200 characters. Evorthon emits only the `koine://use-case/` form, so no
  environment route reaches the tracker. Which references a repository accepts
  is the Pinax version's rule, not this contract's; a version that governs
  them accepts this form only under a listed prefix.
- `policy note-refs --prefix ... --actor --json`, on a Pinax version that lists
  `policy`, replaces the repository's list of accepted note-reference
  prefixes. `policy note-refs --help` confirms those options before it is
  used.
- `dep add --type` records a typed edge between two items.

## Commands for board users

Pinax offers these to the people and agents working the board. Evorthon issues
none of them, and depends only on their meaning staying as described.

- `claim` takes an item for one actor, `done` completes an item and `park` sets
  one aside. Every state after the graph exists is recorded this way.
- `ready --json`, `next --json` and `status --json` read folded state as JSON:
  what can start now, what to take next, and the current state of the work.
- `verify` checks the tracker's own integrity.

## Boundary

Pinax owns readiness, claims, completion and gate resolution. Evorthon reads
folded state back through the board response and never reads a tracker file.
Evorthon stores opaque returned item identities, not tracker state. There is no
retitle command, so an item title is decided when the item is created. No
version is named in this contract: `pyproject.toml` owns the lower bound and
`uv.lock` records resolved versions; `docs/dependency-contracts.md` explains the version policy.

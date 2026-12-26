# SplitShapeReceipt

[配布ZIPをダウンロード](./SplitShapeReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**A local split-migration receipt for plain-delimited records moving between Perl, Python and JavaScript.**

A legacy inventory importer uses Perl's split with limit zero. The record A,1,, yields two fields. A new Python literal split may emit four fields; a JavaScript split with a positive limit can truncate the rest of a record instead of retaining it in the final field. A delimiter captured by a regular expression can produce a null/undef slot, which is different from an empty string or a missing position.

SplitShapeReceipt compares the field vectors of specified baseline and candidate parsers, checks the observations that actually matter to downstream readers, and finds the minimum allowed shared pre/post-adapter and group-specific separator/limit changes. The target runtime stays fixed. The model is intentionally restricted to plain delimited ASCII test records and fixed safe separator patterns. It does not implement CSV quoting, general regular expressions, or automatic source-code rewriting.

日本語: README.ja.md. MIT. Python 3.10+ standard library only for portable planning; optional native replay requires already installed runtimes for the selected profiles (Perl 5.40.1 with core JSON::PP, CPython 3.12.16/3.13.5, Node 24.24.0 tested). No network, package install, secret or real customer data.

## Start

    python split_shape.py examples/01-trailing-empty/contract.json --out my-review
    python split_shape.py examples/01-trailing-empty/contract.json --native-check --out native-review
    python split_shape.py native-review/repaired-contract.json --native-check

The first example compares Perl comma split limit 0 to Python literal comma split maxsplit -1. A shared tail adapter drops trailing empty strings but keeps internal empties. One setting change restores every pinned observation over these three synthetic records. The updated contract audits as already_matches. It is a proposed parser profile, not a change to any importer source.

The shared-adapter conflict (19) is also important: group A's old Perl parser drops the final empty field, but group B's old parser preserves it. Both could be repaired separately, yet a single shared tail setting in the allowed target profile cannot serve both. The receipt shows the failing group for each tried adapter triple.

Exit codes: 0 = already_matches or repairable; 2 = blocked (no solution in the specified finite profiles); 1 = malformed input, native disagreement or operational error. A new output folder is required. Standard output is the JSON receipt; input is unchanged.

## Input contract (schema 1)

Use examples/01-trailing-empty/contract.json as a template. All listed fields are required; unknown/duplicate JSON fields are rejected.

- schema: integer 1
- baseline/candidate: each specifies runtime (perl/python/node), pre, tail, empty and groups. groups maps one group name to {pattern, limit}. A group parser applies to every record with that group; the three adapter settings apply across all groups in that profile.
- allowed: pre, tail, empty as nonempty distinct choice lists; groups maps each group to {patterns, limits} lists. Values must include the corresponding candidate settings. Singleton choices lock the decision. The baseline need not be selectable. Candidate runtime is **fixed**, not optimized.
- records: objects with id, group, text, keep. IDs/group names are ASCII letters/digits/underscore/hyphen 1..24 chars, unique record IDs. All groups must be represented. text is limited to 256 characters selected from ASCII letters/digits, underscore, hyphen, comma, semicolon, colon, pipe and the six ASCII whitespace characters (space, tab, CR, LF, form feed, vertical tab). Embedded whitespace is part of the record, not a record reader.
- keep: {fields: boolean, count: boolean, indices: [0-based indexes]}. fields pins the complete vector; count pins field count; indices pins field presence and value at each selected index (0..511, <=32 distinct). These can be combined. Empty observations are allowed. A captured null slot is present with JSON null; an empty string is present with ""; an index beyond the vector is absent. Unselected fields/counts may differ.

Limits: 20 groups, 240 records, 512 KiB contract, limit integer -1..8, the fixed patterns below. This is a finite migration check, not arbitrary scripts, regex evaluation, CSV parser, quoting/escaping, Unicode whitespace, zero-width separators, lookarounds, backreferences, line streaming, locale, numeric coercion, subprocess interpolation, protocol/credential parsing, real records or general program equivalence.

### Fixed separator routes

| Pattern | Meaning |
|---|---|
| comma, colon, pipe, space, tab, double_colon | one literal delimiter (comma, colon, pipe, single space, tab, double colon); Perl uses a quoted fixed regex matching the literal, Python str.split, Node String.split(string) |
| regex_comma | fixed noncapturing comma regex |
| ws_run | one or more ASCII whitespace characters |
| capture_comma | capture the comma separator itself |
| capture_alt | two alternative groups, (comma) or (semicolon); unmatched group emits null/undef |
| capture_ws | capture the whole ASCII whitespace run |
| either | comma or semicolon without captures |
| words | Perl's special split(" ") or Python str.split(None); unavailable for Node |

Important limit differences (explicit bounded values only):

| Engine/path | -1 | 0 | positive n |
|---|---|---|---|
| Perl list-context split | unlimited, preserves trailing empty fields | unlimited then removes trailing empty/undefined fields in tested build | split at most n−1 separators, final remainder kept; captures don't count against n |
| Python literal/words | unlimited | zero splits (words still handles leading whitespace) | at most n separator splits, remainder kept |
| Python regex | no splits in tested versions | unlimited | at most n separator splits; captures appended |
| Node String/RegExp split | effectively unlimited (unsigned conversion) | empty array | at most n output elements including captures; excess is discarded |

Perl empty input produces zero fields; Python literal/regex and Node positive/unlimited produce one empty field. Python words discards leading whitespace and normally trailing whitespace, but when its maxsplit is exhausted an untouched remainder may retain trailing whitespace. Perl special words discards leading whitespace before ordinary limit processing, so negative limit may keep a trailing empty field. Literal single space is a different pattern. The supported separators are positive-width only; this model does not generalize these behaviors to arbitrary regexes.

Shared adapters execute in this order:
1. pre = raw or lstrip_ascii (remove only leading characters from the six ASCII whitespace types).
2. empty = native or zero (zero makes empty preprocessed input return zero fields, before splitting).
3. fixed runtime separator and limit.
4. tail = keep, drop_empty (remove only trailing ""), or drop_empty_or_null (remove trailing "" and null). Internal empty/null fields are not removed; tail removal never shifts an earlier interior position.

The wrapper proposals are independent design choices, not native methods with those names. Deploying them could intentionally change records outside the test set.

## Search and evidence

Execute baseline and candidate for each record. Compare selected observations and list the exact changed field/count/index values (presence included). Full vectors are always reported for review.

For each permitted triple of shared adapters (at most 12), choose the best permitted pattern and limit for each group independently, requiring that **all** records in that group meet their observations. If any group has no feasible pair for the triple, discard the triple and record the group failures. Since groups do not share their pattern/limit decisions once adapters are fixed, local minimization composes into a global exact minimum:
1. number of changed settings from the candidate (three shared adapter choices count once each; each group's pattern and limit count once each);
2. deterministic lexicographic tuple of (pre, tail, empty, then pattern and limit per sorted group name).

No runtime switching, performance or code-row objective is claimed. If the candidate already meets selected observations, it is the zero-change optimum. The result is exact for the finite supplied controls. The search does not enumerate the full cross-product of groups; a 20-group/240-record example has roughly 4.6×10^42 full-profile combinations but the exact factorized answer is one shared tail change. A small bounded cache holds the result of model split evaluation on repeated text/profile combinations. A blocked result means no profile in the allowed space preserves every chosen observation, not that a different parser or larger program could never work.

## Outputs and actual consumer

- export/receipt.json: full vectors, selected observation differences with presence, shared adapter/group decisions, objective and search counters/failure groups.
- export/differences.tsv: each selected broken observation in tab-separated record/group/field and JSON values (read it as TSV with standard quoting, not raw tab splitting of quoted columns).
- export/repaired-contract.json: candidate profile changed to the selected one, only for feasible result.
- export/replay.jsonl: fixed native split requests for baseline, candidate and selected repair (if any); replay-index.json maps result line to profile/record/group, expected.jsonl is the full expected result per line.

The actual native replay can be run on the exported bytes:

    python native_replay.py < native-review/replay.jsonl > actual.jsonl

With --native-check, the tool runs the shipped fixed native Perl list-context split, Python str.split/re.split and/or Node String/RegExp split in independent subprocesses, using the corresponding actual language APIs and simple explicit adapters. It requires complete vector equality with the model for all replayed profiles, not merely the selected observation subset. This verifies the model on those profiles, not unobserved candidate vs baseline equality. The native replay scripts are for the generated trusted request schema; they are not general-purpose command or regex runners. They do not evaluate supplied code or access network. The actual result JSON arrays normalize native missing capture (undef/None/undefined) to JSON null; the distinction from field absence is retained by vector length and index presence.

## Included examples

- 01 trailing-empty, 02 locked-tail, 03 empty-input.
- 04 node-truncation (positive limit loses unsplit remainder), 05 limit-offset, 06 regex-negative-limit.
- 07 capture-null-tail and 12 count-index-null (captured delimiter/null vs empty).
- 08 words-trailing and 09 space-vs-words.
- 10 capture-limit and 11 unobserved-suffix.
- 13 missing-vs-null, 14 double-colon, 15 tab-tail, 16 captured-whitespace.
- 17 Python zero-to-Perl, 18 Node zero limit.
- 19 shared-adapter-conflict, 20 two-groups.
- 36 large-factorized (20 groups/240 records, exact one shared change).

## Primary sources and portfolio distinction

- Perl split: https://perldoc.perl.org/5.40.1/functions/split (list context, special space, limit and captures).
- CPython string methods: https://docs.python.org/3.12/library/stdtypes.html#str.split
- CPython regex split: https://docs.python.org/3.12/library/re.html#re.split
- ECMAScript String.prototype.split and RegExp.prototype[Symbol.split]: https://tc39.es/ecma262/2026/multipage/text-processing.html

These standard runtimes parse a single input using a selected native route. This tool adds explicit selected downstream observations, cross-group shared-adapter compatibility, exact minimum permitted changes and replayable multi-runtime comparison evidence. The existing Masanori-Spec/quote-berth concerns actual PyArrow CSV string/null import and lexical field rewriting, CommaBalance concerns ambiguous numeric separators, and SplitProbe concerns sampler-zone test selection. Those inspected workflows differ from plain delimiter split semantics and shared parser migration. No market-wide or patent novelty claim.

## Reproduce

    python -B tests/oracle.py --pure
    python -B tests/oracle.py
    python -B tests/guards.py

In a fresh separate extraction move the included examples folder aside, then:

    python -B tests/fixtures.py

The full oracle and fixture tests require the installed native runtimes. See verification/*.json and VERIFICATION.md. The pure model and input validation need no native Perl/Node. Other versions, Unicode/quoting behavior, real application integration, source edits, production performance, OS-specific behavior, actual business data and demand are unverified. Use only non-sensitive synthetic record text; replay artifacts contain the sample record strings.

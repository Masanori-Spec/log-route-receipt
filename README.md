# LogRouteReceipt

[配布ZIPをダウンロード](./LogRouteReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**Review Python logging changes that duplicate, lose or reroute diagnostics.**

A child logger and its ancestor can reference the same handler object.
A message from the child can then reach that handler twice, in a predictable
order. Raising the ancestor's logger level or adding a filter to that logger
does not block already-admitted child messages during propagation. Another
surprise: the default lastResort handler is used if no handlers were reached,
not simply when no handlers emitted a record. A reached handler that rejects
the level or record name can suppress lastResort even though there is no output.

LogRouteReceipt compares two finite declarative logging policies against
explicit synthetic event IDs, logger names and levels. It restores the old
origin gate and ordered handler emission sequence for selected events, keeps
the candidate gate and emission sequence for all other events, and searches
only authorized propagation/attachment switches. It minimizes changed
switches, emits a byte-reversible candidate policy and a safe stdout-only
demonstration dictConfig, or holds if no allowed solution exists.

Offline, standard-library Python, MIT. The planner neither applies logging
configuration nor reads machine logs or sends records to actual destinations.

## Existing behavior and practical difference

Primary documentation:

- [Python 3.12 logging](https://docs.python.org/3.12/library/logging.html):
  Logger.propagate, getEffectiveLevel, isEnabledFor, Handler levels,
  Filter name-prefix behavior and lastResort.
- [Python 3.13 logging](https://docs.python.org/3.13/library/logging.html)
  and [logging HOWTO](https://docs.python.org/3.13/howto/logging.html).
- [Python 3.12 logging.config](https://docs.python.org/3.12/library/logging.config.html)
  for the dictConfig object graph.
- CPython [3.12.16 logging source](https://github.com/python/cpython/blob/v3.12.16/Lib/logging/__init__.py)
  and [3.13.5 logging source](https://github.com/python/cpython/blob/v3.13.5/Lib/logging/__init__.py):
  Logger.callHandlers, getEffectiveLevel, isEnabledFor, handle, Filter.filter.

Python logging already performs this routing. Its native runtime is used as an
independent oracle here. Native dictConfig applies an object graph, but does
not accept two declarative graphs plus a mixed finite old/candidate event
preservation contract, enumerate allowed switch changes, or produce a
minimal byte-reversible policy receipt. This is a review workflow around
existing behavior, not a new logging framework. No source from CPython is
bundled.

## Run

Python 3.10+ intended; Linux/Python 3.12.16 and 3.13.5 verified.
No pip install, network or other software needed.

    python log_route_receipt.py inspect examples/01-same-handler-duplicate/old.policy
    python log_route_receipt.py plan examples/01-same-handler-duplicate/old.policy examples/01-same-handler-duplicate/candidate.policy examples/01-same-handler-duplicate/events.json examples/01-same-handler-duplicate/contract.json review-out
    python tests/consumer.py review-out/demo-dictconfig.json examples/01-same-handler-duplicate/events.json
    python log_route_receipt.py undo review-out/repaired.policy review-out/receipt.json restored.policy

Example 01 attaches the same logical console handler at root and proc.worker,
so a worker INFO event in the candidate emits console twice. The old
configuration emits it once. The repair disables the extra worker slot,
while the protected proc.other event continues using the root console.
The demonstration prints a JSON event result, not a production log.
An admitted event may emit zero handlers; the gate and emitted sequence are
both part of the proof. Fallback is identified as @lastResort.

Inspect writes the raw SHA-256 and parsed graph, including ordered slots.
Render produces only a safe demonstration configuration:

    python log_route_receipt.py render examples/01-same-handler-duplicate/candidate.policy candidate-demo.json

Ready/exit0 creates report.json, repaired.policy, demo-dictconfig.json,
emissions.json and receipt.json in a new directory. Hold/exit3 writes only
the report. Refused/exit2 covers unsupported/invalid inputs, mismatched
identity, existing output or other I/O errors. Undo checks identities and
restores the original **candidate policy** bytes to a new output file.

The demonstration config maps each logical handler to a built-in
logging.StreamHandler on stdout, with a fixed ID-tagged formatter and
optional built-in logging.Filter. The consumer validates this narrow schema
before calling dictConfig, runs in a separate subprocess, captures stdout and
stderr, and compares only synthesized event IDs/names/levels. It refuses
optimized Python to keep its schema guards active. Do not use this generated
configuration as production file/network/audit logging configuration, supply a
real log, or run arbitrary third-party dictConfig files through it. The
artifact is only a synthetic diagnostic experiment.

## Policy, events and contract

Profile: "cpython-3.12-3.13-standard-logging-static-names".
ASCII policy with LF termination, first line LOG-ROUTE/1. Blank lines
and full-line # comments, then handler declarations, logger declarations,
and slots (in this order). Literal tab-separated fields:

    LOG-ROUTE/1
    handler	console	NOTSET	-
    logger	@	INFO	stop	-
    logger	proc	NOTSET	pass	-
    logger	proc.worker	NOTSET	pass	-
    slot	root	@	console	on
    slot	copy	proc.worker	console	off

Fields:
- handler: ID, level, filter name (or - for absent). One logical handler object
  per ID; that object is shared at every active slot referencing it.
- logger: name, level, pass/stop propagation flag, filter name or -. Root is
  represented by @ (actual LogRecord name root); root must be present, with
  stop flag (root has no parent). Unconfigured event loggers are implicit
  NOTSET/pass/no-handler/no-filter loggers with the nearest configured ancestor
  as parent. Dotted names up to six segments, each ASCII letter first and
  up to 24 letters/digits/_/-. The first segment root is reserved; @ is root.
- slot: unique slot ID, declared owner logger (or @), declared handler ID,
  on/off attachment flag. At most one slot per exact owner+handler pair,
  even if off. Slot line order is handler attachment order within that owner.
  Different owners can reference the same handler (so duplicates are real).
  Unused handler definitions and absent slots are allowed.

Handler/slot/event IDs are ASCII letter first, then letters/digits/_/-,
up to 40. Levels NOTSET=0, DEBUG=10, INFO=20, WARNING=30, ERROR=40, CRITICAL=50.
Filters use exact record name or descendants separated by a dot, not arbitrary
string prefixes; e.g. proc.worker matches proc.worker.sub, not proc.worker2.
Root name "root" may be used as a filter. No callable or factory
configuration, dynamic/custom filters, formatter input, arbitrary handler type
or stream reference. This is a declarative graph, not an arbitrary dictConfig.

events.json exactly {"events":[{"id":"worker","logger":"proc.worker","level":"INFO"},...]}.
Unique IDs, positive standard event levels only (no NOTSET).
No user message body, timestamp, real data, or log capture. Input event IDs
are the synthetic messages used when testing native logging.

Contract JSON exactly six fields:
- profile: exact profile above
- old_sha256, candidate_sha256, events_sha256: raw byte SHA-256
- selected: nonempty unique event IDs whose old gate/emission pair must return.
- editable: unique candidate switch IDs, "slot:<slot-id>" for on/off,
  "prop:<logger-name>" for pass/stop (root excluded). Unlisted switches are
  fixed. Levels, filters, logger and handler declarations, slot owners,
  slot target handlers and order remain unchanged from candidate.

Limits: policy64KiB; event/contract/receipt256KiB;16 declared loggers,
12 handlers,40 slots,100 events and8 editable switches (256 combinations).
Invalid/unsupported, duplicate declaration/JSON key/slot or unknown
selection is refused. No heuristic fallback.

## Routing, proof and reversal

Origin effective level is the first non-NOTSET level up the logger hierarchy
(or zero), regardless of propagation flags. Origin logger-level rejection
is level-block; an origin filter rejection after level acceptance is
name-filter-block; otherwise admitted. An admitted record travels to its
own logger then ancestors until stop. At each visited logger, active slots
are offered in their declared order. The ancestor's level and logger filter
are not rechecked. Each handler's own level/filter is checked per offer,
and the same logical handler may emit multiple times. lastResort emits at
WARNING or higher only when no handler slot at all was offered. It does not
run if a reachable slot rejects the record.

Report includes effective level and source, origin filter, gate, visited
loggers, offered slots, each rejection reason, ordered emitted IDs and
fallback flag for old/candidate/result. Contract projection is precisely
(gate, ordered emitted handler IDs); duplicate emissions and order matter.
Visited paths, effective numeric levels and rejection reason are diagnostic
details, not additional preservation conditions.

Enumerate every authorized switch combination. Among matching states choose
fewest changed switches; ties are lexicographic sorted (switch ID,new value)
pairs. This is exhaustive only in the explicit bounded event contract.
Replace just on/off or pass/stop value spans in the original candidate,
retaining all other bytes including comments, declarations and order. Receipt
binds original candidate SHA-256, result SHA-256, contract SHA-256 and changed
switch pairs. Undo verifies result identity, replaces the switches, and
checks exact candidate hash. Hashes check integrity, not authenticity,
authorization, or whether logging is suitable for production.

## Verification

32 synthetic examples indexed in examples/INDEX.json, 21 ready/11 hold.
Old/candidate policies, events, contract, generated safe dictConfig and actual
native emission results, planner report, and successful repaired artifacts
and inverse. Cases include same handler duplicate, ancestor level/filter
ignored, lastResort vs reached rejected handler, dotted name prefix, order
mismatch, propagation-stop level inheritance, equal zero emissions with
different gates, collateral veto, root direct filter and implicit parent.

    python -B tests/oracle.py
    python -B tests/guards.py
    python -B tests/external_cli.py

Independent oracle constructs fresh real logging.Manager/Logger objects and
native Handler/Filter objects, sharing actual handler instances across owners.
It independently enumerates changed subsets by cardinality (not the app's
Boolean enumeration), calls native logging and checks emitted order and origin
gates. A distinct actual application path runs each generated dictConfig in a
separate interpreter and observes its stdout/stderr. Synthetic event IDs only.

Results in verification/:

- 200 contracts,1034 events,2297 independently evaluated states,15192 native
  logging events;133 ready/67 hold,5 collateral vetoes,114 no-op,22 changed
  switches,34 selected events restored,288 protected,133 exact inverse.
  35 selected events had identical emissions but altered gate.
  Ready results contained136 lastResort and3 duplicate events,269 level-block,
  75 name-filter-block,127 admitted zero-emission events.
- Successful contract outputs: 133 actual dictConfig subprocesses/667 events.
- Guards: 155 actual CLI calls;33 policy,18 events,22 contract,11 receipt
  refusals;3 exclusive-output checks;15 inspect/render/inverse calls each.
  Five invalid demo configs and one optimized interpreter refused before
  applying dictConfig.
- External example execution: 32 plans,21 ready/11 hold,85 actual dictConfig
  subprocesses/313 events,21 native consumer-backed CLI inverses.

Both Python runtimes reproduce all six reports and complete examples.
Regenerate examples through tests/fixtures.py in a fresh directory without
an existing examples folder.

## Limits

Finite synthetic logging diagnostic review only. No actual security/audit
configuration assessment, production log capture, redaction, handler
side effects, custom filters or levels, global logging.disable, disabled
loggers, user-created LogRecords, adapters, threads/queues, mutable
configuration, exceptions, file/network destinations or arbitrary dictConfig.
The native demonstration assumes a fresh interpreter; effects on existing
loggers and actual sink identity/formatting are outside scope. Other Python
versions/OS, real adoption, demand and maximum workload performance are
unverified. The contract guarantees only its declared finite gate/emission
observations, not future events or production correctness.

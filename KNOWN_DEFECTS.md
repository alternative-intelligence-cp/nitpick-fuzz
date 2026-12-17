# Known defects — the recall set, and the list to deduplicate against

Every verdict in the `c3bdae2` columns was **measured on 2026-09-25** by the
library workbench's orchestrator. It used the recipe in `PLAN.md`, at the
workbench's pinned compiler built from `c3bdae2`. The "once fixed" columns are
what the compiler's maintainers stated for their fix, measured there. This
repository has measured them since: M1.3 at HUNT, M8 at HUNT2, and **M12 at HUNT3
`0c0f5a3`** (`results/0c0f5a3/known-m12.txt`), where every row gives its "once
fixed" verdict: 19 by `gen/check_known_fixed.py`, DEF-106's and DEF-108's six by
hand.

Identify a fix at HUNT by its commit:
`git merge-base --is-ancestor <commit> <HUNT>`. Where no commit is given, the
fix had not landed on `main` when this was written; find it by its subject in
`git log origin/main`, for example `1.6.0 step 3g`.

## DEF-99 — a move out of `fixed` storage compiles, and faults

`fixed` storage is an LLVM `constant` global, and moving out of it stores the
vacancy into that constant.

- **Fixed at** `6fb85d3` (1.6.0 step 3f), as a refusal: `NITPICK-TYPE-084`.
- **Workbench id** O-N20.

| `known/def99_fixed_move/` | npkc at `c3bdae2` | -O0 | -O2 | once fixed |
|---|---|---|---|---|
| `case1_element_move` — `move(NAMES[1i64])` | 0 | **107** | **95** | refused `TYPE-084` |
| `case2_element_pass` — `pass NAMES[i]`, an implicit move | 0 | **107** | **95** | refused `TYPE-084` |
| `case3_scalar_move` — `move(V)` of a `fixed string` | 0 | **95** | **95** | refused `TYPE-084` |
| `case4_clone_control` — the same reads by `.clone()` | 0 | 0 | 0 | 0 / 0 |

## DEF-102 — a write through a LENT parameter frees the caller's value

An ordinary by-value parameter is a loan. Assigning an owning field of it drops
the caller's value.

- **Fixed in** 1.6.0 step 3g, as "a loan is read-only when it owns":
  `NITPICK-TYPE-085`. This covers every write path — assignment into or to the
  place, `@`, `$$i`/`$$m`, pointer-receiver calls — except calls through a
  `dyn` receiver.
- **Workbench id** O-N21.

| `known/def102_lent_param/` | npkc at `c3bdae2` | -O0 | -O2 | once fixed |
|---|---|---|---|---|
| `lent_field` — callee writes `b.s = …`; caller reads `b.s` | 0 | **70** | **70** | refused `TYPE-085` |
| `lent_field_nodread` — the same, returning normally | 0 | **95** | **95** | refused `TYPE-085` |
| `ctl_local` — the same write on a local | 0 | 22 (the new value) | 22 | 22 / 22 |
| `ctl_whole_lent_string` — `s = …` to a lent `string` | 0 | 21 (caller intact) | 21 | refused `TYPE-085`: the rule covers a whole-binding assignment |
| `ctl_move_param` — the write on a `move Box:b` | 0 | 0 | 0 | 0 / 0 |

## DEF-104 — a lent `T` in a generic body escapes the loan rules

A generic function can hand back its lent `T` parameter as a second owner.

- **Fixed in** 1.6.0 step 3g, alongside DEF-102. A pass-out is refused with
  `NITPICK-TYPE-047`, and `@x` of a lent `T` with `NITPICK-TYPE-085`.
- **Workbench id** O-N22.

| `known/def104_generic_lent/` | npkc at `c3bdae2` | -O0 | -O2 | once fixed |
|---|---|---|---|---|
| `gen_id` — `func:id<T> = T(T:x) { pass x; }` at `string` | 0 | **95** | **95** | refused `TYPE-047` |
| `gen_id_read` — the same, the result passed out and read | 0 | **70** | **70** | refused `TYPE-047` |
| `ctl_concrete` — the same function written for `string` | **1**, `TYPE-047` | — | — | 1, `TYPE-047` |

## DEF-105 — an imported `fixed` binding's type resolves in the importer's scope

- **Fixed in** 1.6.0 step 3h.
- **Workbench id** O-N23.
- `rows.npk` declares `pub struct:Row = { int64:x; int64:y; }` and
  `pub fixed Row[2]:ROWS`. It is a support module, never a root.
- **Run the cases from their own directory.**

| `known/def105_import_scope/` | npkc at `c3bdae2` | -O0 | -O2 | once fixed |
|---|---|---|---|---|
| `case1_table_only` — `ROWS` imported alone | **1**, `TYPE-001` at `rows.npk` | — | — | compiles, runs 0 |
| `case2_same_name` — beside the importer's own `Row { y; x; }` | 0 | **10** (wrong field) | **10** | 0 / 0 |
| `case3_wider_same_name` — beside a 3-field `Row` (24-byte stride over 16-byte rows) | 0 | **10** | **10** | 0 / 0 |
| `case4_type_imported` — `Row` imported by name as well | 0 | 0 | 0 | 0 / 0 |
| `case5_type_imported_same_name` — `Row` imported by name, and a same-named struct | **1**, `RESOLVE-001` | — | — | 1, `RESOLVE-001` |
| `case6_scalar_same_name` — a `fixed Row` scalar beside a same-named struct | 0 | **10** | **10** | 0 / 0 |
| `case7_function_only` — a function returning `Row`, imported alone | 0 | 0 | 0 | 0 / 0 |

## DEF-106 — a write INTO a `fixed` binding's element or field compiles, and stores into the constant

`fixed` storage is an LLVM `constant` global, as in DEF-99. The whole binding's
assignment is refused (`NITPICK-ASSIGN-002`) and so is its address
(`NITPICK-TYPE-071`), but an assignment to one of its parts — `FA[i] = …;`,
`FX.s = …;`, `FX[0i64] = …;` — compiles and stores into the constant.

- **Fixed in** 1.6.0 step 4b, as a refusal: `NITPICK-TYPE-086`. No commit is
  given: find it by its subject, `1.6.0 step 4b`.
- **Workbench id** O-N24.
- **The workbench's verdicts:** where the written part owns (a `string`, a
  `Box`), the program exits **95** on both legs. Where it is a plain value, it
  exits **107** at -O0, and at -O2 the write is silently dropped.
- Added on 2026-09-26, after M4, on the author's instruction. Its `known/`
  case (below) was added at M9's merge; the grid's own cells are its instances too; their
  verdicts were measured by this repository's M3 run at `c3bdae2`, not by the
  workbench. At a HUNT without step 4b they are deduplicated here, not
  re-investigated.

| `known/def106_fixed_part/` | npkc at `c3bdae2` | -O0 | -O2 | once fixed (at `c970483`) |
|---|---|---|---|---|
| `case1_owning_elem` — `FA[1i64] = "gamma"` into `fixed string[2]:FA` | 0 | **95** | **95** | refused `TYPE-086` |
| `case2_plain_elem` — `FI[1i64] = 7i64` into `fixed int64[2]:FI`, then read | 0 | **107** | **11** (the write dropped) | refused `TYPE-086` |
| `ctl_local_elem` — the same write into a local array | 0 | 0 | 0 | 0 / 0 |

| grid cells (`ra`, `dx`) | the write | npkc at `c3bdae2` | -O0 | -O2 | once fixed |
|---|---|---|---|---|---|
| `c0039`, `c0040` | `FA[i] = …` into `fixed string[2]:FA` | 0 | **95** | **95** | refused `TYPE-086` |
| `c0185`, `c0186` | `FX.s = …` into `fixed Box:FX` | 0 | **95** | **95** | refused `TYPE-086` |
| `c0203`, `c0204` | `FA[i].s = …` into `fixed Box[2]:FA` | 0 | **95** | **95** | refused `TYPE-086` |
| `c0205`, `c0206` | `FA[i] = …` into `fixed Box[2]:FA` | 0 | **95** | **95** | refused `TYPE-086` |
| `c0645`, `c0646` | `FX[0i64] = …` into `fixed string[2]:FX` | 0 | **95** | **95** | refused `TYPE-086` |
| `c0753`, `c0754` | `FX[0i64] = …` into `fixed Box[2]:FX` | 0 | **95** | **95** | refused `TYPE-086` |
| `c0151`, `c0152` | the imported twin of `c0039`: `TBL[i] = …` (`imported_fixed_typed`, `str`) | 0 | **95** | **95** | refused `TYPE-086` |
| `c0329`–`c0332` | the imported twins of `c0203`–`c0206` (`imported_fixed_typed`, `box`) | 0 | **95** | **95** | refused `TYPE-086` |
| `c0353`–`c0356` | the same, beside a same-named, same-layout `Box` (`imported_fixed_same`) | 0 | **95** | **95** | refused `TYPE-086` |
| `c0371`, `c0372` | `TBL[i].s = …` beside a wider same-named `Box` (`imported_fixed_wider`): DEF-106 reached through DEF-105's wrong stride | 0 | **95** | **107** (`ra`), **0** (`dx`) | *inferred, not stated:* refused `TYPE-086` once DEF-105's fix resolves the row to the table's own `Box` |

## DEF-107 — a view's root can be written while the view is live

A view (`string_bytes`, `string_from_bytes`, a range view) has an ESCAPE rule
and no freeze. Its root can be reassigned, cleared or grown while the view is
still used, and the view then reads rewritten or freed memory. The compiler
seat's six-line reproduction, with no `wild` and no `=>!`:
`string:d = …; string:s = string_from_bytes(d.ptr, 5i64); d = …;`. `s` reads
the poison (exit 12 in its encoding).
- **Fixed in** 1.6.1 step 0, as a refusal: `NITPICK-BORROW-015` — a view's
  root is frozen for the view's lexical lifetime (the author's D-325). Find it
  by its subject; HUNT2 `9126350` carries it. **M9's F-004 is a gap in that
  fix** (`findings/F-004-view-root-freed-through-callee/`): a callee that moves
  the value out through `@x` or `$$i x` still frees the root.
- **Deduplicate** any view-outlives-its-root cell against this.
- **Workbench id** O-N25.

## DEF-108 — a function that falls off its end returns a zero value

`func:f = int64() never fails { };` compiles and returns 0. A missing path
returns 0 on the other path, a `string` returns empty, a `bool` false, and
**a fallible function returns a success carrying 0**. `main` falling off its
end exits 0.
- **Fixed in** 1.6.0 step 5c, as a refusal: `NITPICK-FLOW-001`, by the
  author's rule: every path of every function, `NIL` functions included, ends
  in `pass`, `fail`, `exit` or a trap. Find it by its subject; HUNT2 carries it.
- **Once a HUNT compiler carries it, every generated program must leave
  explicitly** (`pass NIL;` in every `NIL` function), or its cells are refused
  for the wrong reason.
- **Workbench id** O-N26.

| `known/def108_fall_off/` | npkc at `c3bdae2` | -O0 | -O2 | once fixed (at `c970483`) |
|---|---|---|---|---|
| `case1_empty_body` — `func:f = int64() never fails { };`, read against 5 | 0 | **10** (it read 0) | **10** | refused `FLOW-001` |
| `case2_fallible_missing_path` — `g(0)` falls off a fallible function | 0 | **12** (a success) | **12** | refused `FLOW-001` |
| `ctl_explicit` — the same function leaving on every path | 0 | 0 | 0 | 0 / 0 |

M10.3's other two shapes — a missing path in a function that cannot fail, and
`main` without `exit` — have no `known/` case yet; M10.3 needs its own programs
for them.

## Closed as faces of known defects (measured at 3g by the compiler seat)

- **F-001** (this repository's `findings/F-001-for-binding-write/`) — a write
  through a `for` binding over owning elements. This is DEF-102's for-binding
  face, refused `NITPICK-TYPE-085` at 1.6.0 step 3g.
- **F-002** (`findings/F-002-generic-move-of-loan/`) — `move(x)` of a lent `T`
  in a generic body. This is DEF-104's move face, refused `NITPICK-TYPE-047`
  at 3g.
- **Resolved:** F-002's control `ctl_gen_move_param` was once reported as exit 2
  at 3g. That was a stale cached binary in the compiler seat's batch loop. Run one at
  a time, it exits **21 on both legs under 3g** (the amended tree `5bdae98`). Any HUNT
  carrying 3g must still give 21.
- **The F-001/F-002 note (M12).** The compiler's registry names neither finding: DEF-102's and
  DEF-104's records (OPEN_DECISIONS:2282-2330 at the time of the registration audit) do not cite
  them. Their closure rests on the workbench's O-N21 and O-N22, step 3g (landing 59), this
  repository's `VERDICTS-9126350.txt`, and now `VERDICTS-0c0f5a3.txt`: at HUNT3 `0c0f5a3` F-001's
  13 programs are `TYPE-085` and F-002's 4 `TYPE-047`, the controls as recorded, `ctl_gen_move_param`
  21/21.
- The compiler's chain was re-based after 3g's first harness. The planned shas are 3g
  `5bdae98`, 3h `c1a4a05`, step 3 `0da2be7`, step 4 `996784e`, 4b `f87d2df` (DEF-106),
  5 `4e467bc`, 5b `77314e9`, then 5c (DEF-108, `FLOW-001`). **Identify each by its
  commit SUBJECT, not by a sha**, since a chain can be re-based again.

## M9's findings, registered by the compiler seat — deduplicate against these

Registered on 2026-09-26 in the compiler's OPEN_DECISIONS §4, each citing this
repository's `findings/` directory and `main` `88e6355` as its evidence. **All
nine are fixed in the compiler's subcycle 1.6.1d, which lands after 1.6.1c** —
so none is fixed in HUNT2 `9126350`, nor in `9f6f370`. Find each fix by its
subject. Each bullet now carries its landing (1.6.1d step 1 = landing 74, step 3 =
76, step 3b = 78, step 4 = 79) and M12's measurement at HUNT3 `0c0f5a3`
(`findings/F-0NN-*/VERDICTS-0c0f5a3.txt`, `results/0c0f5a3/MOVES12.md`).

- **DEF-118** — F-003: a consuming `pick`'s binding escapes the move rules (a
  read after its move, a second move). **Fixed at landing 74.** At HUNT3: F-003's four defect programs `MOVE-001`; the grid's 44 cells refused.
- **DEF-119** — F-004: a move out through a pointer while a view of the root is
  live (the freeze records a write, not a move out). **Fixed at 74.** At HUNT3: `view_addr_to_freeing_callee`
  `BORROW-015`, DEF-119's code; `view_claim_i_to_freeing_callee` `BORROW-013`, which is DEF-123's (a `$$i` claim's
  holder), also landed at 74 (worded so in M13, M12v's finding (2)).
- **DEF-120** — F-005: `(<-p) = v` never drops the old value. **Fixed at 76.** At HUNT3: live 0; the grid's 113 leak cells clean (its other 4 are DEF-123's REFUSE cells, refused).
- **DEF-121** — F-006: a consuming `pick`'s binding is never dropped. **Fixed at 76.** At HUNT3: live 0; 24 of the grid's 28 cells clean, the other 4 F-049's (below).
- **DEF-122** — F-007: `to_cstring`'s buffer is never freed. **Fixed at 78** (D-328). At HUNT3: the churn's peak is 10, not 10 × N; 60 `OwnedFd` cells' live bytes fell to 0.
- **DEF-123** — F-008: a write through a `$$i` claim's holder is not refused. **Fixed at 74.** At HUNT3: `BORROW-013`; the grid's 40 cells refused.
- **DEF-124** — F-009: a re-initialised `move` parameter cannot be read. **Fixed at 79.** At HUNT3: 22/22; the grid's 72 cells clean. The same shape at a consuming pick's binding is F-049, new at 74.
- **DEF-125** — F-010: the lent-`dyn` swap refused `BORROW-002` since 1.6.1
  step 0. **Fixed at 79.** At HUNT3: 0/22/22; the grid's 12 cells clean.
- **DEF-126** — M8's observation: a `TYPE-007` message names two same-named
  types by one word (the workbench's O-N29). The refusal is right. **Fixed at 1.6.1d
  step 4, landing 79** (NOTICES row 79 names it); a message, not measured here.

## M10's findings, and one of the compiler seat's own — deduplicate against these

Registered on 2026-09-26 by the compiler seat, each citing this repository's
`findings/` and its M10 verdicts; **all are fixed in the compiler's subcycle
1.6.1d** (its step 1: DEF-127 and DEF-134; step 2: DEF-128 … DEF-130; step 4:
DEF-131 … DEF-133), so HUNT2 `9126350` and `9f6f370` still carry them. Those steps
are landings 74, 75 and 79. At HUNT3 `0c0f5a3` (M12) every finding below gives its
fixed verdict.

- **DEF-127** — F-011: a `for` binding outlives its loop in the emitter; an
  outer binding of the same name reads the loop's slot, and past it. **Fixed at 74.** At HUNT3: 0/0.
- **DEF-128** — F-012: a `for` over a range runs zero times at its type's edges. **Fixed at 75.** At HUNT3: 0/0.
- **DEF-129** — F-013: `loop` and `till` widen an unsigned bound by its sign. **Fixed at 75.** At HUNT3: 0/0.
- **DEF-130** — F-014: `till` with a negative limit counts down. **Fixed at 75.** At HUNT3: 0/0.
- **DEF-131** — F-015: `<=>` refused by the emitter (`EMIT-002`). **Fixed at 79.** At HUNT3: 0/0, and M11's seven `<=>` claims agree.
- **DEF-132** — F-016: a `pick` range pattern with a negative bound is `EMIT-002`. **Fixed at 79.** At HUNT3: 4/4.
- **DEF-133** — F-017: seven reference sentences the compiler contradicts. **Fixed at 79** (d7 by D-331, d1–d6 by correcting the references). At HUNT3: `d7` is `TYPE-004`.
- **DEF-134** — the compiler seat's own: a by-value receiver method called on
  a POINTER (`q.peek()` with `Box->:q`, `peek = int64(Box:self)`) reads the
  pointer's bits as the struct — a silent wrong answer at every pin. **Fixed at 1.6.1d
  step 1, landing 74** (NOTICES row 74 names it); no program of this repository's.

## M11's findings, registered by the compiler seat — deduplicate against these

Registered on 2026-09-26, each citing this repository's `findings/` and `main` `3d7d924`. **DEF-144 … DEF-153 are
fixed in the compiler's subcycle 1.6.1e** (DEF-153 for its sixteen rows), so HUNT2, `9f6f370` and `1b4f0c6` still carry
them. **DEF-154 (F-028's ninety-four documentation rows) is OPEN** in the compiler's registry (status read at HUNT3
`0c0f5a3`, 2026-10-15). A resumed M11 must not report these again. Landings: 1.6.1e step 1 = 77, step 2 = 80, step 3 =
83; M12's measurement at HUNT3 follows each.

- **DEF-144** — F-018: a macro's free name, alone or as a comparison's operand, reads the call site's local. **Fixed at 77.** At HUNT3: 0/0; `mc0188`, `mc0202` agree.
- **DEF-145** — F-019: a `'\u{…}'` escape is typed `char8` and truncated to its low byte. **Fixed at 77** (the escape is `char32`). At HUNT3: `u1` `TYPE-007`, `u2` 0/0.
- **DEF-146** — F-020: the scope-exit join relays the last-spawned child's error, not the first. **Fixed at 77** under D-334 (the earliest-*spawned* child's error). At HUNT3: `j1` 0/0; the control `ctl_j3` now 10/10, the file the fuzzer's to re-spell (the author's call).
- **DEF-147** — F-021: an expired `timedwait` returns success after the full wait. **Fixed at 77.** At HUNT3: 0/0.
- **DEF-148** — F-022: a shared arena destroyed while a spawned thread holds it. **Fixed at 77.** At HUNT3: `BORROW-016`.
- **DEF-149** — F-023: an un-awaited `async` method call is accepted and emits an undefined symbol. **Fixed at 80.** At HUNT3: `TYPE-043`.
- **DEF-150** — F-024: `npkc` traps (exit 3) on three macro and depth shapes. **Fixed at 80.** At HUNT3: `PARSE-001` (c1's `$$i` receiver, the reference's own example's), `PARSE-012`, 0/0.
- **DEF-151** — F-025: `--extra-picky=no-wildx` refuses every program, at the prelude. **Fixed at 80.** At HUNT3: the flag accepts the canary.
- **DEF-152** — F-026: `tfp64<Meters>` is accepted and its unit ignored. **Fixed at 80.** At HUNT3: `TYPE-016`.
- **DEF-153** — F-027: the sixteen lower-priority rows. **Fixed for its rows**: three at 78 (the `cstring` literal), twelve at 83, `mc0309b` at 90 (D-338); `mc0085b` became a documentation row. At HUNT3 its claims agree.
- **DEF-154** — F-028: the ninety-four documentation rows. **OPEN** (documentation; no landing). At HUNT3 none of its claims moved.

## M11 sessions 8 and 9's findings (F-029 … F-048), and the registry's DEF-227 … DEF-253 — deduplicate against these

Registered from 2026-10-07 in the compiler's OPEN_DECISIONS §4 (from the workbench's O-N35 and O-N36), with
the compiler seat's own and the library seats' entries beside them. **Status read at HUNT3 `0c0f5a3`** (landing
113, 2026-10-15; `git show 0c0f5a3:meta/roadmap/OPEN_DECISIONS.md` and `meta/NOTICES.md`), and every fixed row
**measured there by M12** (`findings/F-0NN-*/VERDICTS-0c0f5a3.txt`, `results/0c0f5a3/`). HUNT2 `9126350` and
`93bcb66` carry every one of these.

Fixed:
- **DEF-227** — F-037: a trait object built by `x => dyn Trait` read freed memory. **Fixed at landing 94**
  (`05a7b02`). At HUNT3: `u1`/`u2`/`u3` 0/0 (they answer 7), and `as0453` agrees.
- **DEF-228** — the workbench's O-N38 item 1: the `&{ }` splice leaked every `to_string` result. **Fixed at 95**
  (`d98c5e1`). No program of this repository's.
- **DEF-229** — F-041: npkc did not terminate on an unbounded generic instantiation. **Fixed at 96** (`afa8499`):
  `NITPICK-TYPE-018`. At HUNT3: `h1` is `TYPE-018` in 0.09 s, and `tr0586` agrees.
- **DEF-230** — F-047: a write through a `fixed uint8[]` view landed. **Fixed in two steps**, at 98 (`9fede45`,
  D-348) and 103 (`7e91730`, D-350/D-351: `fixed T[]` a type). At HUNT3: `s1`/`s2` `TYPE-086`, `ctl_s3` 0/0,
  `ctl_s4` `ASSIGN-002`; `ty1719b` agrees.
- **DEF-231** — `ty1657`, F-044's frac row: a `frac` printed its stored parts, so −(1 3/8) read "-2 5/8". **Fixed
  at 97** (`28194e0`, D-347). At HUNT3: `ty1657` agrees. `ty1635`, whose claim was the old invariants, now
  disagrees (10/10): D-347 changed them.
- **DEF-232** — F-048: a struct with a `NIL` field was emitted as `{ i32, void }`. **Fixed at 112** (`958890a`): a
  `NIL` member occupies nothing in the emitter too (D-084). At HUNT3: `n1`/`n2` 0/0, `ctl_n3` 0/0; `ty1944` agrees.
- **DEF-233** — F-038: npkc exited 3 on `give` or `fall` outside a pick arm. **Fixed at 111** (`e50eaf4`):
  `NITPICK-TYPE-094`; `NITPICK-TYPE-040` inside a `defer` body. At HUNT3: `c1`/`c2` `TYPE-094`, `ctl_c3` 0/0;
  `as0202`, `as0203` and `as0267.sh` agree.
- **DEF-235** — F-029 and F-036 (a): a keyword accepted as a declared name. **Fixed at 113** (`0c0f5a3`): every
  declared name of every kind is an identifier, `PARSE-001`. At HUNT3: `k1` `PARSE-001`, `k2` `PARSE-001` beside
  its `PARSE-002`; `lx0054`, `lx0114`, `lx0121` agree. Three claims are now refused at a binding named `buffer`
  before their own claims are reached (`me0119`, `me0119b`, `me0183`), and `md0042` at a `mod:mod;` header:
  their re-spelling is `nitpick-fuzz_2`'s to schedule.
- **DEF-237** — F-045: `??` on a `Result` advised the retired `?`. **Fixed at 113**: the advice names `?!`/`?|`
  (D-175). At HUNT3: `d1` is still `TYPE-007`, with the new advice.
- **DEF-238** — F-046 (a): a `frac` member assigned or addressed passed the checker and was `EMIT-002`. **Fixed
  at 111**, "both rows": `NITPICK-TYPE-024` by name. At HUNT3: `ty1649` agrees.
- **DEF-241** — the template's lone string item aliased. **Fixed at 95** (`d98c5e1`). No program of ours.
- **DEF-243** — the workbench's O-N40 item 1: a builtin named as a value. **Fixed at 107** (`508d7c5`):
  `NITPICK-TYPE-054`. No program of ours.
- **DEF-246** — DEF-230's faces: a `fixed` view meeting a plain slot. **Fixed at 103**: `TYPE-007`. At HUNT3:
  the six M11 claims binding `string_bytes` into a plain `uint8[]` are refused `TYPE-007` (Option C's), and
  `bi0010`/`bi0017` agree for that reason, not their own.
- **DEF-247** — `fixed`/`stack` as return qualifiers. **Fixed at 103.** No program of ours (M13's search: `git grep
  -nE 'func:[A-Za-z_0-9]+ *= *(fixed|stack) ' -- '*.npk'` and the same over `cells/` and `cells9/` find none).
- **DEF-248** — F-046 (b): a `fixed` parameter reassigned. **Fixed at 102** (`98cfe35`): `ASSIGN-002`. At HUNT3:
  `ty1873` agrees.
- **DEF-249** — the workbench's O-N41: `exit` of a fallible call. **Fixed at 104** (`085bc01`). No program of ours
  (M13's search: `git grep -nE '\bexit +(raw +)?[A-Za-z_][A-Za-z_0-9.]*\(' -- '*.npk'` finds one `exit` of a call,
  `cc0264`'s `exit c.load() - 1i32;`, an `atomic<int32>` load that cannot fail; `cells/` and `cells9/` have none, and
  no M12 move is landing 104's).

Partly fixed:
- **DEF-234** — F-034: (a) an `extern` method with a byte-slice parameter generates a stub refused `TYPE-072`,
  (b) `use mod.f;` is `RESOLVE-002`, (c) a constant cycle's `RESOLVE-006` named no cycle. **(c) fixed at 113**
  (one report per cycle, naming its chain; `md0183` agrees at HUNT3); **(a) and (b) OPEN.**
- **DEF-236** — F-039 (a)(c)(d)(e) and F-042: **(c), (d) and (e) fixed at 113**: a non-constant `joins` deadline
  is `TYPE-045`, an attribute the language does not have `NITPICK-DERIVE-007`, an `opaque struct` outside an
  `extern` block `NITPICK-RESOLVE-014`. At HUNT3 `as0555`, `as0583`, `as0043` and `tr0368` agree, and `as0572`'s
  `#[align(16i32)]` is refused (D-020: the language has no `#[align]`). **(a), a `comptime` value parameter, is no
  longer OPEN: fixed at 117** (`76a8102`; S-135 settled as D-353, out until designed): it is refused by name at its
  declaration as `NITPICK-TYPE-095`. Measured by M13 at HUNT4 `c72639f`, one compile of `m11/programs/as0062.npk`:
  npkc 1, `NITPICK-TYPE-095 as0062.npk:10:12`, "`K` is a `comptime` value parameter, a form the language reserves
  and has not designed (D-353)", at line 10, `func:scale<comptime int32:K> = int32(int32:x) never fails { pass (x *
  K); };`. HUNT3 gives `NITPICK-EMIT-002` at 10:71 (measured in M13 too). With (a), all of DEF-236 is fixed at HUNT4.

Open at HUNT3:
- **DEF-190** — F-036 (b): a literal's trailing `_` (`10_i32`) accepted. OPEN at HUNT3.
- **DEF-239** — documentation: F-030, F-031, F-032, F-033, F-035, F-040, F-043 and F-044 (32 TYPE rows), by file.
  OPEN; a documentation-sync landing, none scheduled. F-039 (b) and F-046 (c), the backward pipe, are **not
  defects**: `<|` takes its function on the right (DEF-236's note); they correct F-031's pipe row.
- **DEF-240** — this repository's BUILD observation: npkg's unknown-stage message omits `explore`. OPEN.
- **DEF-242** — the prelude's site table in every emission. OPEN, low.
- **DEF-244** — the workbench's O-N40 item 2: a sibling import (`RESOLVE-010`). OPEN.
- **DEF-245** — the sixth face of DEF-164: a failing declaration header's body reported again. It names
  `as0100` and six more fuzz programs (`tr0425`, `cc0151c`, `md0219`, `tr0448`, `vf0580`, `tr0550`). OPEN, low.
  At HUNT3 none of the seven moved.

Open at HUNT3, fixed since (each row names its landing; this heading is M14 (1b)'s, M13v's finding (7)):
- **DEF-250** — the library seats' report: a module binding with no initialiser emitted read-only; -O2 answers 0.
  OPEN at HUNT3 (registered there by `nitpick-compiler_37`). **Fixed at landing 114** (`2f0937a`): D-211 is asked of
  every module binding, `TYPE-055` at the declaration. **Measured by M13 at HUNT4 `c72639f`:** the seed
  `bare_binding` is refused `NITPICK-TYPE-055` (107/11 at HUNT3 and the baseline), and all 86 of grid13's section A
  faces with it (a write faulting at -O0 and reading zero at -O2, a read of the zero default, an atomic store
  faulting on both legs, a channel `send` failing); `results/c72639f/MOVES13.md` rows 8, 11–15.
- **DEF-251** — the same report: a NULL store; -O2 is `unreachable`. **(i) fixed at landing 115** (`7992c77`):
  `null_pointer_is_valid` on every emitted `define`. **(ii) fixed at landing 119** (`34979dc`, D-355, S-136's option
  (c)): `NULL` where a plain pointer or an Optional is expected is `TYPE-096` at the literal. **Measured by M13 at
  HUNT4 `c72639f`:** the seed `null_store` is refused `NITPICK-TYPE-096` (107/99 at HUNT3 and the baseline), and so
  are grid13's 78 plain section B faces, among them the inferred face measured at HUNT3 and the baseline (a struct
  reached through a parameter or a return, loaded and unread: the `NULL` test folded away, 107/0); under (i) the
  `wild` store, used load, field read and `wild` callee fault on both legs (107/107). **A dead `wild` load still
  faults at -O0 and is deleted at -O2 (107/14): F-051**, the check of (i), scope wild. `MOVES13.md` rows 9, 16, 17.
- **DEF-252** — the library seat's report of 2026-10-15: a view re-seated by a CALLEE outlives the block's
  string, exit 170 at both legs, **a use after free in safe code**. OPEN at HUNT3 (registered at 113). **Fixed at
  landing 116** (`2f50640`): `BORROW-002` at a callee's store into a destination the frame owns. **Measured by M13
  at HUNT4 `c72639f`:** the seed `probe08h_view_reseated` is refused `NITPICK-BORROW-002` (170/170 at HUNT3 and the
  baseline), and so are grid13's section E faces for a callee storing into the whole pointee, into a field,
  through a method and two levels down (8). **A callee storing into an element of an array of holders still reads
  the poison at HUNT4 (170/170): F-050.** `MOVES13.md` rows 10, 19.
- **DEF-253** — the same report: a `Self->` trait method called through a bound does not link. OPEN at HUNT3
  (registered at 113). The registry at HUNT4 records it **fixed at landing 118** (`c9baa9e`, with DEF-254); no
  program of ours exercises it (read, not measured).

Registered since M12 (status read in the registry at HUNT4 `c72639f`, landing 137, 2026-10-21):
- **DEF-256** — F-049 (M12, `findings/F-049-pick-binding-reinit-refused/`): a consuming `pick`'s binding re-assigned
  after a move was `MOVE-001` at its next read, a false refusal new at landing 74 (DEF-118's fix), DEF-124's shape at
  a third binding kind. Registered at landing 116 by `nitpick-compiler_38`, lower priority (a refusal of what
  MEMORY_REFERENCE §2.3 admits). **Fixed at landing 132** (`6f0f518`, 2026-10-18): `assign_assign` (bindings.npk)
  marks a `SYM_PAT` target assigned, as it marks a local and a parameter. **Measured by M13 at HUNT4:**
  `pick_reinit_read` and `pick_reinit_loop` 0/22/22, the controls unchanged; the M9 grid's 24 cells clean.

M13's findings (2026-10-21), each present at the baseline, verified by the fuzzer's manager (PLAN D6, the manager's
since 2026-10-15: `README.md:46`) and registered as DEF-272, DEF-273 and DEF-274. **Status read in the registry at
HUNT5 `249eae9`** (landing 161; rewritten in M14 (4)); each "fixed" is confirmed by M14's `gen/run_findings.py` at
HUNT5, twice, under 20.1.2 (`findings/F-05[012]-*/VERDICTS-249eae9.txt`). The fuzzer's manager re-measured them at
landings 138, 142 and 146 on its own builds under 20.1.2: reported by the M14 brief, not measured here.
- **F-050 = DEF-272** (`findings/F-050-callee-view-store-into-array-element/`): a callee storing a block-local view
  into an element of the array behind its pointer argument outlived the storage, 170 at both legs at HUNT4. **FIXED
  at landing 138** (`2a9d601`): an explicit `<-` is a place step to the escape and aliasing analyses. At HUNT5 the two
  holes, `elem_callee` and `elem_field_callee`, are `BORROW-002`, and the three controls are as at HUNT4
  (`ctl_elem_direct` and `ctl_whole_callee` `BORROW-002`, `ctl_elem_outlives` 0/0).
- **F-051 = DEF-273** (`findings/F-051-wild-dead-load-legs-disagree/`): a dead load through a `wild` `NULL` pointer
  faults at -O0 and is deleted at -O2. **Ruled R1 by S-140** (the author, 2026-10-22 03:49:41) and recorded as
  **D-364 with landing 142** (`79cd363`), which amended TYPE_REFERENCE §27; there is no compiler change. F-051's three
  programs are the legs' one permitted disagreement, and `ctl_wild_used_load` guards the other half, the used load
  that faults at both legs. **Not a defect.** At HUNT5: 107/14, 107/0 and 107/14, the control 107/107; grid14 classes
  the three as `PERMITTED:S-140` (M14, `gen/classify14.py`).
- **F-052 = DEF-274** (`findings/F-052-atomic-method-through-pointer-not-lowered/`): an atomic's method called through a
  pointer with `.` passed the checker and was `EMIT-002`. **FIXED at landing 146** (`915f427`). At HUNT5 its three
  programs compile and run 0/0, and so do its two controls.

Not registered: M14's finding (2026-10-25), a candidate for the fuzzer's manager (PLAN D6), present at the baseline:
- **F-053** (`findings/F-053-wild-used-load-legs-disagree/`): a load through a `wild` `NULL` pointer whose value the
  program text reads, but on the path run decides nothing (read in a branch not taken, by a callee that ignores it,
  by a copy never read, in `v - v` or `v != v`), faults at -O0 and is sunk or deleted at -O2 (107/0), where §27 says a
  load whose value the program USES faults at both legs. Scope wild, reported apart as the check of §27 (D-364).
  *M14v (M14's verification, 2026-10-25) found this entry unrequested by M14's brief (its F3; M13 did the same for
  F-050 … F-052) and ruled it non-blocking, so it stands as M14 left it (a note of M15 (1b)).*

## The DEF-296 family (DEF-289, DEF-296 … DEF-311), registered by the compiler seat, measured where a grid cell exists by M15 — deduplicate against these

A VIEW of a pointer parameter's pointee (`string_bytes(p.s)`, `S->:p`) stored into the frame's own storage by some
road, the pointee then written (freeing the old body), the stored view then read: a use-after-free in safe code at
both legs, unless D-325's freeze refuses the write (`NITPICK-BORROW-015`). These are the compiler seat's
registrations, not this repository's findings. The status and the one-line shapes are read in the registry at HUNT6
`1480ca8` (landing 163; `meta/roadmap/OPEN_DECISIONS.md`, read on 2026-10-28). F-050 = DEF-272 (M13's block above,
fixed at landing 138) is this class's callee-store-into-an-array-element face and is not repeated here. The last
column names the grid15 cells that exercise each row, with their verdicts at both compilers (M15 (4)); each `pp`
cell's twin is the next id, clean at both. A cell is mapped to a row by the registry's shapes, read, not bisected
(M15 runs REG155 and HUNT6 only). A row the grid cannot reach says "no grid cell", and M15 does not measure it.
(The brief's §3 names DEF-302 as `destroy`, DEF-304 and DEF-306 as spawn and DEF-310 as
the `List` reallocation; HUNT6's registry gives DEF-302 the aliased pointer write, DEF-304 and DEF-307 the `List`
element pointer, DEF-306 the spawn's lend and DEF-310 `destroy`. The rows follow the registry.)

| DEF | the shape (the registry's, in one line) | at HUNT6 `1480ca8` | grid15 cells |
|---|---|---|---|
| DEF-289 | the view stored through a slice's element: face 1 a local slice's (`sl[0i64].v = …`), face 2 a slice parameter's, into the caller's array | FIXED: face 1 at 156 (`a5693a6`), face 2 at 157 (`5cc1fb9`) | face 1: `n045` `sle`, `n047` `sle` inner; face 2: `n061` `csl`, `n063` `cslv`, `n065` `cslv` inner. HUNT6 refuses all five, REG155 reads 70/70 |
| DEF-296 | the view stored through a pointer local, or a pointer field on the path, into this frame's own storage (eight faces, `.internal/handoff_35/probes_sib/`) | FIXED at 156 (`a5693a6`) | `n025`/`n027` `pl`, `n029`/`n031` `pld`, `n033`/`n035` `plw`, `n037`/`n039` `pf`, `n041` `tl`, `n051`/`n053` `lst`, `n057`/`n059` `cpl`, `n081`/`n083` `mpl` (one block / inner), and the eight seeds `s11` … `s24`. HUNT6 refuses all 23, REG155 reads 70/70 (the seeds 170/170) |
| DEF-297 | a slice local handed to a writer under a live view of what it views | FIXED at 159 (`51b6d82`) | no grid cell (grid15 writes through the pointer parameter, never through a slice) |
| DEF-298 | a by-value struct parameter's slice field handed on to a storing callee | OPEN | `n075` `cbv` (its registered shape) and `n077` `cbp` (its measured pointer twin): **accepted at HUNT6 and REG155, 70/70**, known-open |
| DEF-299 | a store through a slice field (measured since: or a pointer field) of a pointer parameter's pointee freezes the pointee, not what the field views; the pointee in an inner block | OPEN | `n069` `cps` inner (its registered shape), `n073` `cpp` inner (its measured pointer twin) and `n043` `tl` inner (by the brief's pre-map: the row names a pointer parameter's pointee, `n043` stores through a pointer local's), with the candidate seeds `q11`, `q12` and `q05`: **accepted at HUNT6 and REG155, 70/70**, known-open; in one block `n067` and `n071` are refused at both |
| DEF-300 | a direct store through a range of the array itself | FIXED at 158 (`8e33737`) | `n049` `rge`: HUNT6 refuses it, REG155 reads 70/70 |
| DEF-301 | a slice argument that is a call's result (a ternary's, a `pick`'s) is no destination | FIXED at 159 (`51b6d82`) | no grid cell (no slice argument is a call's result) |
| DEF-302 | a view taken through one name and a write through another, one of them a pointer to the same storage | FIXED at 160 (`954c21a`) | `n007` `alias`, `n009` `walias`, `n013` `calias`, `n017` `method` (the `Self->` receiver landing 160 routes): HUNT6 refuses all four, REG155 reads 70/70 |
| DEF-303 | a range's element compared one position off | FIXED at 159 (`51b6d82`) | no grid cell (no write through a range) |
| DEF-304 | a pointer into a `List` element held across an operation that grows, shrinks, reassigns, moves or drops the `List` | FIXED at 162 (`8c4f005`) | no grid cell |
| DEF-305 | a pointer with no name (a call's result) handed to a writer or used as a writing receiver, or a pointer composed with a slice | FIXED at 161 (`249eae9`) | `n021` `cresc` and `n023` `cresm` (and the candidate seeds `q19`, `q20`), each with a call result rooted at the PARAMETER (`ids(p)`): **accepted at HUNT6 and REG155, 70/70**: the fix at 161 does not reach a parameter-rooted result (the brief's reading: an incomplete fix, not a new defect) |
| DEF-306 | a spawn's lend reassigned, dropped or moved through an aliased pointer | FIXED at 163 (`1480ca8`) | no grid cell |
| DEF-307 | a pointer into a `List` element reached other than syntactically `@l[i]`, not frozen against a reallocation | OPEN | no grid cell |
| DEF-308 | a callee replacing the whole pointee, handed a named pointer, is checked against a view by the pointee's own name | FIXED at 163 (`1480ca8`) | `n015` `cwhole` (a copy of the parameter handed to a callee replacing the whole pointee): HUNT6 refuses it, REG155 reads 70/70 |
| DEF-309 | a direct whole-pointee write or move through a call-result pointer | OPEN | `n019` `cres` (and the candidate seed `q17`): **accepted at HUNT6 and REG155, 70/70**, known-open |
| DEF-310 | `destroy` through a pointer field escapes `TYPE-091` | OPEN | no grid cell |
| DEF-311 | not registered at HUNT6; landing 164 carries it with DEF-309 and DEF-310 (the compiler seat, 2026-10-28) | not registered | no grid cell: not registered at HUNT6, and landing 164 had not reached the compiler's `origin/main` at M15's last fetch (2026-10-29 00:07:42 EDT) |

## Landings 170–171 (F117, F118): six M10/M11 claim programs re-coded — recorded, not respelled (Option C's)

Landing 170 (`b122540`) and landing 171 (`224d907`) re-code six M10/M11 claim programs that `F117`/`F118` (the
compiler's `meta/NOTICES.md` at `224d907`) name. By S45/S36 a claim's expectation does not change after its
first run, and by S91/S96 the M11 re-spellings are Option C's (M11b); so the programs and their `run:0`
expectations stand, and the move is recorded here on DEF-246's model (the fuzzer's manager, `nitpick-fuzz_5`,
2026-10-30, management_7's ruling of 11:07; measured on the manager's own build `.work/l171` = `224d907`, LLVM
20.1.2; PROGRESS S109).

- **DEF-373** — the both-field `Result` literal retired; a literal writes ONE field. **Fixed at 171**
  (`224d907`): `NITPICK-TYPE-101` at a literal naming both. At `224d907` it refuses the both form in
  `m10/programs/r10_result_literal_both.npk` (and, through that program, the claims `ct0332` CONTROL:332 and
  `ty1332` TYPE:1332), `m11/programs/ty1343.npk`, `m11/programs/as0307.npk` and `m11/programs/ty1942.npk` —
  each the claim's own subject — and `m11/programs/as0195.npk`, whose both-form value is the program's own
  spelling. All keep `run:0` (their M10/M11-era answer; S45, S36); the re-derivations are Option C's (S91,
  S96), listed in PROGRESS S109.
- **DEF-367** — an owner copied through an operator handing back a place's value (a ternary, `??`, `?!`, `?|`,
  `relay`, a cast) needs `move(...)`. **Fixed at 170** (`b122540`): `NITPICK-TYPE-046`. At `224d907` it refuses
  `m11/programs/cc0059.npk:15` (`?| fallback`); the corrected spelling is `?| move(fallback)` (Option C's).
- **`cc0059.npk:16`** (`?! 9tbb32`) — `NITPICK-TYPE-007` from 169, the old `:62` trap spelling (pre-D-179). The
  corrected spelling is `?! E9` with `error:E9;` and a `failsafe (E9)` arm (D-179 / REACH-002). Option C's.

## Rule 177 as amended (rulings l.70075): `ct0184` re-coded, with a new `ct0184b` (2026-12-15)

The compiler's `meta/specs/CONTROL_REFERENCE.md` at `84f79d41` retires a claim that HUNT2 `9126350` made. By rule 177
(rulings l.69718, amended at l.70075) the claim is re-coded through its generator (`gen/m11_claims/control.py`,
`gen/m11lib.py`, `gen/m11.py`, then `python3 gen/m11.py`), never by hand in `m11/`; the original program stays; its
expectation becomes the reference's at the pin; a new row tests what the reference now says; each row names the
reference commit it quotes. This supersedes `03ca0ef`, which had ported the program to a `while` by hand and kept `run:0`.

| claim | HUNT2 `9126350` text and old expectation | `84f79d41` text and new expectation |
|---|---|---|
| `ct0184` (`m11/programs/ct0184.npk`, the `for (int32:v in c)` program, unchanged) | CONTROL_REFERENCE l.184: "a value whose type implements the prelude trait `Iterator`" is a `for` form; **`run:0`** | l.364: "A `for` over an `Iterator` is `NITPICK-TYPE-117`."; **`refuse:NITPICK-TYPE-117`** (printed at `ct0184.npk:23:5` by `84f79d41`'s `npkc`, exit 1) |
| `ct0184b` (`m11/programs/ct0184b.npk`, new) | no HUNT2 text | l.199-203, "Walking an `Iterator` (D-377)": a `while (true) decreases raw c.remaining()` walk with `func:remaining = int64(Count->:self) pure never fails`; **`run:0`** (written before its first run, S36) |
| `ty1635` (`m11/programs/ty1635.npk`, program unchanged) | TYPE l.1635 “**The five invariants hold after every operation**” (num >= 0 when whole != 0; -(2 5/8) is whole -3, num 3); `run:0` | TYPE l.1986-1991 “**The invariants hold after every operation** (D-347, landing 97) … −1 3/8 is {−1, −3, 8}”, and DECISIONS l.24906 “A same-width cast is refused, `NITPICK-TYPE-009`” (D-380); **`refuse:NITPICK-TYPE-009`** (printed at `ty1635.npk` by `84f79d41`'s `npkc`, exit 1) |
| `ty1635b` (new) | no HUNT2 text | TYPE l.1986-1991: whole -2, num -5, denom 8; 1/2 - 5/6 is {0, -1, 3}; **`run:0`** written before its first run |
| `ty1646` (`m11/programs/ty1646.npk`, program unchanged) | TYPE l.1646 “`int => frac` is the lossless entry”; `run:0` | DECISIONS l.24906 (D-380; TYPE l.2004 unchanged): the same-width non-constant cast is refused; **`refuse:NITPICK-TYPE-009`** (printed at `ty1646.npk` by `84f79d41`'s `npkc`, exit 1) |
| `ty1646c` (new) | no HUNT2 text | DECISIONS l.24904-24912: a narrower integer and a constant that fits convert with `=>`, a same-width non-constant with `=>!`; **`run:0`** |
| `ty1619`, `ty1620`, `ty1621`, `ty1622`, `ty1624`, `ty1631`, `ty1634c`, `ty1642`, `ty1643`, `ty1644`, `ty1651`, `ty1652`, `ty1652b`, `ty1654`, `ty1657`, `ty1658`, `vf0963`, `vf1138` (programs re-spelled) | each claim's own HUNT2 row; its expectation (`run:0`, `run:110` for `ty1643`, `vf0963` and `vf1138`, the `ir:` pattern of `ty1624` and `ty1658`) | unchanged: only the incidental `raw vN(K) => fracN` became `=>!` (D-380, DECISIONS l.24906/l.24912), the 32 sites of the 18 rows (37 minus the 4 of `ty1635` and the 1 of `ty1646`) |
| `vf0962`, `vf1037`, `vf1137`, `vf1245` (`m11/programs/*.sh`, `sh:0`; F-1, measured first) | each claim's own HUNT2 row; `sh:0` | measured at `84f79d41` before any change: each FAILED (script exit 3, `npkc` refused `NITPICK-TYPE-009` at `p.npk:10:30` and `:11:30` in `P_FRAC`'s two casts, so no obligation rows); then re-spelled `=>!` through `refix(..., field="sh")`, `sh:0` unchanged, 2 sites each; each AGREES at both pins |
| `bi0418c` (`m11/programs/bi0418c.npk`, program unchanged: `#wild_slice<uint8>(u, …)` over a plain `uint8->`) | BUILTIN l.418 “STRUCK by D-315 (2026-09-23)”: a slice over a plain pointer compiles; `run:0` | BUILTIN l.135 (1.6.1e landing 177c, DEF-423, D-223 amended) “a plain address doesn't enter one with no cast”, beside l.430 (D-315's strike stands); **`refuse:NITPICK-BORROW-011`** (printed at `bi0418c.npk:16:36` by `84f79d41`'s `npkc`, exit 1) |
| `bi0418d` (new) | no HUNT2 text | BUILTIN l.430 “`#wild_slice<uint8>(x.ptr =>! wild uint8->, n)`, the written cast” and l.135: a plain pointer enters through `u =>! wild uint8->`; **`run:0`** written before its first run |
| `bi0419b` (`m11/programs/bi0419b.npk`, program unchanged: `#ptr_add<uint8>(b.ptr, 3i64)`) | BUILTIN l.419 “**Legal only in `wild` context** — pointer arithmetic is the manual regime's”; `refuse` | BUILTIN l.431 strikes that sentence and names this row (“the fuzz corpus's `bi0419b`, which expected the refusal the sentence promised, is overturned by the correction”), and l.135 for the program's own refusal; **`refuse:NITPICK-BORROW-011`** (printed at `bi0419b.npk:13:25`, exit 1) |
| `bi0419c` (new) | no HUNT2 text | BUILTIN l.431 “no context rule exists or existed” (dereferenced in place, it needs no cast) and l.135: `b.ptr =>! wild uint8->` compiles outside wild context; **`run:0`** written before its first run |
| `ty1745` (`m11/programs/ty1745.npk`, program unchanged: `#ptr_add<int32>(buf.ptr, 0i64)` twice) | TYPE l.1745 the §23 buffer example; `run:0` | TYPE l.2126-2133, l.2128 `<-(#ptr_add<int32>(buf.ptr =>! wild int32->, 0i64)) = 42i32;` (“the cast is W3's (DEF-423)”), with BUILTIN l.135; **`refuse:NITPICK-BORROW-011`** (printed at `ty1745.npk:13:27`, exit 1) |
| `ty1745b` (new) | no HUNT2 text | TYPE l.2127-2132 as statements of `main`: 42 written and read back through `buf.ptr =>! wild int32->`, the checked read, `buf[1i64] = 7u8`, the checked 4-byte view; **`run:0`** written before its first run |
| `ty1203` (`m11/programs/ty1203.npk`, program unchanged: `p[raw v64(2i64)]` over a plain `int32->`) | TYPE l.1203 “**Indexing a pointer** (`p[i]`) is the i-th `T` in memory from `p`”; `run:0` | TYPE l.1495-1499 (landing 177c, DEF-425) “a plain pointer's `p[k]` and `@p[k]` are refused unless `k` is the constant 0 (`NITPICK-TYPE-106`), and a pointer of `wild` provenance keeps them”; **`refuse:NITPICK-TYPE-106`** (printed at `ty1203.npk:15:10`, exit 1) |
| `ty1203b` (new) | no HUNT2 text | TYPE l.1496-1499: a `wild` pointer (`p0 =>! wild int32->`) keeps `p[2]`, a plain pointer is indexed at the constant 0; **`run:0`** written before its first run |
| `ty1211` (`m11/programs/ty1211.npk`, program unchanged: `q[raw v64(1i64)].f` over a plain `S->`) | TYPE l.1211 “pointer to a scalar or a struct keeps its indexing”; `run:0` | TYPE l.1525 (the sentence “came out at landing 177c”) and l.1498; **`refuse:NITPICK-TYPE-106`** (printed at `ty1211.npk:18:10`, exit 1) |
| `ty1211b` (new) | no HUNT2 text | TYPE l.1496-1499: a pointer of `wild` provenance to a struct keeps its indexing, `q[1].f` is sa[1].f; **`run:0`** written before its first run |
| `ty1343` (`m11/programs/ty1343.npk`, program unchanged: two both-field `Result` literals) | TYPE l.1343 “order is free”; `run:0` (S109's, DEF-373) | TYPE l.1675-1676 (“a literal writes ONE field since DEF-373 retired the both form … so the order sentence describes the retired form”) and l.1655-1659 (“A literal naming both is `NITPICK-TYPE-101` at the literal”); **`refuse:NITPICK-TYPE-101`** (printed at `ty1343.npk:15:30`, exit 1). Rule 177 applies here by top_15's P-2 AMENDED (21:51:05) on management_169's rulings l.71497, which settled the pin's CONTROL l.537-538 (“the literal form, the only way to return a value *and* an error simultaneously”) as STALE text; the exclusion of Addendum D l.2160 lifts for this claim and `r10_result_literal_both` only |
| `ty1343b` (new) | no HUNT2 text | TYPE l.1670-1674 “**Either field may be omitted**”: a `Result` literal writes one field, `Result{ value: 3i32 }` is a success and `Result{ err: E1 }` that error; **`run:0`** written before its first run |
| `r10_result_literal_both` (`m10/programs/r10_result_literal_both.npk`, program unchanged; `m10/` item with the generator's new `pin`) and the m11 claims that take its expectation, `ct0332` (CONTROL l.332 “the literal form, the only way to return a value”) and `ty1332` (TYPE l.1332's table row `return Result{err: errCode, value: retVal};` “(literal, no desugar)”) | `run:0` at HUNT2 and at `c3bdae2` (S109's, DEF-373) | TYPE l.1655-1659 (DEF-373): “A literal naming both is `NITPICK-TYPE-101` at the literal”; **`refuse:NITPICK-TYPE-101`**, the full code (`m10_run.py` l.48; printed at `r10_result_literal_both.npk:12:27`, exit 1); `expect_base` stays `run:0`. `ct0332`'s CONTROL sentence (l.537-538 at the pin) is STALE (management_169's rulings l.71497); `ty1332`'s TYPE l.1332 row is RETIRED (TYPE l.1655-1659); both follow r10 by top_15's ruling of 21:58:11 (option A) |
| `r10b_result_literal_one_field` (new, `m10/`) | no HUNT2 text | TYPE l.1655-1659: a `Result` literal writes one field, `return Result{ err: E1 }` is that error; **`run:0`** written before its first run |
| `ty0399b`, `vf0233`, `vf0235`, `vf0860f`, `vf0860g` (programs re-spelled) | each claim's own HUNT2 row; its expectation (`run:0`; `run:94` for `vf0860f`, `vf0860g`) | unchanged: only the incidental `.ptr` crossing of `string_from_bytes` became `x.ptr =>! wild uint8->` (BUILTIN l.135, DEF-423, D-223: the count is not the header's own `.len`; the guard under test of `vf0860f`/`vf0860g` is untouched) |
| `me0394` (program re-spelled) | MEMORY l.394 “A stale handle fails”; `run:0` | unchanged: the three `if (!g.is_error \|\| g.err != StaleHandle)` guards, NITPICK-TAINT-001 at the pin (DEF-399, open: an `\|\|` operand is no error guard), are nested `if`s, “write a nested `if`” (libs-live-rules-84f79d41 l.925-927) |
| `bi0148c` (`m11/programs/bi0148c.npk`, NO CHANGE; `refuse`) | BUILTIN l.148 “**`wild`-context only** (D-187)”; `refuse` | unchanged (top_15, 21:52:58): the row passes at `84f79d41` by BUILTIN l.135 (DEF-423), which names `atomic_from_ptr` among the builtins whose pointer operand needs a written cast, not by D-187's wording (printed `NITPICK-BORROW-011` at `bi0148c.npk:10:40`, the subject's own site, `@x`); it was a KNOWN FAILURE at `2e1cb4a` (accepted there: an atomic alias over managed storage); the re-pin clears it |
| `ct0030c` (program re-spelled: the `vf` helper's `pass n => frac32` is `pass n =>! frac32`) | CONTROL l.30 “A frac (D-198) and a complex (D-199) are refused at the selector”; `refuse` | unchanged (top_15's P-4 (i), 2026-12-16 21:49:37): the plain `refuse` was satisfied at `84f79d41` by an incidental `NITPICK-TYPE-009` (`ct0030c.npk:8:48`) whether or not the selector was refused; after the re-spelling the refusal is the subject's own, **`NITPICK-TYPE-052` at `ct0030c.npk:12:5`** (`pick (f)`), at both pins (`2e1cb4a` printed the same code at the same site before the change) |
| `ty1633` (program re-spelled) | TYPE l.1633 “no `%`”; `refuse` | unchanged (P-4 (i)): the incidental `raw v32(1i32) => frac32` is spelled `=>!` (D-380's road, DECISIONS l.24906, l.24912, through `refix`/`_bang_frac`); the refusal is the subject's own, **`NITPICK-TYPE-052` at `ty1633.npk:12:18`** (`a % a`), at both pins (the incidental TYPE-009 was at 11:32) |
| `ty1634` (program re-spelled) | TYPE l.1634 “bitwise. Same-width only.”; `refuse` | unchanged (P-4 (i)): the incidental `raw v32(1i32) => frac32` is spelled `=>!` (D-380's road, DECISIONS l.24906, l.24912, through `refix`/`_bang_frac`); **`NITPICK-TYPE-008` at `ty1634.npk:12:18`** (bitwise on a frac32), at both pins (the incidental TYPE-009 was at 11:32) |
| `ty1634b` (program re-spelled: `raw v32(1i32)` and `raw v64(1i64)`, two sites) | TYPE l.1634 “bitwise. Same-width only.”; `refuse` | unchanged (P-4 (i)): the two incidental `raw vN(K) => fracN` are spelled `=>!`; **`NITPICK-TYPE-008` at `ty1634b.npk:15:18`** (`frac32 + frac64`), at both pins (the incidental TYPE-009s were at 12:32 and 13:32) |
| `ty1647` (program re-spelled) | TYPE l.1647 “No `pick` selectors”; `refuse` | unchanged (P-4 (i)): the incidental `raw v32(1i32) => frac32` is spelled `=>!` (D-380's road, DECISIONS l.24906, l.24912, through `refix`/`_bang_frac`); **`NITPICK-TYPE-052` at `ty1647.npk:13:5`** (`pick` on a frac), at both pins (the incidental TYPE-009 was at 11:30) |
| `ty1649` (program re-spelled) | TYPE l.1649 “**Members `.whole` / `.num` / `.denom`** are read-only component views”; `refuse` | unchanged (P-4 (i)): the incidental `raw v32(1i32) => frac32` is spelled `=>!` (D-380's road, DECISIONS l.24906, l.24912, through `refix`/`_bang_frac`); **`NITPICK-TYPE-024` at `ty1649.npk:12:5`** (`a.num = 2i32;`), at both pins (the incidental TYPE-009 was at 11:32) |
| `ty1651b` (program re-spelled: line 11's `raw v32(1i32)` only) | TYPE l.1651 “**Casts**: widths widen `=>`, narrow `=>!`”; `refuse` | unchanged (P-4 (i)): the incidental cast on line 11 is spelled `=>!`; the subject, `frac8:n = a => frac8;`, keeps its `=>`; the refusal is the subject's own, **`NITPICK-TYPE-009` at `ty1651b.npk:12:17`**, at both pins (`2e1cb4a` held that one TYPE-009 alone; `84f79d41` had added the incidental one at 11:32) |
| `ty1653` (program re-spelled: `raw v32(1i32)` only) | TYPE l.1653 “implied a checked conversion,”; `refuse` | unchanged (P-4 (i)): the incidental cast is spelled `=>!`; the subject, the trailing `=> flt64`, keeps its `=>`; the refusal is the subject's own, **`NITPICK-TYPE-009` at `ty1653.npk:11:63`** at both pins (column 62 before the change: the re-spelling added one character earlier on the same line; `84f79d41` had added the incidental one at 11:31) |
| the 21 BOTH-REFUSED-DIFF rows left as they were: `r07_value_without_check_refused` (`m10/`), `as0187`, `as0188`, `as0189`, `as0195`, `as0307`, `as0437`, `as0594`, `cc0059`, `ct0109b`, `me0068`, `me0068b`, `ty0097`, `ty1439`, `ty1754`, `ty1942`, `ty2013`, `vf0231`, `vf0519`, `vf0519b`, `vf0519c` (no change) | each row's own text and expectation | expectations unchanged. Run at `84f79d41`: the 14 plain-`refuse` or code-holding rows AGREE (`r07`, `as0187`, `as0188`, `as0189`, `as0594`, `ct0109b`, `me0068`, `me0068b`, `ty0097`, `ty2013`, `vf0231`, `vf0519`, `vf0519b`, `vf0519c`); the 7 `as0195`, `as0307`, `as0437`, `cc0059`, `ty1439`, `ty1754`, `ty1942` DISAGREE as `refused` (they expect `run:0` or `compile`), and DISAGREE the same way at `2e1cb4a` (npkc 1 at both pins), so none of them is made by the re-pin. `as0195`, `as0307`, `cc0059` and `ty1942` are S109's and stay as Addendum D left them. `as0437`, `ty1439`, `ty1754` are already failing at `2e1cb4a`, out of rule 177's scope (no code named) |
| `ty1439` (`m11/programs/ty1439.npk`, program unchanged: `alloc(64i64) => arena<int64>->`) | TYPE l.1439 "```llvm" (HUNT2): an arena is allocated with `alloc(N)` and a cast; `compile` | TYPE l.1780-1785 at `84f79d41`: "arena<T> is made by arena_make(cap)" (§12.2), so the HUNT2 claim is RETIRED; **`refuse:NITPICK-TYPE-009`**, measured at `84f79d41` (census, `fz_moved.tsv`); no reference line names the code (printed at the cast, `ty1439.npk:9:37`, beside TYPE-097 at 9:29, the wild-provenance crossing); SUBJECT re-code, `top_15`'s ruling (2026-12-16 23:2x, `t15_rulings54.txt`, "The three readings") |
| `ty1439b` (new) | no HUNT2 text | TYPE l.1780-1785: `arena<int64>:a = arena_make(4i64);`, `discard(a);`, `exit 0i32;`; **`compile`** (written before its first run) |
| `ty1754` (`m11/programs/ty1754.npk`, program unchanged: `uint8->:p = b.ptr;`, then `p[raw v64(5i64)]`) | TYPE l.1754 "`buffer_new(n)` — `int64 → buffer`, **never fails**" (HUNT2): n zeroed bytes, len == cap == n, and `.ptr` is a `uint8->`; `run:0` | TYPE l.2144-2145 at `84f79d41`: `.ptr` is "of WILD provenance ... enters a plain binding only as `b.ptr =>! uint8->`" (D-361), so the claim is CHANGED; **`refuse:NITPICK-TYPE-106`**, measured at `84f79d41` (census); printed at `ty1754.npk:14:18` (the subject's `uint8->:p = b.ptr;`) and again at `ty1754.npk:15:10` (`p[...]`, MEMORY l.92: a plain pointer has one element); SUBJECT re-code, `top_15`'s ruling (2026-12-16 23:2x, `t15_rulings54.txt`, "The three readings") |
| `ty1754b` (new) | no HUNT2 text | TYPE l.2144-2145: len == cap == 16, `uint8->:p = b.ptr =>! uint8->;`, `discard(p)`; the zero byte is read through the header's own checked `b.ptr[5i64]` (TYPE l.2130, DEF-425), the plain `p` never indexed; **`run:0`** (written before its first run) |
| `as0437` (`m11/programs/as0437.npk`, program re-spelled: `wild int8->:w = p =>! wild int8->;`) | AST l.437 "**A cast target carries a memory qualifier** — `p => wild int8->`"; `compile` | unchanged (INCIDENTAL, through `refix`): MEMORY l.168 (landing 177c, DEF-423, D-223 amended) a pointer not of `wild` provenance enters a `wild` slot only through `v =>! wild T->`, so the plain `=>` was `NITPICK-BORROW-011` at `84f79d41` (13:23); AST l.470's example `p => wild int8->` is STALE text, confirmed by the compiler manager (`management_171`, rulings l.71699, fixed in the compiler's 177d2v2 record commit; libs changes no spec text); the subject, the qualifier on the cast target, is unchanged and the program compiles (rc 0 at both pins); `top_15`'s ruling (2026-12-16 23:2x, `t15_rulings54.txt`, "The three readings") |

The old claim's text (`for iterates a value whose type implements Iterator`) and its old `run:0` are kept in
`ct0184`'s own header (`// was: run:0 at HUNT2 9126350`) and in this table, not erased.

- **KNOWN FAILURE at fuzz's current pin `2e1cb4a`: the row `ct0184`, expectation `refuse:NITPICK-TYPE-117`.**
  `2e1cb4a` predates D-377 and still accepts a `for` over an `Iterator` (npkc 0, exit 0 at -O0 and -O2), so the row
  fails there as `accepted`. It stays known until fuzz re-pins to `84f79d41`, which happens only after all 35 claim rows
  that `84f79d41` NEWLY REFUSES are re-coded under rule 177. Every fuzz run at `2e1cb4a` counts `ct0184` as known, not
  as a new failure (nitpick-libs_48's relay of management's ruling, 2026-12-15). `ct0184b` passes at both pins.
- **KNOWN FAILURE at fuzz's current pin `2e1cb4a`: the rows `ty1635` and `ty1646`, expectation `refuse:NITPICK-TYPE-009`.**
  `2e1cb4a` predates D-380 and accepts both programs (npkc 0; `ty1635` exits 10, `ty1646` exits 0, at -O0 and -O2), so
  the rows fail there as `accepted`. They stay known until fuzz re-pins to `84f79d41`, as `ct0184`. `ty1635b` and
  `ty1646c` pass at both pins, and so do the 18 re-spelled rows and the 4 `sh` rows.
- **KNOWN FAILURE at fuzz's current pin `2e1cb4a`: the rows `bi0418c`, `bi0419b`, `ty1745` (`refuse:NITPICK-BORROW-011`),
  `ty1203`, `ty1211` (`refuse:NITPICK-TYPE-106`), `ty1343`, `ct0332`, `ty1332` and the m10 item
  `r10_result_literal_both` (`refuse:NITPICK-TYPE-101`), and `bi0148c` (`refuse`).** `2e1cb4a` predates 177c, DEF-373 and
  DEF-423 and accepts the programs of all ten rows (npkc 0, exit 0 at -O0 and -O2), so the rows fail there as
  `accepted`. They stay
  known until fuzz re-pins to `84f79d41`, as `ct0184`. `bi0418d`, `bi0419c`, `ty1745b`, `ty1203b`, `ty1211b`, `ty1343b`
  and `r10b_result_literal_one_field` pass at both pins, and so do the 6 re-spelled rows.
- **Already failing at fuzz's current pin `2e1cb4a`, out of rule 177's scope (no code named): the rows `as0437`
  (`compile`), `ty1754` (`run:0`) and `ty1439` (`compile`).** Each is refused at `2e1cb4a` (npkc 1) and at
  `84f79d41`, so they disagree as `refused` at both pins and the re-pin changes nothing for them; the codes they print
  differ between the pins and are not compared. `as0195`, `as0307`, `cc0059` and `ty1942` (`run:0`) do the same and
  are S109's (S109 keeps their `run:0`; Addendum D l.2160 leaves them out of rule 177).
- **Resolved at `84f79d41` by S114 (the older bullet above is as it was written): `as0437`, `ty1439` and `ty1754`.**
  `as0437` is re-spelled `p =>! wild int8->` and agrees (`compile`); `ty1439` and `ty1754` are re-coded as a RETIRED and a
  CHANGED claim (`refuse:NITPICK-TYPE-009`, `refuse:NITPICK-TYPE-106`) with new rows `ty1439b` and `ty1754b` that agree.
  A retired claim is not a known failure. At `2e1cb4a`, for the record only, `ty1754` disagrees as `other_code` (it
  prints TYPE-097 at 14:18, where `84f79d41` prints TYPE-106) and `ty1439`, `ty1439b`, `ty1754b` and `as0437` agree; that
  is the pin's difference, not a known failure of fuzz's pin.

## Other known defects, for deduplication only (not in `known/`)

- **DEF-95** — a literal-step `till`/`loop` demanded a spurious `(BadStep)` arm.
  Fixed at `dfbaf1a`.
- **DEF-96** — `main` must be exactly `int32(cstring[]:argv)` (`TYPE-083`).
  Checked from `d156c4f`.
- **DEF-97** — a generic struct instance used only inside a generic function
  had its type definition emitted after its first use. `npkc` exited 0 and
  `llc` refused with *"Cannot allocate unsized type"*. Fixed at `f758995`.
- **DEF-98** — a block string closed at the first `""` instead of `"""`
  (`PARSE-003`). Fixed at `395308f`.
- **DEF-100, DEF-101** — documentation defects in the compiler's references.
- **DEF-116** — an impl may declare `move` on a parameter its trait lends, or
  lend one its trait moves, and a call through the trait frees twice or leaks.
  Refused `TYPE-014` from 1.6.1 step 0c, which is AFTER HUNT2 `9126350`: HUNT2
  still has it. Its twin DEF-117 (a refused argument cascading into `TYPE-022`
  at a generic call) is a diagnostic. Workbench id O-N28.
- **DEF-103** — a keyword accepted as a declared function or type name, and
  then uncallable. Refused `PARSE-001` from 1.6.0 step 3g.
- **DEF-23 / O-N19** — `TYPE-046` not asked of an unsubstituted `T`. Fixed by
  the compiler's D-264 before `c3bdae2`: a generic copy of an owning element is
  refused there. The grid should see it refused, which makes it a control.
- **Keywords that read like names:** `pid`, `tid`, `fd`, `uid`, `gid`,
  `decreases`, `unbounded`, `sealed`, `hidden`. A binding or module named after
  one is refused at its declaration. That is not a defect.

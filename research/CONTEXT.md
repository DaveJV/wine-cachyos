# Wine #59333: research context

As of 2026-12-01. This document records public engineering evidence and a
proposed sequence of work. It is not a claim that a fix has been built or tested.

## Problem and compatibility target

The reported VNyan issue concerns Wine returning a stack pointer outside the
expected application stack when a thread is suspended during a system call
transition. The Unity garbage collector can then retain memory that would
otherwise be collected. A separate February 20 report describes comparable
long-session memory growth in Warudo. These are reporter observations, not
our reproductions, and do not establish that all Unity leaks share this cause.

- [Original report #59333](https://bugs.winehq.org/show_bug.cgi?id=59333)
- [Archived original-report listing](https://list.winehq.org/hyperkitty/list/wine-bugs%40list.winehq.org/2026/2/?count=50&page=20)
- [Warudo report, February 20](https://list.winehq.org/hyperkitty/list/wine-bugs%40list.winehq.org/message/VSSX2ZJNZ4J6DENYDWURZH7GDORVAZ5N/)

Microsoft documents that GetThreadContext requires a suspended target thread
for valid results, and that SetThreadContext on a running target has
unpredictable results. Compare equivalent legal usage on native Windows;
do not assume that every internal implementation detail must match.

- [GetThreadContext](https://learn.microsoft.com/en-us/windows/win32/api/processthreadsapi/nf-processthreadsapi-getthreadcontext)
- [SetThreadContext](https://learn.microsoft.com/en-us/windows/win32/api/processthreadsapi/nf-processthreadsapi-setthreadcontext)
- [Thread API reference](https://learn.microsoft.com/en-us/windows/win32/api/_processthreadsapi/)

## Prior work: compare before designing

1. Hoshino Lina's earlier MR !10232 proposed correcting stack reporting on
   the normal system call return path and included regression coverage.
   This narrower proposal is important under our minimal-change constraint.
   [Archived v10 proposal](https://list.winehq.org/hyperkitty/list/wine-gitlab%40list.winehq.org/message/FEQZ4P6HZUO5A4WJY4AOWUN6WHXEUK4U/).
2. Hoshino's later MR !10419 covers a broader thread suspension issue.
   [Archived v10 series](https://list.winehq.org/hyperkitty/list/wine-gitlab%40list.winehq.org/thread/73IA4D6EQEQH3HPVQ2H46RICGKOJYBKO/).
   Its downstream integration is a historical experiment, not the presumed
   architecture for our contribution.
3. The August 26-28 upstream discussion in MR !11744 records Jacek Caban's
   alternative design and Paul Gofman's agreement with its direction.
   Caban posted an x86-64 draft on August 27 and mentioned updating it on
   August 28. Review the latest available revision before duplicating work.
   [Archived discussion](https://list.winehq.org/hyperkitty/list/wine-gitlab%40list.winehq.org/thread/LUJCUPBQDGIQSWTPIWEVZWYKYHD75MYD/).
   The actual x86-64 draft and its current status were not independently
   retrieved in this pass. Do not mistake a discussion for a merged fix.

## Revision ledger

| Revision | Role |
|---|---|
| 1306c2d4a5aa388ed842026eece2e9aa6661010a | Wine revision before the November downstream integration |
| 052f696e9e89af512659c94120c7f5faa51389e0 | Wine revision integrated by Proton-CachyOS on November 12 |
| f8194bc57961824ac6496281e48f0fd56b094da8 | Proton-CachyOS submodule integration commit |
| a8e6a4f387d86d9f2c228d2312df2994b62e8dc1 | Historical research baseline containing the later series |
| 5e6b28f212758b3bdf07308f81b33b09bc20cc0e | Wine-CachyOS dev head returned by GitHub on December 1, 09:17 UTC commit date |
| 79a560add57f30c378569741265b23231d33c0cd | Another downstream Wine revision referenced by Proton commit 8ad9f9f7 |

Sources:
- [November integration](https://github.com/CachyOS/proton-cachyos/commit/f8194bc57961824ac6496281e48f0fd56b094da8)
- [Historical research revision](https://github.com/CachyOS/wine-cachyos/commit/a8e6a4f387d86d9f2c228d2312df2994b62e8dc1)
- [December development revision](https://github.com/CachyOS/wine-cachyos/commit/5e6b28f212758b3bdf07308f81b33b09bc20cc0e)
- [Later Proton submodule update](https://github.com/CachyOS/proton-cachyos/commit/8ad9f9f7f3dd76d823ccc6390760ae5ff1f4523b)

Previous source reads show that the historical patch series is absent from
the December development revisions. This does not by itself prove that the
original problem is fixed, or establish why the series was removed.
Reconfirm current upstream status before any implementation. A GitHub
commit-message search for "thread stops inside" returned no upstream
matches; that is not sufficient evidence of absence.

## Reuse existing tests

The earlier test commit
[22e4b35153](https://github.com/CachyOS/wine-cachyos/commit/22e4b3515350aa14ba319b1f1961db239818f72c)
adds coverage in dlls/ntdll/tests/threadctx.c and registers it in
dlls/ntdll/tests/Makefile.in. Its stated purpose is to detect invalid
context reporting and verify thread context API behavior during concurrent
operations. Inspect the existing tests on the chosen base before adding
new infrastructure. Also review the regression tests associated with the
narrower MR !10232. Preserve Wine conventions and authorship.

## Minimal next steps and gates

1. Resolve current upstream status and select an affected baseline and a
   current comparison revision. If the bug is already fixed, verify that
   solution rather than creating a competing implementation.
2. Run the relevant existing regression test on native Windows and Wine.
   Record exact versions, configuration, commands, outcomes and any skipped
   tests. Start with the original observable failure, not unrelated issues.
3. If existing coverage is inadequate, extend it narrowly. Demonstrate a
   meaningful failure on an affected revision before implementing a fix.
4. Compare the narrower and broader proposals with the upstream alternative.
   Prefer the smallest correction that reproduces Windows behavior and
   passes relevant existing tests.
5. Review independently, address reproducible findings, and validate
   compatibility and performance on the changed paths. Stop when scoped
   acceptance criteria are met; do not pursue hypothetical completeness.

WSL2 is a candidate development environment, not a verified test platform
for this project yet. Check the actual local toolchain and test availability.
Use native Linux confirmation for material platform-dependent conclusions.

## Outstanding / not verified

- Direct Bugzilla and GitLab pages returned access restrictions. Public
  mailing-list archives were available, but full current review status is
  not established.
- No new Wine build, Windows reference run, regression run or benchmark
  was performed in this context-gathering pass.
- No choice of implementation architecture is final.
- No upstream submission or changes to an existing PR are authorized by
  this research document.

## Research cycle 2: narrow proposal and reference baseline (2026-12-01)

### New evidence

- The original report describes a garbage collector receiving an application
  thread's stack pointer outside its expected range. This is the primary
  observable failure to reproduce; the reported memory retention is a
  downstream symptom.
  Source: https://list.winehq.org/hyperkitty/list/wine-bugs%40list.winehq.org/2026/5/?count=100&page=11&view=threads
- MR !10232 v9 changes when the normal syscall return switches back to
  the application stack. The relevant source diff is five additions and
  four deletions in one file, apart from its supporting test and CI changes.
  It is a useful narrow comparison, not evidence that the original bug
  is fully resolved.
  Source: https://list.winehq.org/hyperkitty/list/wine-gitlab%40list.winehq.org/thread/IRY7C24GSSCMUL7FLH522H3YRPRCP2QX/
- Hoshino's MR !10419 v8 explicitly reports that its newer thread-context
  test checks the instruction pointer as well as the stack pointer, and
  that the earlier proposal fails that stricter test. This is the author's
  reported result, not a new execution by this project. Consequently,
  minimality must be judged against observed Windows behavior, rather
  than patch size alone.
  Source: https://list.winehq.org/hyperkitty/list/wine-gitlab%40list.winehq.org/thread/UJUPHYTKVHHUQXNYWJ45N4367H5TAOFD/
- Caban's August 28 message confirms that the x86-64 draft was updated.
  The associated MR !11744 is ARM64 work; its approval is not evidence
  of x86-64 acceptance or resolution of #59333.
  Sources:
  https://list.winehq.org/hyperkitty/list/wine-gitlab%40list.winehq.org/thread/LUJCUPBQDGIQSWTPIWEVZWYKYHD75MYD/?sort=date
  https://list.winehq.org/hyperkitty/list/wine-gitlab%40list.winehq.org/message/JXM63THAL3FJHEYC3V5ACBZPSAUZA37T/
  https://list.winehq.org/hyperkitty/list/wine-gitlab%40list.winehq.org/2026/8/?count=200&page=1&view=threads

### Pinned upstream references

| Revision | Role |
|---|---|
| 6a4bd25bb98dd0a840bef4a5ee8e8f4e07f3a987 | Wine 11.23 release tag (Nov 27) |
| 26df2000ed4abeb6cf71479385b8e0ff0b9c255c | Upstream master returned on Dec 1 |

Verified through the GitHub Wine mirror:
https://github.com/wine-mirror/wine/commit/6a4bd25bb98dd0a840bef4a5ee8e8f4e07f3a987
https://github.com/wine-mirror/wine/commit/26df2000ed4abeb6cf71479385b8e0ff0b9c255c

The release tag's ntdll test manifest lists exception.c, thread.c and
threadpool.c, but not threadctx.c. The historical downstream threadctx.c
at 22e4b35153 contains test_context_sp and is 247 lines. Its blob is
10bc982000da7da66a9dc1460c78d51e0d2fb862. Reuse and review its assertions
before considering new test infrastructure. Absence of that filename
upstream does not rule out equivalent coverage elsewhere.

Sources:
https://github.com/wine-mirror/wine/blob/wine-11.23/dlls/ntdll/tests/Makefile.in
https://github.com/CachyOS/wine-cachyos/blob/22e4b3515350aa14ba319b1f1961db239818f72c/dlls/ntdll/tests/threadctx.c

### Decision and next gate

Keep the existing historical research branch unchanged at the source level.
First determine whether the original application-visible failure persists
on current upstream and current downstream. Reuse the historical test
where feasible, compare with native Windows, and retain only assertions
supported by the Windows reference. Record failure counts, repetitions,
test skips and environmental limitations. If upstream already passes,
investigate the existing resolution rather than producing a competing fix.
Do not build a separate testing framework or introduce a broader redesign
unless the minimum reproducer demonstrates a concrete need.

Current status: research only. No build or runtime test was executed in
this cycle. Current x86-64 upstream proposal status and an actual failing
baseline remain unverified. No source patch is justified yet.

## Research cycle 3: newer upstream candidate (2026-12-01)

The Wine mailing-list archive publishes revision 3 of Jacek Caban's MR !11808, a nine-patch proposal addressing x86-64 thread-context compatibility. The archived series explicitly references bug 59333. This is a direct candidate for evaluation, not proof of a merged or validated solution.

Sources:
- https://gitlab.winehq.org/wine/wine/-/merge_requests/11808
- https://list.winehq.org/hyperkitty/list/wine-gitlab%40list.winehq.org/thread/PZSNHC4K3XGY6AH4EPJCMV7CWXXL2YVM/

Decision: evaluate the latest existing proposal against the same Windows reference and affected Wine baseline before developing an independent replacement. Prefer a smaller correction only if demonstrated coverage and compatibility justify it. Coordinate with existing contributors rather than claim a superseding fix before testing. Preserve their attribution.

No build or runtime result obtained in this cycle. Desktop unavailable at the time of the check. The current merge status and runtime effectiveness of !11808 remain unverified. No source modification or public announcement is justified by this finding alone.

## Research cycle 4: baseline evidence and execution handoff (2026-12-01)

### Historical comparison from the original report

An archived copy of bug 59333 identifies Proton 8-5 as an apparently working version and GE-Proton 10-15 as exhibiting the memory-retention problem. These are the reporter's observations, not an independently controlled comparison; the builds differ in numerous ways. Use the comparison as historical context, not as a proven first-bad revision or a claim about current Wine.

Source: https://list.winehq.org/hyperkitty/list/wine-bugs%40list.winehq.org/latest?page=195

### Upstream status recheck

The public archive still exposes MR !11808 v3. Direct GitLab access returned Access Denied, and direct Bugzilla access returned a browser challenge. A search of wine-mirror/wine for three proposal-related commit titles returned no matches. These negative searches do not establish whether the proposal has merged under different commit messages or whether another correction exists. Current resolution and review status remain unverified.

Sources:
- https://list.winehq.org/hyperkitty/list/wine-gitlab%40list.winehq.org/thread/PZSNHC4K3XGY6AH4EPJCMV7CWXXL2YVM/
- https://gitlab.winehq.org/wine/wine/-/merge_requests/11808
- https://bugs.winehq.org/show_bug.cgi?id=59333

### First execution cycle: minimum viable evidence

Wine's existing conformance-testing workflow supports building Windows test executables and comparing their results on Windows and Wine. Reuse it, with the build targets appropriate to the pinned revision, rather than creating a separate test framework.

Reference: https://www.codeweavers.com/blog/aeikum/2019/1/17/working-on-wine-part-5-fixing-wine

Order of work:
1. Record WSL2 kernel, distribution, compiler and build configuration; verify the environment can build and execute a basic Wine conformance test.
2. Select and review the existing historical thread-context test. Build one reference test executable and run it on native Windows. Preserve its identity and complete test output.
3. Run the same test on current Wine and the selected historical baseline under equivalent test conditions. Repeat runs sufficiently to distinguish a reproducible failure from a skip or intermittent result.
4. Only if a Windows-observable mismatch is established, evaluate the newest available upstream proposal on a compatible base, then reassess whether any additional correction is needed.
5. Extend the existing tests only where concrete missing coverage prevents a parity decision. Do not add new infrastructure merely to exercise the available coding budget.

For each run record revision, executable identity, platform, command, repetitions, failures, skips, and raw log location. A result on WSL2 is not a substitute for native Linux validation when platform-dependent differences matter.

### Status and stop condition

Desktop Commander reported every registered machine offline during this cycle. No Wine build or runtime tests were executed. The research material is sufficient for the initial test cycle; further duplicate searches or theoretical reviews should not take priority over obtaining a runnable environment. No source changes made.


## Research cycle 5: downstream mitigation adopted (2026-12-01)

CachyOS has adopted an interim mitigation for Wine bug 59333. The maintainer stated in Discord that a patch from Etaash's Proton 10 tree was selected pending upstream work. The pinned public commits independently confirm the integration.

- Wine-CachyOS: https://github.com/CachyOS/wine-cachyos/commit/79a560add57f30c378569741265b23231d33c0cd
- Proton-CachyOS submodule update: https://github.com/CachyOS/proton-cachyos/commit/8ad9f9f7f3dd76d823ccc6390760ae5ff1f4523b
- Cherry-pick origin recorded in commit message: ed6cd4bb36afc0c19a51a73a4c192bb7baf0f868.
- Parent baseline: 5e6b28f212758b3bdf07308f81b33b09bc20cc0e.

The comparison shows exactly one commit changing signal_x86_64.c, with five additions and four deletions. Its substantive changes match the archived MR !10232 v9 diff: switch to the saved user stack earlier in the ordinary syscall return and defer switching to the internal return frame until paths that require it.

Source: https://list.winehq.org/hyperkitty/list/wine-gitlab%40list.winehq.org/thread/IRY7C24GSSCMUL7FLH522H3YRPRCP2QX/

The superseding MR !10419 v8 description explicitly states that its stricter threadctx test, which additionally checks the instruction pointer, fails with !10232. This is the author's historical finding, not an independently executed result on the new CachyOS build. The narrower patch cannot yet be classified as a complete Windows-parity correction. No real application has been established to exhibit a residual failure on the new build.

Source: https://list.winehq.org/hyperkitty/list/wine-gitlab%40list.winehq.org/thread/UJUPHYTKVHHUQXNYWJ45N4367H5TAOFD/

The archived !11808 v3 remains a relevant candidate and explicitly references bug 59333. Its current merge status and runtime correctness remain unverified.

Revised decision gate: compare the new pinned downstream mitigation, its immediate parent, the existing historical threadctx test on native Windows, and an appropriate build of the latest upstream proposal. Separate stack-pointer failures from instruction-pointer failures. Reuse the existing test suite and establish actual residual failures before modifying code. If existing upstream work provides parity, contribute validation rather than duplicate the implementation.

No code changes or runtime tests were performed. All registered Desktop Commander machines were offline. No additional public message was sent.

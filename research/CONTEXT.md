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

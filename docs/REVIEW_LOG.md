# Review log

## 2026-12-22 — Daily fixed-source review

- The December 22 review covered 87 records from 54 repositories at [PR #2 commit `b044a33e809127ed96ffa2ae21327f393a1f7d15`](https://github.com/coolbat/awesome-dsh-plugins/commit/b044a33e809127ed96ffa2ae21327f393a1f7d15). Compared with [the prior review](https://github.com/coolbat/awesome-dsh-plugins/commit/1526f1014b8ab8627712756c36ef06e7c2496ed4), 41 keys entered the ready ledger and 46 existing keys changed source commit. The 10,217 unchanged pairs retain their dispositions and review dates.
- The queue has 12,031 records, including 1,650 already listed, 10,304 ready for review and 77 held during discovery. All 10,304 ready records have decisions. Pending 0.
- The 87 decisions include six reviewed, ten held, 46 source conflicts, 17 duplicate or superseded records, four non-plugins, three examples or fixtures and one unavailable project. No new exclusions or structural rejections.
- The proposed catalog has 6,309 entries, with 1,792 reviewed, 4,512 held and five excluded.
- [Incremental discovery](https://github.com/coolbat/awesome-dsh-plugins/actions/runs/50905999283) ran five queries and observed 60 repositories and 47 manifests. Responses for stablyai/orca, beijingwahw/dsh-proactive and ice5kysl/dsh-insights exceeded 5,000,000 bytes. PR #2 reflects the partial results from 2026-12-21 21:42 UTC. The last complete watermark remains 2026-11-22 11:58 UTC.
- Node v22.23.1 passed `npm run check` with 125 repository tests, the complete-ledger check, `git diff --check` and `NEXT_PUBLIC_SITE_URL=https://dshplugin.net npm run build`. The local export contains 63,156 files, including 50,472 text files under bilingual plugin detail routes. The previous Pages preview enforced a 20,000-file limit.
- [Daily report](../reports/review/2026-12-22.md) and [source evidence](../reports/review/2026-12-22.json). No candidate package, plugin, hook, test, installer, binary, browser, server, Python environment, MCP server, native helper or candidate subprocess was installed or executed. Static review does not prove runtime safety or compatibility.

## 2026-12-21 — Daily fixed-source review and weekly reconciliation

- The December 21 review compared [PR #2 at `8ae7aafcad74c5ed7216c1d2fa27304394fe3339`](https://github.com/coolbat/awesome-dsh-plugins/commit/8ae7aafcad74c5ed7216c1d2fa27304394fe3339) with the December 20 review at `08079294ca3551c444fe25cbdc3195c75c563535`. Across 106 repositories, 101 keys entered the ready ledger and 90 existing keys changed source commit. We retained 10,072 decisions and review dates for unchanged pairs.
- The queue has 11,990 records. Of these, 1,650 were already listed, 10,263 were ready for review and 77 were held during discovery. All 10,263 ready records have a disposition. Pending 0.
- Of 191 decisions, 20 were reviewed, 36 held, 73 duplicate or superseded, 35 source conflicts, 22 examples or templates and five non-plugins. No new records were unavailable, structurally rejected or added as excluded.
- The proposed catalog contains 6,293 entries, with 1,786 reviewed, 4,502 held and five excluded.
- [Discovery](https://github.com/coolbat/awesome-dsh-plugins/actions/runs/50689004293) ran five queries and observed 60 repositories and 64 bundle manifests. The responses for `2BingLing/dsh-market` and `stablyai/orca` exceeded the 5,000,000-byte limit. PR #2 reflects the latest attempt at 2026-12-20 22:32 UTC. All 17 runs in the prior seven days ended in failure. Coverage remains partial and the last successful watermark is 2026-11-22 11:58 UTC.
- Local checks passed on Node v22.23.1, including 125 repository tests, candidate and catalog validation, the complete ledger, both generated READMEs, whitespace checks and the production build with `NEXT_PUBLIC_SITE_URL=https://dshplugin.net`. The export contains 62,996 files. The previous Cloudflare Pages preview enforced a 20,000-file limit.
- [Daily report](../reports/review/2026-12-21.md) and [weekly comparison](../reports/review/2026-12-21-weekly.json). No candidate package, hook, plugin, test, installer, binary, browser, server, Python environment, MCP server, native helper or candidate subprocess was installed or executed. Static review does not establish runtime safety or compatibility.

## 2026-12-20 — Daily fixed-source review

- The December 20 review covered 145 records from 83 repositories at [PR #2 commit `0463aa20f6f1904470855f44a5f255e824a6b2e5`](https://github.com/coolbat/awesome-dsh-plugins/commit/0463aa20f6f1904470855f44a5f255e824a6b2e5). Of these, 98 keys entered the ready ledger and 47 keys changed source commit. All 10,017 unchanged key and commit pairs retain their decisions and review dates.
- The queue contains 11,888 candidates, comprising 1,650 already listed, 10,162 ready for review and 76 held at discovery. Every ready record has a disposition. Pending 0.
- The 145 decisions include 18 reviewed, 30 held, 65 duplicates or superseded records, 25 source conflicts, six examples or templates and one non-plugin package. No new source was unavailable, structurally rejected or added as excluded.
- The review branch now contains 6,237 catalog entries, with 1,766 reviewed, 4,466 held and five excluded. The previous 6,189 catalog entries are unchanged.
- [Incremental discovery](https://github.com/coolbat/awesome-dsh-plugins/actions/runs/50546748317) covered five queries, 60 repositories and 52 manifests. Responses from 2BingLing/dsh-market and stablyai/orca exceeded 5,000,000 bytes. Valid results were retained. Coverage remains incomplete and the last successful watermark is 2026-11-22T11:58:10.872Z.
- Local validation passed on Node v22.23.1 with `npm run check` (125 repository tests), `node scripts/validate-review-ledger.mjs --require-complete`, `git diff --check` and `NEXT_PUBLIC_SITE_URL=https://dshplugin.net npm run build`. The export contains 62,436 files, including 49,933 text files with the .txt extension. The prior Cloudflare preview enforced a 20,000-file limit.
- The existing production site matched all 1,709 main records. [Daily evidence and release requirements](../reports/review/2026-12-20.md) cover the preview and production checks.

## 2026-12-19 — Daily fixed-source review

- Reviewed 211 fixed-source records across 88 repositories at PR #2 commit `6707c55827bf2ce7aacd22e015c83873a916e221`. The delta contains 111 new keys and 100 changed commits. All 9,853 exact matches retain their previous decisions and review dates. Pending 0.
- New decisions include 22 reviewed, 27 held, 115 duplicate or superseded, 25 source conflicts, 18 examples or fixtures, three non-plugin packages and one unavailable source. No new structural rejection or catalog exclusion was recorded.
- The review branch contains 6,189 entries (1,748 reviewed, 4,436 held and five excluded). The 6,140 previous entries retain their IDs, pinned commits and statuses. Only the repository names of OpenFileBot and DSH UX changed.
- [Incremental discovery](https://github.com/coolbat/awesome-dsh-plugins/actions/runs/50405301478) covered five queries, 60 repositories and 113 manifests. The stablyai/orca response exceeded 5,000,000 bytes and Yanghaopor/COCOWORK did not resolve to a full default-branch commit. Valid results were retained. Coverage is incomplete and the last successful watermark remains 2026-11-22T11:58:10.872Z.
- Node v22.23.1 passed `npm run check` (125 repository tests), `node scripts/validate-review-ledger.mjs --require-complete`, `git diff --check` and `NEXT_PUBLIC_SITE_URL=https://dshplugin.net npm run build`. The export contains 61,956 files totaling 908,854,629 bytes. The candidate JSON matches PR #2 after parsing.
- Cloudflare read access returned HTTP 401. The existing main site matched its 1,709 records. [Daily evidence and release requirements](../reports/review/2026-12-19.md). No candidate code or hooks ran. Static review does not prove runtime safety or compatibility.

## 2026-12-18 — Daily fixed-source review

- Reviewed 144 records across 84 repositories at PR #2 commit `6f997e10101eebb76eb196fec317d0fad6f4fba9`. The delta contains 77 new keys and 67 changed commits. All 9,809 unchanged decisions retain their original review dates. Pending 0.
- The new decisions cover 13 reviewed, 26 held, 68 duplicate or superseded, 24 source conflicts, seven fixtures or templates and six non-plugin packages. No unavailable, structural rejection or catalog exclusion was added.
- The review branch contains 6,140 catalog entries (1,726 reviewed, 4,409 held and five excluded). All 6,101 previous entries are unchanged.
- [Incremental discovery](https://github.com/coolbat/awesome-dsh-plugins/actions/runs/50177307655) observed 60 repositories and 83 manifests across five queries. Responses for stablyai/orca and HUAHUAI23/hua exceeded 5,000,000 bytes. Valid results were retained with partial coverage. The last successful watermark remains 2026-11-22T11:58:10.872Z.
- Node v22.23.1 passed `npm run check` (125 repository tests), `node scripts/validate-review-ledger.mjs --require-complete`, `git diff --check` and `NEXT_PUBLIC_SITE_URL=https://dshplugin.net npm run build`. The export contains 61,466 files totaling 901,670,584 bytes. Candidate JSON matches the frozen source after parsing.
- Cloudflare read access returned HTTP 401. The existing main site matched its 1,709 records. [Daily evidence and release requirements](../reports/review/2026-12-18.md). No candidate code, hooks, tools, installers or helpers were executed. Static review does not prove runtime safety or compatibility.

## 2026-12-17 — Daily fixed-source review

- Frozen source PR #2 at 77bbda624d813a6b95757b54aa6f6fc2fdc844ac; processed 110 records (63 new keys, 47 changed commits), retained 9,766 exact decisions, pending 0.
- Fresh: 11 reviewed, 24 held, 37 source-conflict, 21 duplicate, 16 fixture/archive, 1 non-plugin. Catalog: 6,101 (1,713 reviewed / 4,383 held / 5 excluded).
- All 61 repository identities and 110 fixed manifest/patch pairs match; seven npm SRI checks pass. Partial discovery persists with one oversized-response error and an unchanged successful watermark.
- Full local gates passed: npm run check (125 repository tests, validation, README check, typecheck and formatting), complete ledger, git diff --check and NEXT_PUBLIC_SITE_URL=https://dshplugin.net production build. Export 61,076 files / 895,997,595 bytes. Candidate JSON semantics match frozen PR #2.
- Existing workspace changes preserved in the original checkout. Release requires fresh exact-head checks; no merge or production deployment claimed. Cloudflare read-only API remains unauthorized.
- Evidence: [daily](../reports/review/2026-12-17.md), [static](../reports/review/2026-12-17.json), [gates](../reports/review/2026-12-17-gates.json), [production HTTP](../reports/review/2026-12-17-production-http.json). Static review does not prove runtime safety or compatibility.

## 2026-12-16 — Daily fixed-source review

- Processed 86 records (58 new keys, 28 changed sources); retained 9,727 exact decisions/dates; pending 0. Fresh: 5 reviewed, 22 held, 32 duplicate, 23 source-conflict, 4 fixture/archive; others 0.
- Catalog 6,066 (1,702 reviewed / 4,359 held / 5 excluded); all 6,039 prior records unchanged. All 86 manifest/patch pairs and 42 numeric repository identities verified.
- Eight npm SRI checks passed. Draw.io patch matches after targeted member reading; FlyMemory CRLF/LF-only differences are not conflicts. Nebula Mind archive unavailable within bounds. No candidate execution.
- Full local gates passed: npm run check (125 repository tests, validation, README check, typecheck and formatting), complete ledger, git diff --check and NEXT_PUBLIC_SITE_URL=https://dshplugin.net production build. Export 60,726 files / 890,833,830 bytes. Candidate JSON semantics match frozen PR #2.
- Discovery partial (95 manifests, 1 error); last successful watermark November 22. Cloudflare API 401; exact-head preview and independent production gates mandatory. Original dirty checkout preserved.
- Evidence: [daily](../reports/review/2026-12-16.md), [static](../reports/review/2026-12-16.json), [gates](../reports/review/2026-12-16-gates.json), [production HTTP](../reports/review/2026-12-16-production-http.json). Static review does not prove runtime safety or compatibility.

## 2026-12-15 — Daily fixed-source review

- Processed 48 records (35 new keys, 13 changed sources); retained 9,707 exact decisions/dates; pending 0. Fresh: 2 reviewed, 23 held, 14 duplicate, 5 source-conflict, 3 non-plugin, 1 fixture.
- Catalog 6,039 (1,697 reviewed / 4,337 held / 5 excluded); prior 6,014 records unchanged. All 48 manifest/patch pairs and 39 numeric repository identities verified.
- Eight npm SRI checks passed; Agent Browser helper CRLF/LF difference recorded without calling it a source conflict. Compiled artifacts and installation/authorization gaps remain held. No candidate execution.
- Full local gates passed: npm run check (125 repository tests, validation, README generation check, typecheck and formatting), complete ledger, git diff --check and production build with NEXT_PUBLIC_SITE_URL=https://dshplugin.net. Export 60,456 files / 886,833,260 bytes. Candidate JSON semantics equal frozen PR #2.
- Discovery partial (57 manifests, 1 error), last successful watermark November 22. Cloudflare API 401; exact-head remote preview and independent production gates remain mandatory. Original dirty checkout preserved.
- Evidence: [daily](../reports/review/2026-12-15.md), [static](../reports/review/2026-12-15.json), [gates](../reports/review/2026-12-15-gates.json), [production HTTP](../reports/review/2026-12-15-production-http.json). Static review does not prove runtime safety or compatibility.

## 2026-12-14 — Daily fixed-source review and weekly reconciliation

- Processed 184 fresh records (103 new keys, 81 changed sources); retained 9,536 exact decisions and dates; pending 0.
- Added 18 reviewed and 32 held entries; catalog 6,014 (1,695 reviewed / 4,314 held / 5 excluded), prior 5,964 snapshots preserved.
- Full local gates passed (125 tests), complete ledger and production build: 60,206 files.
- Twelve npm archive integrity checks pass; CRLF/LF-only differences are recorded separately from content conflicts. Discovery is partial (106 manifests, two errors); successful watermark remains November 22. Cloudflare API is 401; exact-head preview and production gates remain mandatory.
- Weekly counts reconcile across main, PR #2, prior PR #28, PR #33 and this branch, with no duplicate keys/ids/repositories, invalid commits, ledger mapping errors or README drift. PR #33 compatibility remains a manual decision.
- Evidence: [daily](../reports/review/2026-12-14.md), [static](../reports/review/2026-12-14.json), [weekly](../reports/review/2026-12-14-weekly.md), [local gates](../reports/review/2026-12-14-gates.json) and [production HTTP](../reports/review/2026-12-14-production-http.json). Static review does not prove runtime safety or compatibility.

## 2026-12-13 — Daily fixed-source review

- Processed 51 fresh records (26 new keys, 25 changed source commits); pending 0. Retained 9,566 exact decisions.
- Added 4 reviewed and 17 held entries; catalog 5,964 (1,677 reviewed / 4,282 held / 5 excluded). Prior 5,943 snapshots and original dirty checkout preserved.
- Local gates passed (125 tests), complete ledger and production build: 11,940 pages / 59,706 files. Discovery remains partial (60 repositories, 63 manifests, 1 error). Cloudflare API is 401; exact-head remote gates remain mandatory.
- See [daily report](../reports/review/2026-12-13.md), [static evidence](../reports/review/2026-12-13.json), [local gates](../reports/review/2026-12-13-gates.json) and [production HTTP](../reports/review/2026-12-13-production-http.json). Static review is not runtime safety or compatibility proof.

## 2026-12-12 — Daily fixed-source review

- Processed 77 fresh records (42 new keys, 35 changed source commits); pending 0. Retained 9,514 exact decisions.
- Added 4 reviewed and 14 held entries; catalog 5,943 (1,673 reviewed / 4,265 held / 5 excluded). Prior 5,925 snapshots and original dirty checkout preserved.
- Local gates passed (125 tests), complete ledger and production build: 11,898 pages / 59,496 files. Discovery remains partial (60 repositories, 91 manifests, 2 errors). Cloudflare API is 401; exact-head remote gates remain mandatory.
- See [daily report](../reports/review/2026-12-12.md), [static evidence](../reports/review/2026-12-12.json), [local gates](../reports/review/2026-12-12-gates.json) and [production HTTP](../reports/review/2026-12-12-production-http.json). Static review is not runtime safety or compatibility proof.

## 2026-12-11 — Daily fixed-source review

- Processed 145 fresh records (84 new keys, 61 changed source commits); pending 0.
- Added 6 reviewed and 18 held entries; catalog 5,925 (1,669 reviewed / 4,251 held / 5 excluded).
- Preserved prior catalog snapshots and original dirty checkout. Full local gates passed (125 tests); production build exports 11,862 pages and 59,316 files. Cloudflare API is 401; exact-head remote gates remain mandatory. Static review is not runtime safety or compatibility proof.
- See [daily report](../reports/review/2026-12-11.md), [fixed-source evidence](../reports/review/2026-12-11.json) and [local gates](../reports/review/2026-12-11-gates.json).

## 2026-12-10 — Daily fixed-source review

- Source PR #2 42baf19e69085168f41dc00d71f73f681f84735d: 11191 candidates (1653 listed, 9465 ready, 73 discovery-held). Processed 46 (25 new keys, 21 changed sources); preserved 9419 exact decisions and dates.
- Fresh: 4 reviewed, 16 held, 8 duplicate, 5 source-conflict, 12 fixture, 1 non-plugin; pending 0. Catalog 5901 = 1663 reviewed + 4233 held + 5 excluded; 20 additions, previous 5881 unchanged.
- All 46 fixed manifest/patch identities and 33 numeric repository identities match. Five npm archive SRI checks pass; Endless Memory has two runtime text mismatches. One verified repository rename, raw Keel scaffold evidence and independent upstream skill license files are recorded. Authorization gaps remain held.
- Local full gates passed (125 tests), including require-complete, diff check and production build: 11814 static pages, 59076 files, 866341947 bytes. Initial missing gates-report link was repaired before the passing run. Candidate semantics match PR #2. Discovery is partial: 5 queries, 60 repositories, 57 manifests, 2 errors; last success remains November 22. Cloudflare API is 401; exact-head preview, merge and production require independent evidence.
- Evidence: [daily](../reports/review/2026-12-10.md), [static](../reports/review/2026-12-10.json), [gates](../reports/review/2026-12-10-gates.json), [HTTP](../reports/review/2026-12-10-production-http.json). No candidate code or hooks executed. Static review does not prove runtime safety or compatibility.

## 2026-12-09 — Daily fixed-source review

- Source PR #2 3647ea2e2b5c0d552aa7daefb68b242e64125c06: 11165 candidates (1653 listed, 9440 ready, 72 discovery-held). Processed 101 (60 new keys, 41 changed sources); retained 9339 exact decisions and dates.
- Fresh: 3 reviewed, 29 held, 41 duplicate, 9 source-conflict, 14 fixture, 4 unavailable, 1 non-plugin; pending 0. Catalog 5881 = 1659 reviewed + 4217 held + 5 excluded; 32 additions, previous 5849 unchanged.
- All 101 commits are fixed; 97 available manifest/patch identities match, 4 unavailable have name/numeric/raw 404 confirmation. Two npm archive SRI checks pass. Orbit is internal application composition; SSH port normalization and differing D-01 installation repository IDs are documented.
- Node 22.23.1 full check (125 tests), require-complete ledger, diff check and production build passed; initial JSON formatting repaired without semantic drift. Export 58876 files / 863343856 bytes, above the historical 20000-file observation, not a verified current provider limit or failure cause. Discovery is partial: 5 queries, 60 repositories, 78 manifests, 2 oversized responses; last successful watermark remains November 22. Provider API remains 401; remote preview, merge and production require independent evidence.
- Evidence: [daily](../reports/review/2026-12-09.md), [static](../reports/review/2026-12-09.json), [gates](../reports/review/2026-12-09-gates.json), [HTTP](../reports/review/2026-12-09-production-http.json). No candidate code or hooks executed. Static review does not prove runtime safety or compatibility.

## 2026-12-08 — Daily fixed-source review

- Source PR #2 f7deee4a983fb08423f9f5a3790b508064118bf6: 11104 candidates (1653 listed, 9380 ready, 71 discovery-held). Processed 63 (35 new keys, 28 changed sources); retained 9317 exact decisions and dates.
- Fresh dispositions: 1 reviewed, 15 held, 26 duplicate, 8 source-conflict, 12 fixture, 1 non-plugin. Pending 0. Catalog 5849 = 1656 reviewed + 4188 held + 5 excluded; 16 additions, previous catalog unchanged.
- Fixed manifests/patches and all 34 numeric repository identities match. LTS Deploy is official-only configuration; OpenViking is a published native integration with conflicting npm gitHead. Font licensing and principal-admission gaps remain held.
- Local gates and production build recorded in the gates JSON. Cloudflare read API remains 401; exact-head remote results, merge and production are reported independently after push. No candidate execution or local deployment.
- Discovery partial: 5 queries, 60 repositories, 74 manifests, 3 errors; valid results retained and last success watermark unchanged.
- Evidence: [daily](../reports/review/2026-12-08.md), [static](../reports/review/2026-12-08.json), [gates](../reports/review/2026-12-08-gates.json). Static review does not prove runtime safety or compatibility.

## 2026-12-07 — Daily static review and weekly reconciliation

- Isolated dated branch continues PR #28 from f82981a27d176822056313adb27264c4b5149eb6 containing current main; original dirty checkout preserved.
- PR #2 5d7f52b4980f5dfa19e429f27b14b72619420c3e: 11068 candidates (1653 listed, 9345 ready, 70 discovery-held). Processed 138 (79 new keys, 59 changed sources); retained 9207 exact prior decisions/dates. Fresh: 12 reviewed, 43 held, 44 duplicate, 17 source-conflict, 20 fixture, 2 non-plugin. Pending 0.
- Catalog 5833 = 1655 reviewed + 4173 held + 5 excluded; 55 additions and two verified numeric-ID-preserving renames. Ledger 9345 = 497 reviewed + 2824 held + 2910 duplicate + 1919 source-conflict + 748 fixture + 318 non-plugin + 122 unavailable + 3 excluded + 4 structural-rejected.
- All 138 fixed manifest/patch identities and 84 repository IDs checked. Nine npm SRI/metadata/patch checks pass; normalized CRLF difference preserved as raw hashes. Wapliss/grill-me are configuration bundles; Clawock is a native integration with npm/source conflict, not a fixture. No candidate execution.
- Node 22.23.1：npm run check（validate、docs:check、typecheck、125 项仓库测试、lint）、完整台账 require-complete、git diff --check、NEXT_PUBLIC_SITE_URL=https://dshplugin.net npm run build 全部通过。构建静态页 11678、导出文件 58396、总字节 856191741。导出数超过历史观察的 20000 文件上限，但当前 provider API 401，不能据此确认为本次远程失败根因；以新 head 的 Cloudflare 检查为准。
- Weekly comparison covers main, PR #2, prior/current audit and PR #33. No structural/README drift; main has 8261 latest ready identities without exact decisions while current audit has zero. PR #33 requires independent compatibility evidence and is not eligible for this task's auto-merge.
- Discovery 47703300112 is partial (60 repositories, 81 manifests, two oversized responses); last success remains 2026-11-22. Provider API 401; no current provider limit/log claim. No merge/production deployment at report creation; current production IDs match main's 1709 entries.
- Evidence: [daily](../reports/review/2026-12-07.md), [weekly](../reports/review/2026-12-07-weekly.md), [static evidence](../reports/review/2026-12-07.json), [gates](../reports/review/2026-12-07-gates.json). Static review does not prove runtime safety or compatibility.

## 2026-12-06 — Daily fixed-source review

- Preserved the dirty original checkout; isolated dated branch codex/review-new-candidates-20261206 continues PR #28 from 2bb77b2ac13488afe9b757a624fb23da50e16aa5 containing current main 6dee785987fb983e4d585afd95abc155d112e3ab.
- PR #2 e9d784b259aab2b94f6c21095258095e5a759ccd: 10989 candidates = 1654 listed + 9266 ready + 69 discovery-held. Processed 183 (89 new keys, 94 source changes); retained 9083 exact prior decisions/dates. Fresh: 3 reviewed, 26 held, 47 duplicate, 46 source-conflict, 43 fixture, 18 non-plugin. Pending 0.
- Catalog 5778 = 1643 reviewed + 4130 held + 5 excluded; prior 5749 snapshots/statuses retained, with one verified numeric-ID-preserving rename to Ebony-Vinyl/dsh-our-free-model. Ledger 9266 = 485 reviewed + 2788 held + 2893 duplicate + 1908 source-conflict + 747 fixture + 316 non-plugin + 122 unavailable + 3 excluded + 4 structural-rejected.
- All 183 fixed source manifest/patch pairs and 62 numeric repository identities verified. Reviewed worktree-jump, linkage-guard and auto-model native chains. Five npm SRI checks pass; four manifest/patch pairs match. Skill-manager published fields/patch differ and are source-conflict. Craft 16 wrappers plus SenseVoice and Gemini presets are non-plugin; Mole is a native skill provider held for CLI artifact mapping. All evidence gaps remain explicit; no candidate execution.
- Node 22.23.1 下 npm run check（含 125 项测试）、完整台账校验、git diff --check 与 NEXT_PUBLIC_SITE_URL=https://dshplugin.net npm run build 全部通过。首次检查仅两个 JSON 文件格式失败，机械格式化后重跑通过；候选 JSON 语义仍与冻结 PR #2 完全一致。构建导出 57846 个文件，合计 848038850 字节；这一数量超过历史观察的 20000 文件门槛，但当前 provider 限制未验证，不能据此认定本次远程失败原因。
- Discovery run 47570541585 failed partially: 60 repositories, 123 manifests, 2 query/source failures (oversized orca response; streamlit-rag-app unresolved SHA), last-success watermark 2026-11-22T11:58:10.872Z. Valid results retained without a completeness claim.
- Provider API 401; current logs/configuration/limit/canonical deployment unverified. Exact-head quality and Pages preview must succeed before squash. No merge or production deployment at report creation; current production IDs match main's 1709 entries.
- Evidence: [daily report](../reports/review/2026-12-06.md), [static evidence](../reports/review/2026-12-06.json), [local gates](../reports/review/2026-12-06-gates.json), [preflight](../reports/review/2026-12-06-release-preflight.json), [production HTTP](../reports/review/2026-12-06-production-http.json). Static review does not prove runtime safety or compatibility.

## 2026-12-05 — Daily fixed-source review

- Preserved the original dirty checkout; continued PR #28 in an isolated worktree on dated local branch codex/review-new-candidates-20261205, based on 4260ae1701ca8817adbafbdd507d35cbb5453ac4 containing latest main 6dee785987fb983e4d585afd95abc155d112e3ab.
- Frozen PR #2 d5df73a4a2ecd43c8e55d2f007347bbf2a51959f: 10899 candidates = 1654 already-listed + 9177 ready + 68 discovery-held. Processed 98 records (59 new keys, 39 source changes); 9079 exact prior records/dates retained. Fresh: 6 reviewed, 25 held, 45 duplicate, 9 source-conflict, 11 fixture, 1 non-plugin, 1 unavailable. Pending 0.
- Catalog 5749 = 1640 reviewed + 4104 held + 5 excluded; all prior 5718 records unchanged. Ledger 9177 = 483 reviewed + 2767 held + 2883 duplicate + 1893 source-conflict + 722 fixture + 300 non-plugin + 122 unavailable + 3 excluded + 4 structural-rejected.
- All 98 source commits are fixed; 97 available manifest/patch pairs match. Of 58 repository identities, 57 match; the original dsh-bandu numeric ID and source are unavailable, and a different numeric repository now occupies the same name. It is unavailable, never substituted. OpenViking is source-conflict, not a fixture; Gongwen preset/skills wrapper is non-plugin; dsh-Go examples/template are fixtures.
- Reviewed native source chains include documented own Git-source installs; held records preserve artifact truncation, missing build output/third-party artifact mapping, license, compatibility, installation, authorization and execution-policy evidence gaps. Six npm archive integrity checks passed; only captured files were compared, with BOM/CRLF-only normalization disclosed. No candidate code, hooks or subprocesses executed.
- Node 22.23.1 下 npm run check（125 项测试）、完整台账检查、git diff --check 与 NEXT_PUBLIC_SITE_URL=https://dshplugin.net npm run build 全部通过。构建生成 11510 个静态页面、57556 个文件、843746342 字节；候选数据与固定 PR #2 语义一致。历史文件上限不是已核实的当前限制或失败原因。
- Discovery run 47429272178 remains partial/failed: 5 queries, 60 repositories, 57 manifests, 2 oversized responses (stablyai/orca, cheaper-inference/OmniRoute); last successful watermark 2026-11-22T11:58:10.872Z. Valid results retained; no complete-discovery claim.
- Read-only Cloudflare API returned 401; current configuration/limit/canonical deployment unverified. Exact-head quality and Pages preview SUCCESS remain mandatory. No merge or production deployment at report creation; current public catalog matches main's 1709 entries. Historical file limits are not a verified failure cause.
- Evidence: [daily report](../reports/review/2026-12-05.md), [source evidence](../reports/review/2026-12-05.json), [local gates](../reports/review/2026-12-05-gates.json), [preflight](../reports/review/2026-12-05-release-preflight.json), [production HTTP](../reports/review/2026-12-05-production-http.json). Static review does not prove runtime safety or compatibility.

## 2026-12-04 — Daily fixed-source review

- Beijing Friday; isolated codex/review-new-candidates-20261204 continues PR #28 from dbe47ed0aeffe2ac16b82b57f23f5ac7e871e106, containing main 6dee785987fb983e4d585afd95abc155d112e3ab. Original dirty checkout preserved.
- Frozen PR #2 fe8f03ade41b8ea5472b1a114f6a9538c3f89d8a: 10840 candidates = 1654 already-listed + 9118 ready + 68 discovery-held. Processed 51 records (39 new keys, 12 source changes); 9067 exact prior records/dates retained. Fresh: 4 reviewed, 22 held, 16 duplicate, 9 source-conflict, 0 fixture; other dispositions 0. Pending 0.
- Catalog 5718 = 1634 reviewed + 4079 held + 5 excluded; all prior 5692 records unchanged. Ledger 9118 = 477 reviewed + 2748 held + 2857 duplicate + 1886 source-conflict + 722 fixture + 300 non-plugin + 121 unavailable + 3 excluded + 4 structural-rejected.
- All 51 manifests/patches and 39 numeric repository identities match; every candidate commit is a 40-character SHA. Admissions: Judgment Vault, Approval Reason Dock, Gemini Native and dsh-memory. Seven npm archives pass SRI; normalized comparison permits only BOM/CRLF and retains raw hashes. Version/license/install/artifact/auth gaps remain held. No candidate execution.
- 本地门禁全部通过：npm run check（125 tests）、node scripts/validate-review-ledger.mjs --require-complete、git diff --check，以及 NEXT_PUBLIC_SITE_URL=https://dshplugin.net npm run build。产出 11448 静态页面、57246 文件、839117607 bytes。该文件数仅与历史限制比较，当前 provider 限制和失败原因尚未核实。
- Discovery run 47073226864 remains partial/failure: 5 queries, 60 repositories, 58 manifests, 2 oversized responses; last success 2026-11-22T11:58:10.872Z. Valid results retained, discovery incomplete.
- Cloudflare API read is 401. Require exact-head quality and Pages preview SUCCESS plus every merge gate; no release is claimed. Live HTTP IDs match main's 1709 entries (1020 reviewed, 688 held, 1 excluded), with 200/200/200/301 for /, /plugins/, /review/, /en/.
- Evidence: [daily report](../reports/review/2026-12-04.md), [source evidence](../reports/review/2026-12-04.json), [local gates](../reports/review/2026-12-04-gates.json), [preflight](../reports/review/2026-12-04-release-preflight.json), [production HTTP](../reports/review/2026-12-04-production-http.json). Static review does not prove runtime safety or compatibility.

## 2026-12-03 — Daily fixed-source review

- Beijing Thursday. Isolated codex/review-new-candidates-20261203 continues PR #28 from ad1bba088e87c40ff7aa5ab22a9a3750182d4405 and contains main 6dee785987fb983e4d585afd95abc155d112e3ab. Original dirty checkout and m40 files remain unchanged.
- Frozen PR #2 397278a42f87c1b00e74b58cf42f9db9c149b628: 10801 candidates = 1654 already-listed + 9079 ready + 68 discovery-held. Processed 83 fresh identities (58 new keys, 25 changed sources), preserving 8996 exact prior decisions/dates. Fresh: 3 reviewed, 15 held, 32 duplicate, 18 fixture, 15 source-conflict; non-plugin/unavailable/excluded/structural-rejected 0. Pending 0.
- Catalog 5692 = 1630 reviewed + 4057 held + 5 excluded. Prior 5674 records retained except verified canonical rename fongap-labs/dsh-plugin to fongap-labs/plugins (numeric id 1438150455); no retained verdict re-certified. Ledger 9079 = 474 reviewed + 2730 held + 2843 duplicate + 1882 source-conflict + 722 fixture + 300 non-plugin + 121 unavailable + 3 excluded + 4 structural-rejected.
- All 83 fixed manifests/patches and 36 numeric repository identities match; all commits have 40 hexadecimal characters. Admissions: Session Admin, Superpowers and Fluent/PyFluent Ops, with privileged session changes, delegation/configuration and optional process/Python capabilities recorded. npm text comparisons and integrity checks supplement Git evidence; no candidate execution.
- Jiyu and Melete exact-version npm contents differ from the fixed sources: source-conflict. Holds retain licensing/install/version/artifact/auth gaps. WorkBuddy HTTP claim lacks an observed host auth gate; Composite Preset has a host-auth fallback; Agent Eyes probe evaluates arbitrary page expressions despite read-only prose. Large ITC/yf-river archives exceeded bounds; raw fixed-source recovery does not remove unresolved vendor/artifact evidence.
- Local npm run check (125 tests), complete-ledger validation, git diff --check and production-URL build all passed. Export: 11396 static pages, 56986 files, 835219364 bytes. Current provider limit remains unverified (API 401); historical limits are not a diagnosis of this head.
- Discovery run 46811276269 is partial/failing: 5 queries, 60 repositories, 92 manifests, three oversized responses. Attempt 2026-12-02T04:38:38.921Z; last success 2026-11-22T11:58:10.872Z. Valid results retained; discovery is incomplete.
- Current Cloudflare API returns 401. Require exact-head quality and Pages preview SUCCESS plus every merge gate; no production release is claimed. HTTP IDs match main's 1709 entries (1020 reviewed, 688 held, 1 excluded), with /, /plugins/, /review/ 200 and /en/ 301. Branch preview is not production evidence.
- Evidence: [daily report](../reports/review/2026-12-03.md), [fixed-source evidence](../reports/review/2026-12-03.json), [local gates](../reports/review/2026-12-03-gates.json), [preflight](../reports/review/2026-12-03-release-preflight.json), [production HTTP](../reports/review/2026-12-03-production-http.json). Static review does not prove runtime safety or compatibility.

## 2026-12-02 — Daily fixed-source review

- Beijing Wednesday. Isolated codex/review-new-candidates-20261202 continues PR #28 from 2c84f15ff08e5941a10cc8b451c259e33ea8c6c3 and includes origin/main 6dee785987fb983e4d585afd95abc155d112e3ab. Original dirty checkout and m40 files remain unchanged.
- Frozen PR #2 897f288fd0588bc7abe69231d6a35b0b3b850fe8: 10743 candidates = 1654 already-listed + 9021 ready + 68 discovery-held. Processed 55 fresh identities (41 new keys, 14 changed sources), preserving 8966 exact prior decisions and dates. Fresh dispositions: 4 reviewed, 16 held, 17 duplicate, 13 source-conflict, 3 fixture, 1 non-plugin, 1 unavailable; excluded/structural-rejected 0. Pending 0.
- Catalog 5674 = 1627 reviewed + 4042 held + 5 excluded; prior 5654 records unchanged. Ledger 9021 = 473 reviewed + 2721 held + 2816 duplicate + 1868 source-conflict + 715 fixture + 300 non-plugin + 121 unavailable + 3 excluded + 4 structural-rejected.
- 54 accessible manifests and same-commit patches match, 35 numeric repository identities match; qingqiuma/dsh-invest-workbench has name/numeric/fixed-raw/Contents 404 evidence without a deletion claim. All source commits are 40 hexadecimal characters.
- Admissions: Splash, Workspace Identity, Lumina and AGY Quota. Holds retain compatibility/install/artifact/license/auth gaps. LocalFolio workbench is native; its test suite is a fixture. Banso base is official runtime composition, while its preset uses native core source but lacks verified lib/published artifact mapping. Heluo demo and Hello are fixtures. Noesia has restricted assets separate from MIT code; DeepSeek Pro package/root licensing differs. Raw HTTP fixed-header/Origin checks and GitHub Push model apply authorization remain held.
- No candidate code, package, hook, test, installer, binary, browser, server, Python, MCP server, native helper or candidate subprocess was executed. SlideStudio fixed raw host/client were recovered after a bounded archive limit; external companion mapping remains incomplete.
- Node 22.23.1 local check (125 tests), complete-ledger, diff-check and production-origin build passed. Export: 11360 pages, 56806 files, 832495278 bytes. Candidate JSON semantically matches frozen PR #2. Existing tests only update counts/source expectations; no candidate tests ran.
- Discovery run 46572097854 is partial/failing: 5 queries, 60 repositories, 61 manifests, one oversized stablyai/orca response. Attempt 2026-12-01T03:56:22.689Z; last success 2026-11-22T11:58:10.872Z. Discovery is incomplete.
- Current Cloudflare read API returns 401. Await this exact head's quality/Pages preview SUCCESS and all merge gates; no production release is claimed. HTTP IDs match main's 1709 entries (1020 reviewed, 688 held, 1 excluded), with /, /plugins/, /review/ 200 and /en/ 301. Preview success cannot substitute for production success.
- Evidence: [daily report](../reports/review/2026-12-02.md), [fixed-source evidence](../reports/review/2026-12-02.json), [local gates](../reports/review/2026-12-02-gates.json), [preflight](../reports/review/2026-12-02-release-preflight.json), [production HTTP](../reports/review/2026-12-02-production-http.json). Static review does not prove runtime safety or compatibility.

## 2026-12-01 — Daily fixed-source review

- Beijing Tuesday. Isolated codex/review-new-candidates-20261201 continues PR #28 from 0617ad1145ede449959385bbf07cfc17ac74446d and includes origin/main 6dee785987fb983e4d585afd95abc155d112e3ab. Original dirty checkout and untracked m40 files are preserved.
- Frozen PR #2 b47500b29d8a5cfc4c1c240513f98545d4da1e86: 10702 candidates = 1654 already-listed + 8980 ready + 68 discovery-held. Processed 34 fresh records (29 new keys, 5 changed sources), retaining 8946 exact decisions and their dates. Fresh dispositions: 6 reviewed, 15 held, 7 duplicates, 3 source conflicts, 3 non-plugins; fixture/unavailable/excluded/structural-rejected 0. Pending 0.
- Catalog 5654 = 1623 reviewed + 4026 held + 5 excluded; prior 5633 catalog snapshots remain unchanged. Full ledger: 469 reviewed, 2708 held, 2805 duplicates, 1860 source conflicts, 712 fixtures, 299 non-plugins, 120 unavailable, 3 excluded, 4 structural-rejected. Catalog and ready-ledger counts use different populations.
- All 34 fixed manifests/patches match; all 31 numeric repository identities match. The direct-human-style rename is verified but its npm source conflict remains. Two research presets and a remote MCP configuration wrapper have no package-owned native adapter; BrewPage has a real native skills-provider bridge. An empty Host with a substantive theme client is retained as native. Holds preserve version, licensing, authorization and companion-artifact gaps, including loopback-only ZCode control and insufficiently demonstrated owner admission for package/configuration or transcript routes.
- No candidate package, hook, code, test, installer, browser, server, Python environment, binary, native helper, MCP server or candidate subprocess was executed. Larger text capture completes studio-design's 1067836-byte generated host; WASM/control-bundle distribution mapping remains unresolved.
- Local gates passed with Node 22.23.1: npm run check (125 tests), complete-ledger, git diff --check and production-origin build. Output: 11320 pages, 56606 files, 829487331 bytes. Candidate JSON semantically matches frozen PR #2. Tests change only current counts/source expectations.
- Discovery run 46395299429 is partial/failing: 5 queries, 60 repositories, 43 manifests, 2 oversized responses (stablyai/orca and cheaper-inference/OmniRoute). Last attempt 2026-11-30T09:57:08.102Z; last success 2026-11-22T11:58:10.872Z. Valid partial results are retained; discovery is not complete.
- Cloudflare read API returns 401; current provider limits/configuration/canonical deployment cannot be refreshed. Historical file limits are not asserted as this head's failure cause. Await fresh exact-head quality and Pages preview SUCCESS plus all merge gates. No merge or production release has occurred for this increment. Existing production HTTP still matches main's 1709 records (1020 reviewed, 688 held, 1 excluded), with root/plugins/review 200 and /en/ 301 to /.
- Evidence: [daily report](../reports/review/2026-12-01.md), [fixed-source evidence](../reports/review/2026-12-01.json), [gates](../reports/review/2026-12-01-gates.json), [HTTP](../reports/review/2026-12-01-production-http.json), [release preflight](../reports/review/2026-12-01-release-preflight.json). Static review does not prove runtime safety or compatibility.

## 2026-11-30 — Daily fixed-source review and Monday reconciliation

- Beijing Monday. Isolated codex/review-new-candidates-20261130 continues PR #28 from 39e282bf4a6b7a05737e5143198f8f7a89c260f2 and contains origin/main 6dee785987fb983e4d585afd95abc155d112e3ab. Original dirty checkout and its untracked m40 files are preserved. No candidate code, package, hook, test, installer, binary, browser, server, Python environment, MCP server, native helper or candidate subprocess was executed.
- Frozen PR #2 68fdfb3670f0a3adc4b1e0a075c4bf3da01029c8: 10673 candidates = 1654 already-listed + 8951 ready + 68 discovery-held. Processed 143 fresh records (74 new keys, 69 changed commits), reusing 8808 exact decisions. Fresh dispositions: 21 catalog-reviewed, 31 catalog-held, 64 duplicate/superseded, 15 source-conflict, 9 fixture/example/archive, 2 unavailable and 1 non-plugin. Fresh catalog-excluded/structural-rejected 0. Pending 0.
- Full ledger 8951 = 464 catalog-reviewed + 2693 catalog-held + 2800 duplicate + 1858 source-conflict + 712 fixture + 297 non-plugin + 120 unavailable + 3 catalog-excluded + 4 structural-rejected. Catalog 5633 = 1617 reviewed + 4011 held + 5 excluded. All 5581 retained source/status snapshots remain unchanged except two canonical URL renames verified by numeric repository identity: anywhere-labs/deepseek-harness-desktop to anywhere-labs/dsh-desktop, and ranranyya/dsh-delegate to ranranyya/dsh-taskbridge. Stable catalog IDs and review dates are retained; duplicates do not re-certify old snapshots.
- New reviewed records have fixed manifests/patches, native entries, resolved licensing and installation identity, and versioned DSH declarations. Capabilities include messaging, auxiliary model costs, external publication, provider credentials, session deletion, broad Windows filesystem access, remote approval, Cocos tooling/MCP processes and native addons. Static review records these capabilities without executing them or claiming runtime safety. The UAO bundle explicitly documents local core/bundle packing while npm publication is pending; its old clone name resolves to the same repository. Locale and trash clients were fully captured with explicit larger text limits.
- Holds distinguish compatibility, license scope, public install identity, generated/native companion artifacts and authorization/trust evidence. Emotion Recognition, Knowledge Base and Plugins Scope need stronger management-request admission evidence; D01 needs versioned compatibility and trading-control authorization evidence. Fishpal's forward-secrecy claim is not established by long-term X25519 plus date-based HKDF alone. Mobile Agent's license adds terms to MIT. Convenient Window has PolyForm Noncommercial, but nested distributed license/artifact scope remains unresolved. ZenTao is GPL-3.0-only; an AGPL text heuristic was corrected. Model Sync, Cocos and DataCircle npm archives were read without extraction/execution and verified against exact gitHead and SHA-512 integrity; Cocos patch differences are CRLF/LF only, with raw hashes retained.
- Nonead Desktop is an integrated Electron host distribution, recorded separately as non-plugin. Its two manifests mapping to a different upstream source remain source-conflict. Explicit third-party-backend, UI-probe, minimal-host and create-plugin templates remain fixture dispositions. Niobium Workbuddy returns 404 for name/numeric identity and fixed raw/Contents reads; this proves current inaccessibility, not why. Flora OneBot is archived with accessible source and is separately unavailable. Of 89 fresh repository checks, the inaccessible Niobium identity is the exception; commits remain full 40-character SHAs.
- Monday comparison covers main, PR #2, prior/current audit and open PR #33 across candidates, snapshot, ledger, catalog and both READMEs. No duplicate keys/IDs/repositories, missing ledger mappings, malformed commit SHAs or README generation drift were found. Main and candidate PR retain the older 1517-decision ledger and 1709-record catalog; 7867 latest ready identities are absent from main's exact decisions. This unmerged audit covers all 8951 ready records with pending 0. PR #33 adds one version-guard record, has unknown compatibility and absent checks, and is outside this task's automatic-merge scope.
- Discovery [46311618012](https://github.com/coolbat/awesome-dsh-plugins/actions/runs/46311618012) is partial/failing: 5 queries, 60 repositories, 56 manifests and two responses exceeding 5000000 bytes (stablyai/orca, gmh5225/awesome-game-security). Latest attempt 2026-11-29T21:20:59.843Z; last success 2026-11-22T11:58:10.872Z. PR #2 reflects the latest partial report; valid results are retained, but discovery is incomplete.
- Node 22.23.1 local gates passed: npm run check (125 tests plus data/docs/types/format), complete-ledger, git diff --check and NEXT_PUBLIC_SITE_URL=https://dshplugin.net npm run build. Export: 11278 static pages, 56396 files and 826279120 bytes; frozen candidates match semantically. Actual results are recorded in [gate evidence](../reports/review/2026-11-30-gates.json). Existing tests change only current catalog counts and frozen-source expectations. Automatic merge requires all local gates, exact-head quality and Cloudflare preview SUCCESS, CLEAN merge state, unchanged PR #2 and a clean isolated checkout. Production verification is separate. No workflow, provider configuration, exporter or protection changes are made.
- Existing main has quality and Cloudflare check SUCCESS. Current read-only Cloudflare API returns 401, so provider configuration/canonical deployment cannot be freshly certified. HTTP independently matches main's 1709 records (1020 reviewed, 688 held, 1 excluded): root/plugins/review 200 and /en/ 301 to /. This is not deployment evidence for the unmerged audit branch. Historical provider file ceilings are not asserted as the cause of a fresh preview failure.
- Next week: restore Cloudflare read access and inspect exact-head preview logs; address bounded discovery responses in a separately reviewed fix; independently review PR #33 compatibility/checks. Evidence: [daily](../reports/review/2026-11-30.json), [weekly](../reports/review/2026-11-30-weekly.json), [production HTTP](../reports/review/2026-11-30-production-http.json), [release preflight](../reports/review/2026-11-30-release-preflight.json). Static review does not prove runtime safety or compatibility.

## 2026-11-29 — Daily fixed-source review

- Beijing Sunday; daily review only. Isolated codex/review-new-candidates-20261129 continues PR #28 from 92acbc3a862572187aba0c4309312d725356112a and includes latest origin/main 6dee785987fb983e4d585afd95abc155d112e3ab. Original dirty checkout and untracked m40 files are preserved. No candidate code, package, hook, test, installer, binary, browser, server, Python environment, MCP server, native helper or candidate subprocess was executed.
- Frozen PR #2 4dba4a5916721eb4bf5cc66510e7d39fd91d2371: 10599 candidates = 1654 already-listed + 8877 ready + 68 discovery-held. Processed 99 fresh records (70 new keys, 29 changed commits), reusing 8778 exact decisions. Fresh dispositions: 8 reviewed, 33 held, 43 duplicate/superseded, 9 source-conflict, 5 fixtures and 1 non-plugin. Unavailable, catalog-excluded and structural-rejected: 0 fresh. Pending 0.
- Full ledger 8877 = 443 catalog-reviewed + 2678 catalog-held + 2768 duplicate + 1856 source-conflict + 711 fixture + 296 non-plugin + 118 unavailable + 3 catalog-excluded + 4 structural-rejected. Catalog 5581 = 1596 reviewed + 3980 held + 5 excluded. All 5540 retained catalog records are unchanged; exact reused decisions preserve dates. Duplicate decisions do not re-certify retained snapshots.
- Admissions: Window Focus, Unlock, Workspace Explorer, Lyin Sessions Manager, Zhufeng Themes, Team Dispatch, Bulk Update and Auto Paper Tracker. Fixed native sources, source installation identities, license grants and versioned DSH contracts are present. Windows helper/registry writes, individual approval callbacks, prompt-policy replacement, workspace/session mutation, package updates and scheduled network/model costs remain disclosed. Team Dispatch deliberately fails open after its denial ceiling or hook exceptions; it is not an unconditional permission boundary. Lyin privileged routes require owner admission and fail closed when connection.admit is missing; broad peers do not prove older-host runtime support.
- Holds distinguish license/asset scope, installation/release mapping, generated outputs, companion runtime, version contracts and authorization gaps. Reconcile supplies headers but no socket/principal to its local guard; Model Gateway's management mount wrapper only checks HTTP methods; Memory Yuan explicitly admits routes when host admission is unavailable. These are static gaps, not demonstrated exploits. Spark Motion's NOTICE excludes Anthropic art from MIT. Dota2.ai has PolyForm Noncommercial 1.0.0, not a missing license; fixed declared lib paths return 404 and its archive exceeded the bounded compressed limit. Run2skill and A2UI have real native source but unmapped build outputs. LDVH's root is a documented thin install shell, not a conflicting nested package.
- Lares is explicitly an unwired bridge: its apply only logs and its patch is empty, so it is non-plugin. Explicit example/fixture/template manifests remain separate. Empty host apply in substantive client plugins is not by itself a non-plugin reason. Archive text filtering does not prove SVG or other uncaptured asset absence.
- All 99 fixed manifests and same-commit patches were fetched. Of 61 fresh repository identities, 60 numeric IDs match. Wrderly/dsh-ua-override queue ID 1475984406 conflicts with current name API ID 1476020491; the old numeric endpoint returns 404 while fixed raw source remains accessible. Record source-conflict; no verified rename, deletion explanation or source-unavailable claim. All ready commits are full 40-character SHAs.
- Discovery [46189349987](https://github.com/coolbat/awesome-dsh-plugins/actions/runs/46189349987) is partial: 5 queries, 60 repositories, 64 bundle manifests, 2 errors (stablyai/orca response over 5000000 bytes and ldmuggle/dsh-hud HTTP 404). Attempt watermark 2026-11-28T21:01:12.743Z; successful watermark remains 2026-11-22T11:58:10.872Z. Valid results are retained; discovery is incomplete.
- Node 22.23.1 local gates passed: npm run check (125 tests, data/docs/types/format), complete-ledger, git diff --check and production build with NEXT_PUBLIC_SITE_URL=https://dshplugin.net. Export: 11174 static pages, 55876 files and 818564917 bytes; frozen candidate JSON matches semantically. Actual results are recorded in [gate evidence](../reports/review/2026-11-29-gates.json). Existing tests change only current catalog counts and frozen-source expectations. Automatic release requires local complete check/build, exact-head quality and Cloudflare preview SUCCESS, CLEAN state, unchanged PR #2, clean isolated worktree and independent production verification.
- Read-only provider preflight currently returns HTTP 401; provider configuration/canonical deployment cannot be refreshed. Production HTTP independently remains the origin/main snapshot of 1709 records (1020 reviewed, 688 held, 1 excluded); root, plugins and review return 200, en returns 301 to root. This is not deployment confirmation for the audit branch. No provider/workflow/source/exporter changes or local deployment workaround are made.
- See [daily evidence](../reports/review/2026-11-29.json), [production HTTP](../reports/review/2026-11-29-production-http.json) and [release preflight](../reports/review/2026-11-29-release-preflight.json). Static review does not prove runtime safety or compatibility.

## 2026-11-28 — Daily fixed-source review

- Beijing Saturday; daily review only. Isolated codex/review-new-candidates-20261128 continues PR #28 from de3e9b750b4625b78f8a342482d6cce71fb7115b and contains latest origin/main 6dee785987fb983e4d585afd95abc155d112e3ab. Original dirty checkout and two untracked m40 files are preserved. No candidate code, package, hook, test, installer, binary, browser, server, Python environment, MCP server, native helper or candidate subprocess was executed.
- Frozen PR #2 d8db7705b5934abf9a9461ea182977bf2f883bf3: 10529 candidates = 1654 already-listed + 8807 ready + 68 discovery-held. Processed 121 fresh identities (86 new keys and 35 changed commits), reusing 8686 exact decisions. Fresh dispositions: 5 reviewed, 34 held, 40 duplicate/superseded, 24 source-conflict, 3 non-plugin, 1 fixture and 14 unavailable; catalog-excluded/structural-rejected 0 fresh. Pending 0.
- Full ledger 8807 = 437 catalog-reviewed + 2652 catalog-held + 2738 duplicate + 1852 source-conflict + 708 fixture + 295 non-plugin + 118 unavailable + 3 catalog-excluded + 4 structural-rejected. Catalog 5540 = 1588 reviewed + 3947 held + 5 excluded. All 5501 retained catalog records are unchanged, and reused exact decisions retain their review dates. Duplicate decisions do not re-certify old catalog snapshots.
- Admissions: Repowiki, Skill Manager, Run Code Itself, Supermemory and Meta Check. Fixed manifest/patch, native implementations, license grants, versioned DSH declarations and documented source installation are present. Run Code Itself deliberately has an empty bundle patch with explicit separate Host/preset mounting and real PTC adapter code; it is not a declarative-only package. File writes, subagents/model costs, transcript transfer, credential use and executor replacement remain disclosed capabilities.
- Holds distinguish version-contract, installation, license, generated-output, companion-artifact and authorization gaps. Procedures can admit raw routes when optional Connection is absent; Sidebar falls back to header checks after Connection admission does not succeed; Jarvis detail/state routes lack established outer admission in this snapshot. These findings do not claim demonstrated exploits. Lark Bridge has a custom Non-Commercial Software License, not MIT; native workspace source is present but generated release mapping is incomplete. Audio Book native source was recovered through fixed raw reads after archive timeout. Workbench Update has real index.mjs source but not its declared dist output.
- Research Writing, Gemini CCFlash and Haven persona are configuration/preset compositions without their own native adapter. Kangyishuai's placeholder plugin template is a fixture. Substantial native clients in Side Conversation and Niuma Timer remain native plugins even when a Host apply is empty. Bounded WeKnora/Pentest captures do not prove absence of uncaptured files; filtered SVG entries likewise do not prove missing assets.
- All 107 available fixed manifests resolve matching same-commit patch paths. Of 71 fresh repository identities, 69 match and two are unavailable through name API, numeric repository API, fixed raw manifest and Contents API: linmu556/dsh-go-xingchi (13 records) and StanlFeek/pojia-studio (1). HTTP 404 is not proof of deletion rather than private/inaccessible state. All ready source commits are full 40-character SHAs. No repository rename was inferred.
- Discovery [46074352309](https://github.com/coolbat/awesome-dsh-plugins/actions/runs/46074352309) is partial: 5 queries, 60 repositories, 83 manifests and 1 stablyai/orca response exceeding 5000000 bytes. Attempt watermark 2026-11-27T22:05:04.092Z; last successful watermark 2026-11-22T11:58:10.872Z. Valid results are retained; review completion is not complete discovery.
- Node 22.23.1 local gates passed: npm run check (125 tests, data/docs/types/format), complete-ledger validation, git diff --check and production build with NEXT_PUBLIC_SITE_URL=https://dshplugin.net. Export: 11092 static pages, 55466 files and 812449986 bytes; frozen candidate JSON matches semantically. Actual results are recorded in [gate evidence](../reports/review/2026-11-28-gates.json). Existing tests change only current catalog counts and frozen-source expectations. Release requires exact-head quality and Cloudflare preview SUCCESS, CLEAN state, unchanged PR #2, clean isolated checkout and separately verified production deployment.
- Current Cloudflare API returns HTTP 401. Current configuration, canonical production deployment and file limits cannot be refreshed; historical file limits are not asserted as today's failure cause. No provider/workflow/protection changes or local publishing workaround is performed. Existing production HTTP matches main's 1709 records (1020 reviewed, 688 held, 1 excluded), with root/plugins/review 200 and /en/ 301 to /. This review's new catalog is not yet live.
- See [daily evidence](../reports/review/2026-11-28.json), [production HTTP](../reports/review/2026-11-28-production-http.json) and [release preflight](../reports/review/2026-11-28-release-preflight.json). Static review does not prove runtime safety or compatibility.

## 2026-11-27 — Daily fixed-source review

- Beijing Friday; no Monday reconciliation required. The isolated date branch continues PR #28 from a5ef39e2c6a04597dd54d02ea02025acfa0021b4 and includes latest origin/main 6dee785987fb983e4d585afd95abc155d112e3ab. Original dirty checkout and untracked m40 files are preserved. No candidate package, hook, test, installer, browser, server, Python environment, MCP server, binary, native helper or candidate subprocess was executed.
- Frozen PR #2 c85f7020d8a88b2544e79eb94e0947afd19d78cd: 10442 candidates = 1654 already-listed + 8721 ready + 67 discovery-held. Processed 107 fresh identities (57 new keys, 50 changed commits), reusing 8614 exact decisions. Fresh dispositions: 0 reviewed, 37 held, 34 duplicate/superseded, 17 source-conflict, 15 fixture/archive and 4 non-plugin. Unavailable/catalog-excluded/structural-rejected: 0 fresh. Pending: 0.
- Full ledger 8721: 433 catalog-reviewed + 2622 catalog-held + 2723 duplicate + 1832 source-conflict + 707 fixture/archive + 293 non-plugin + 104 unavailable + 3 catalog-excluded + 4 structural-rejected. Catalog 5501 = 1583 reviewed + 3913 held + 5 excluded. All 5464 retained catalog source/status records are unchanged; exact decisions retain their review dates. Three canonical URLs are mechanically updated after matching numeric GitHub identities: BotHarness/BotHarness to BotHarness/DeepSeekBot (1373676024), linuxsung/dsh-korean-locale to Nolitor/dsh-korean-locale (1430079971), and amruthpillai/reactive-resume to reactive-resume/reactive-resume (249995750); stable catalog IDs and pinned commits remain unchanged. Duplicate classifications do not re-certify older catalog snapshots.
- No new admission has a complete static evidence chain. Holds distinguish missing versioned DSH contracts, absent license grants, fixed npm/release artifact mapping, generated output gaps and external Python/native/Office toolchains. Images has repository metadata but no exact npm gitHead; Fishbowl Town and Fatfish Notes document mutable/release artifacts not reconciled to fixed source. Video Forge has exact npm gitHead and version contracts but lacks declared lib outputs in its source commit. Miku has a real PolyForm Strict code license, separate asset terms and incomplete asset capture; it is not described as missing a code license.
- Boundary holds: explicit CDP target selection can accept unknown host/session ownership before binding; Novel Panel exposes browse/edit/analyze via raw webServer routes without demonstrated admission; Almost For Ever exposes writes and method-unchecked queue dismissal; Drop By falls back to header-based admission when Connection is unavailable. These are static evidence limitations, not demonstrated runtime exploits. Native source closures and risk signals are retained.
- TS8XXX, LoyalChiiina pack and root xi4z utilities are configuration/independent-component composition without own native entry. Haven persona only changes system-prompt config; DeepSeekBot retains its duplicate mapping: its patch also references an own generated adapter, with tracked source loading official control/list-agents plugins. Ivory Shell is an explicit M0 skeleton with empty client apply. Companion Starter selects the substantive onboard manifest, while its optional Douyin scaffold is a fixture. Creator and LaTeX panel have real native tools/client modules despite root noops and remain held, not non-plugin.
- All 107 fixed manifests and same-commit patch paths match; all 60 fresh repository numeric identities match. All ready commits are full 40-character SHAs. Client captures for the suite, Novel Panel and AI Translation were recovered within the 600KB bound; Project Graph exceeds it. Initial Miku/Fatfish archive timeouts were followed by the explicit 25MB compressed-archive limit. Miku host/client/license text was recovered with fixed raw URLs; complete archive/asset capture remains incomplete. Embedded example/import-rewrite strings are not treated as confirmed missing runtime dependencies.
- Discovery [45904567321](https://github.com/coolbat/awesome-dsh-plugins/actions/runs/45904567321) remains partial: 5 queries, 60 repositories, 69 manifests and 1 stablyai/orca response exceeding 5000000 bytes. Attempt 2026-11-26T22:24:33.358Z; last successful watermark 2026-11-22T11:58:10.872Z. Valid results retained; complete review does not imply complete discovery.
- Node 22.23.1 gates passed: npm run check (125 tests plus data/docs/types/format), complete-ledger validation, git diff --check and production build with NEXT_PUBLIC_SITE_URL=https://dshplugin.net. Export: 11014 static pages, 55076 files and 806741266 bytes; frozen candidate JSON matches semantically. Results are recorded in [gate evidence](../reports/review/2026-11-27-gates.json). Only mechanical current-count and frozen-source expectations change in existing tests. An initial missing report-link target was created; two existing regression failures then caught an over-broad DeepSeekBot non-plugin classification. Fixed source inspection restored its duplicate mapping without relaxing the assertions.
- Release requires exact-head quality and Cloudflare preview SUCCESS, CLEAN state, unchanged PR #2 and separately verified production gates. Cloudflare API currently returns 401, leaving provider configuration/current limits/canonical deployment unverified. A previous failed preview is not evidence of this head's result. No local upload, workflow/provider/protection changes, rollback or production retry is authorized by this audit.
- Existing production HTTP matches main's 1709 records (1020 reviewed, 688 held, 1 excluded): root/plugins/review 200, /en/ 301 to /. New catalog is not yet live. See [daily evidence](../reports/review/2026-11-27.json), [production HTTP](../reports/review/2026-11-27-production-http.json), and [release preflight](../reports/review/2026-11-27-release-preflight.json). Static review does not prove runtime safety or compatibility.

## 2026-11-26 — Daily fixed-source review

- Beijing Thursday; daily review only. Isolated codex/review-new-candidates-20261126 continues PR #28 from 0771b4fc8597b2e062d1ee7f40f96a008a157a89 and includes latest origin/main 6dee785987fb983e4d585afd95abc155d112e3ab. The original dirty checkout and untracked m40 files remain untouched. No candidate package, code, lifecycle hook, test, installer, binary, browser, server, Python environment, MCP server, native helper or candidate subprocess was executed.
- Frozen PR #2: 60ea419a6c0a2dcbc3aeaf81d0a8df58ddd31cf8. Queue 10385 = 1654 already-listed + 8664 ready + 67 discovery-held. Processed 117 fresh identities (50 new keys, 67 changed commits), reused 8547 exact decisions. Fresh dispositions: 4 catalog-reviewed, 31 catalog-held, 55 duplicate/superseded, 13 source-conflict, 9 example/fixture/archive, 5 non-plugin; unavailable/catalog-excluded/structural-rejected 0. Pending 0.
- Full ledger: 8664 = 433 catalog-reviewed + 2590 catalog-held + 2715 duplicate + 1819 source-conflict + 705 fixture + 291 non-plugin + 104 unavailable + 3 catalog-excluded + 4 structural-rejected. Catalog: 5464 = 1583 reviewed + 3876 held + 5 excluded. All 5429 retained catalog source commits, statuses and decisions remain unchanged. One canonical repository URL is mechanically updated: Fei2411/DS-Bot redirects to Fei-Craft/DS-Bot with the same numeric ID 1409013846 and fixed source d104d9ca18d69a35460f14e15dff4d553181433a; stable catalog id fei2411-ds-bot is retained. Reused decisions retain review dates; duplicate decisions do not re-certify older snapshots.
- Admissions: Pure Chat, Prompt Fusion, the XC two-tool contract adapter and Calendar Pro. Pinned source/patch, license grants, explicit source or exact npm installation mapping, versioned host declarations and native implementation/import evidence were inspected. Context replacement, file writes, external models/audio, remote research, CalDAV operations and credentials remain capabilities, not runtime guarantees.
- Holds separately record generated artifact gaps, external Python/browser/native companions, missing versioned contracts, installation identity or license scope, known SoloPup compatibility limitations, raw HTTP authorization gaps and installed-host mutation mapping. Image Gen records mutation checks only a fixed custom header; Bots Team admits an absent Origin without demonstrated owner admission; Memory Nebula exposes wildcard CORS on a local sidecar. No candidate capability was exercised. GPL text mentioning AGPL is not a conflicting license grant; AGPL-or-later is not contradicted by the AGPL license text classification.
- Root Nuclear Dev and Microbrains bundles only configure official MCP clients. Alex presets, Haven persona and SIFU coding preset only compose official services/configuration. Nuclear Dev Agent is instead the selected native nested representative; Loom research/skeleton is recorded as a fixture. Five placeholder templates deliberately skip npm lookup. All 64 fresh-repository numeric identities match; all ready source commits are 40 hex characters. Archive timeout for dsh-controller was recovered; bounded large client captures remain explicitly incomplete. Panel Pins and Calendar Pro clients were recovered fully within the 600KB supplemental bound.
- Discovery [45714672047](https://github.com/coolbat/awesome-dsh-plugins/actions/runs/45714672047) is partial: 5 queries, 60 repositories, 91 manifests and 2 oversized responses (stablyai/orca, cheaper-inference/OmniRoute). Attempt watermark 2026-11-25T22:36:43.873Z; last successful watermark 2026-11-22T11:58:10.872Z. Valid results retained; discovery is incomplete.
- The first local check caught a path-based misclassification of Clawock. Its fixed README describes a published native integration despite the examples/ directory, and exact npm gitHead conflicts with the frozen source. Its disposition was corrected to source-conflict without weakening the existing regression checks.
- Node 22.23.1 full local gates passed: npm run check (125 tests, data/docs/types/format), complete-ledger validation, git diff --check and the production build with NEXT_PUBLIC_SITE_URL=https://dshplugin.net. Export: 10940 static pages, 54706 files and 801413757 bytes; frozen candidate JSON matches semantically. This exceeds the historically authenticated 20000-file ceiling, but current provider limits and preview failure causes remain unverified. [Local gate evidence](../reports/review/2026-11-26-gates.json). Exact-head remote checks are separate. Cloudflare read API returns 401; current configuration, failure logs and the production CI-before-deploy dependency cannot be re-certified. No merge, retry, rollback or production deployment is authorized through a failed gate. Read-only HTTP matches current main's 1709 records (1020 reviewed, 688 held, 1 excluded): root/plugins/review 200, old /en/ 301 to /.
- Evidence: [daily](../reports/review/2026-11-26.json), [release preflight](../reports/review/2026-11-26-release-preflight.json), [production HTTP](../reports/review/2026-11-26-production-http.json). Static review does not prove runtime safety or compatibility.

## 2026-11-25 — Daily fixed-source review

- Beijing Wednesday; daily review only. Original dirty worktree and its uncommitted review wave remain untouched; today's isolated branch is codex/review-new-candidates-20261125, continuing PR #28 on codex/review-new-candidates-20260911 from prior reviewed commit 0393e12f9dc09cf778a359f64752d96756c5c332. Latest origin/main 6dee785987fb983e4d585afd95abc155d112e3ab is an ancestor. No candidate code, lifecycle hook, test, installer, browser, server, Python environment, binary, native helper or MCP server was run.
- Frozen PR #2: 55e5e6d01e982a8b33ec75ba6be9559639ce7d9a. Queue 10334 = 1654 already-listed + 8614 ready + 66 discovery-held. Processed 155 fresh identities (64 new keys, 91 changed commits), reusing 8459 exact decisions. Fresh dispositions: 4 catalog-reviewed, 27 catalog-held, 53 duplicate/superseded, 10 source-conflict, 58 example/fixture/archive and 3 non-plugin; unavailable/catalog-excluded/structural-rejected 0. Pending 0.
- Full ledger: 8614 = 432 catalog-reviewed + 2564 catalog-held + 2700 duplicate + 1815 source-conflict + 705 fixture + 287 non-plugin + 104 unavailable + 3 catalog-excluded + 4 structural-rejected. Catalog: 5429 = 1579 reviewed + 3845 held + 5 excluded. All previous 5398 catalog snapshots are unchanged, and reused exact decisions retain their dates; duplicates do not re-certify retained snapshots.
- Admissions: FenrirCait failure guard and session-leftover purge, toolscode, and RouterAI web search. Checks cover pinned manifests/patches, native entry/import evidence, license grants, explicit Git or exact npm identity and versioned DSH declarations. Steering, destructive cleanup, prompt transformation, credentials/network and usage costs remain disclosed.
- Holds distinguish missing compatibility/license grants, missing or truncated generated files, dynamic external FULI/MAA/llama/converter/tmax/Python artifacts, auth-gateway loopback trust override and persistent Electron ASAR modification. Chapter Whale's pinned MIT LICENSE conflicts with the GPL package/README scope. Wensu/Webrain are official MCP wrappers; Juzi preset-unlock is a no-op configuration package, and its model badge is archived. Twelve versionless evaluation fixtures deliberately skip an exact-version npm lookup. No missing capture is treated as proof of remote absence.
- Numeric repository IDs were verified for all 64 new keys. Redirect aliases preserve AxoraSecurity/agentguard and BotHarness/DeepSeekBot retained catalog identities. Every new ledger source is a 40-character commit.
- Discovery [45506648151](https://github.com/coolbat/awesome-dsh-plugins/actions/runs/45506648151) is partial: 5 queries, 60 repositories, 93 manifests and 3 oversized-response errors (stablyai/orca, MichelKerkmeester/skilled-agent-harness_spec-driven-loops, Dicklesworthstone/flywheel_connectors). Attempt watermark 2026-11-24T23:04:06.443Z; last successful watermark 2026-11-22T11:58:10.872Z. Valid results retained; discovery is incomplete.
- Node 22.23.1 local gates passed: npm run check (125 tests plus data/docs/types/format), complete-ledger validation, git diff --check and NEXT_PUBLIC_SITE_URL=https://dshplugin.net npm run build. Export: 10870 static pages, 54356 files, 796277181 bytes. Frozen candidate JSON matches semantically. This exceeds the historically observed 20000-file ceiling; the current provider limit and fresh preview failure cause remain unverified. See [gate evidence](../reports/review/2026-11-25-gates.json). Existing tests change only counts and the frozen source identity.
- Release remains gated: current read-only Cloudflare API returns 401; provider configuration, current file limit and exact production-commit CI-before-deploy dependency cannot be certified. Old-head preview failure is not fresh-head evidence. No merge, production deployment, retry or rollback is authorized by a preview result alone.
- Production HTTP reads for existing main: root/plugins/review 200 and /en/ 301 to /. Online IDs match main's 1709 catalog entries (1020 reviewed, 688 held, 1 excluded), not this unmerged audit branch.
- See [daily evidence](../reports/review/2026-11-25.json), [production HTTP evidence](../reports/review/2026-11-25-production-http.json), [release preflight](../reports/review/2026-11-25-release-preflight.json) and the local gate report. Static review does not prove runtime safety or compatibility.


## 2026-11-24 — Daily fixed-source review

- Beijing Tuesday; no weekly reconciliation is due. Isolated codex/review-new-candidates-20261124 continues audit 7be70099d8b53d513ec172512dcd9380943c1159 and contains origin/main 6dee785987fb983e4d585afd95abc155d112e3ab. The original dirty checkout and its two untracked m40 files remain untouched.
- Frozen PR #2: 8f091de54e5066e47ebc27c923c17bd471fc649c. Queue 10269 = 1654 already-listed + 8550 ready + 65 discovery-held. Processed 98 fresh identities (54 new keys, 44 changed commits), reusing 8452 exact decisions. Fresh dispositions: 11 catalog-reviewed, 33 catalog-held, 16 duplicate/superseded, 16 source-conflict, 20 example/fixture/archive and 2 non-plugin; unavailable/catalog-excluded/structural-rejected 0. Pending 0.
- Full ledger: 8550 = 429 catalog-reviewed + 2547 catalog-held + 2677 duplicate + 1813 source-conflict + 688 fixture + 284 non-plugin + 105 unavailable + 3 catalog-excluded + 4 structural-rejected. Catalog: 5398 = 1575 reviewed + 3818 held + 5 excluded. All previous 5354 catalog snapshots are unchanged, and reused exact decisions retain original dates; duplicates do not re-certify retained snapshots.
- Admissions: Question Note, Prompt Predict, Coreutils Bash, Empty Turn Guard, Liquid Glass, A6 Failover, Context Detail, Greeting Bubble, Oh My DSH Fleet, AI Wiki and MinerU. Fixed manifests/patches, repository/package license scope, documented npm or Git/local installation identity, versioned DSH baselines and literal module closure were inspected. Question Note timeouts are not approvals; Prompt Predict fails closed without host request rejection; Coreutils uses the host sandbox outside danger-full-access; Failover restricts local requests and external control origins; Fleet uses host-authenticated routes and workspace/ticket/revision checks; Wiki resolves real paths within the configured vault. MinerU uploads documents to a configured external service. Scheduling, subprocesses, model costs, credentials and writes remain capabilities requiring runtime judgment.
- Holds distinguish license/install/compatibility gaps, absent build artifacts, bounded large clients, external Python/browser/native companions, raw HTTP mutation admission and unattended execution policy. Changes, 4quadrant Todo, ModelShare, Memory Vault and Git Bar require stronger authorization-boundary evidence. Whale Dream documents unresolved artwork redistribution scope rather than an absent license. Fleet's full 406251-byte client and eleven-file module closure were recovered, so an initial bounded-capture hold was removed; Media Skin's absent types.js reference is JSDoc-only, while its versioned compatibility gap remains.
- SoduWork's private gateway package and Codex-use's root patch compose official plugins without their own native entry and are non-plugin records. Agent Browser's TICKET-001 probe is a fixture. Every fresh manifest and same-commit patch was captured and matched, all 68 numeric repository identities match, and renamed repository aliases were checked. All ready commits are 40 hex characters with unique keys. No candidate package, code, lifecycle hook, test, installer, binary, browser, server, Python environment, MCP server, native helper or third-party candidate subprocess was executed.
- Discovery [45301596575](https://github.com/coolbat/awesome-dsh-plugins/actions/runs/45301596575) is partial: 5 queries, 60 repositories, 49 manifests and one stablyai/orca response exceeding 5000000 bytes. Attempt watermark 2026-11-24T01:00:05.772Z; last successful watermark 2026-11-22T11:58:10.872Z. Valid results are retained; review completion does not imply complete discovery.
- Node 22.23.1 local gates passed: npm run check (125 tests, data/docs/types/format), complete-ledger validation, git diff --check and NEXT_PUBLIC_SITE_URL=https://dshplugin.net npm run build. Export: 10808 static pages, 54046 files and 791697642 bytes; frozen candidate JSON matches semantically. This exceeds the historically authenticated 20000-file Pages ceiling; current API 401 prevents confirming the current limit or attributing any fresh preview failure to that ceiling. See [gate evidence](../reports/review/2026-11-24-gates.json). Existing test changes are limited to counts and the frozen source identity.
- Release requires this exact audit head's quality and Cloudflare preview SUCCESS, CLEAN state, unchanged PR #2 and verified production CI-before-deploy ordering. Cloudflare read API returned 401; current provider configuration/deployment and production gate remain unverified. Previous preview results are not today's release evidence. Production read-only HTTP independently matches main's old 1709 records (1020 reviewed, 688 held, 1 excluded): /, /plugins/ and /review/ return 200; /en/ returns 301. No merge or production release is claimed.
- See [daily evidence](../reports/review/2026-11-24.json), [production HTTP evidence](../reports/review/2026-11-24-production-http.json) and [release preflight](../reports/review/2026-11-24-release-preflight.json). Static review does not prove runtime safety or compatibility.

## 2026-11-23 — Daily fixed-source review and Monday reconciliation

- Beijing Monday. Isolated codex/review-new-candidates-20261123 continues audit e6de73e34fd2e07846f42c301d8e366a064eadf3 and contains origin/main 6dee785987fb983e4d585afd95abc155d112e3ab. The original dirty checkout and its two untracked m40 files are preserved.
- Frozen PR #2: 59135e06d900f1fb581177c8041c67210266f939. Queue 10214 = 1654 already-listed + 8496 ready + 64 discovery-held. Processed 199 fresh identities (119 new keys, 80 changed commits), reusing 8297 exact decisions. Fresh dispositions: 6 catalog-reviewed, 61 catalog-held, 70 duplicate/superseded, 22 source-conflict, 39 example/fixture/archive and 1 non-plugin; unavailable/catalog-excluded/structural-rejected 0. Pending 0.
- Full ledger: 8496 = 419 catalog-reviewed + 2518 catalog-held + 2673 duplicate + 1807 source-conflict + 684 fixture + 283 non-plugin + 105 unavailable + 3 catalog-excluded + 4 structural-rejected. Catalog: 5354 = 1564 reviewed + 3785 held + 5 excluded. Previous 5287 catalog snapshots are unchanged; reused decisions retain their original dates. Duplicate decisions do not re-certify retained snapshots.
- Admissions: Corpora Editor, Archived Session Delete, Codemod, Xinyu Token Rate, Context Graph and Power Menu. Fixed manifests/patches, native entries, repository/package license scope, npm or documented Git/local identity and versioned DSH declarations were checked. Corpora Save writes files through a terminal; archived-session deletion is permanent; Context Graph stores conversation-derived data and calls configured models; Power Menu terminates/relaunches Windows desktop processes. These capabilities were not exercised. Xinyu and Prompt Polish have versioned README baselines despite missing DSH peers; Prompt Polish remains held for licensing only.
- Holds distinguish generated entry/package mapping, bounded client capture, native/Python companions, missing licenses and versioned host contracts, and HTTP or execution-policy boundaries. Git Assistant checks Host/Sec-Fetch-Site without establishing socket/credential admission; Container Manager's header-based fallback and Live Markdown's lexical path checks need stronger boundary evidence. Permission Plan remembers keywords for auto-approval; GitHub Bot can set approval policy to never in CI; Cron automatically installs newer Git source. Famling's PolyForm code and CC-BY-NC-SA art licenses exist, but the notice leaves earlier CC0 per-file provenance external/incomplete; it is not labeled license-absent.
- Scaffold's root is explicitly a shared library with an empty patch: non-plugin. Its placeholder package is a template. Eval is a real native plugin, not a fixture merely because its path contains eval; its exact npm gitHead differs and it remains source-conflict. JetHub Mobile's manifest/patch name, advertised npm target and upstream Gitee install are not reconciled. Intelli Search and Research Harness include native modules alongside official presets and are not classified as pure wrappers. The web-replica root explicitly describes a reusable project template and its embedded replica preset, so its fixture disposition is retained.
- All 199 fresh manifests and same-commit patch files were captured; all 100 repository numeric identities match. Verified aliases preserve AI Background Screen, Better Wishing, DeepSeekBot, Mochi Fish and clean-plugin identity. npm metadata returned 200/404 except the invalid Scaffold template placeholder, whose 405 is recorded without claiming package absence. All ready commits are 40 hex characters and keys are unique.
- Discovery [45066150167](https://github.com/coolbat/awesome-dsh-plugins/actions/runs/45066150167) is partial: 5 queries, 60 repositories, 115 manifests and one response exceeding 5000000 bytes (stablyai/orca). Attempt watermark 2026-11-22T20:23:31.961Z; last success 2026-11-22T11:58:10.872Z. Valid results are retained; complete review coverage does not imply complete discovery.
- Weekly reconciliation compares main, PR #2, prior/current audit and all open review PRs #28/#33/#35, including six data/README files. Main: queue 3152, own ledger 1517, catalog 1709 (1020/688/1). PR #2 retains main's historical ledger/catalog; 7410 latest-ready identities are absent from that old ledger, not missing from the current audit. Prior audit: queue 10095, ledger 8377, catalog 5287. Current audit covers all 8496 ready identities. PR #33: catalog 1710 (1021/688/1), with Version Guard marked reviewed despite unknown compatibility. PR #35: catalog 1709, changing Gacha Calendar source independently. Both contributor PRs require their own review and have no head checks; neither is authorized for automatic merge here. No duplicate key/catalog id/repository, non-40-character source, own-snapshot ledger/catalog mapping or generated README drift was found.
- Node 22.23.1 local gates passed: npm run check (125 tests plus data/docs/types/format), complete-ledger validation, git diff --check and NEXT_PUBLIC_SITE_URL=https://dshplugin.net npm run build. Export: 10720 static pages, 53606 files and 785250742 bytes; frozen candidates match semantically. This exceeds the historically authenticated 20000-file Pages ceiling, while current API 401 prevents certifying the current limit or attributing a fresh preview failure to it. See [gate evidence](../reports/review/2026-11-23-gates.json); only count/source expectations change in existing tests. No candidate package, hook, test, installer, binary, browser, server, Python environment, MCP server, native helper or candidate subprocess was executed.
- Release requires this audit head's quality and Cloudflare preview SUCCESS, CLEAN state, unchanged PR #2 and a verified production CI-before-deploy dependency. Cloudflare read API returns 401; current provider configuration/deployment and the production gate are unverified. Previous preview results are not today's release evidence. Production HTTP independently matches main's old 1709 records (1020 reviewed, 688 held, 1 excluded): /, /plugins/, /review/ return 200; /en/ returns 301. No production release is claimed.
- Next week: restore provider read access and resolve export capacity plus the same-production-commit CI gate through separately scoped infrastructure work; review PR #33 compatibility and PR #35's new source separately; investigate the oversized discovery query without discarding valid results. Do not work around these gates with local deployment, repeated publication or rollback.
- See [daily evidence](../reports/review/2026-11-23.json), [weekly reconciliation](../reports/review/2026-11-23-weekly.json), [production HTTP evidence](../reports/review/2026-11-23-production-http.json) and [release preflight](../reports/review/2026-11-23-release-preflight.json). Static review does not prove runtime safety or compatibility.

## 2026-11-22 — Daily fixed-source review

- Beijing Sunday; no weekly reconciliation is due. Isolated codex/review-new-candidates-20261122 continues audit 03b4b12c4aded0c9f393a76847bcef1d1da31a88 and contains origin/main 6dee785987fb983e4d585afd95abc155d112e3ab. The original dirty checkout and its two untracked m40 files are preserved.
- Frozen PR #2: 60745119865bac70ed9cef9f35e9c2ae57022d46. Queue 10095 = 1654 already-listed + 8377 ready + 64 discovery-held. Processed 160 fresh identities (70 new keys, 90 changed commits), reusing 8217 exact decisions. Fresh dispositions: 3 catalog-reviewed, 36 catalog-held, 48 duplicate/superseded, 17 source-conflict, 54 example/fixture/archive and 2 non-plugin; unavailable/catalog-excluded/structural-rejected 0. Pending 0.
- Full ledger: 8377 = 415 catalog-reviewed + 2462 catalog-held + 2635 duplicate + 1791 source-conflict + 678 fixture + 284 non-plugin + 105 unavailable + 3 catalog-excluded + 4 structural-rejected. Catalog: 5287 = 1558 reviewed + 3724 held + 5 excluded. Previous 5248 catalog snapshots are unchanged; reused decisions retain their original dates. Duplicate decisions do not re-certify retained snapshots.
- Admissions: Deep Projects, Quota Resume and OpenCode Go Usage Monitor. Fixed manifests/patches, native entries, repository/package license scope, npm or documented Git identity and versioned DSH declarations were checked. Deep Projects exposes shared project filesystem and memory operations, not a per-agent sandbox. Quota Resume can schedule repeated same-session model requests and unlimited probes. OpenCode Go Usage Monitor resolves host credentials and returns normalized usage under a shared loopback-user boundary; its upstream endpoint can be overridden by environment. These capabilities remain explicit and were not exercised.
- Holds distinguish evidence gaps: Data Backup, Appearance Media, Feeling, PhotoPicker and FollowUp have no established owner-admission boundary on inspected raw write/model routes. Handover's session-consent mechanism does not establish admission for its raw fallback consent/deployment routes. Computer Replacer defaults to danger-full-access; Purge variants change host policy and hooksDenyBypass. OpenSpec Flow's approvedBy:user field is not an independent approval receipt. Other holds retain missing versioned compatibility, license grants, npm/source identity or complete generated/native companion mapping. SEE LICENSE IN LICENSE resolves to MIT for Data Backup; Notify has a versioned README compatibility claim. Neither is held on those resolved grounds.
- DaVinci Console is explicitly a DEMO fixture. Numes only configures the official provider and requires a separate proxy, so it is non-plugin. The Offscreen Android root is a wrapper distinct from its native child packages. BotHouse desktop-pet mounts the upstream dsh-pet name instead of its own package and remains source-conflict; the separate role-journal is a native held record. Archive caps for BotHouse and bounded large-client captures are recorded as evidence limitations, not source unavailability.
- All 160 fresh manifests and same-commit patch files were captured; all 72 fresh repository numeric identities match. Renames for automagik-si, DS-Bot, Offscreen Android and clean-plugin retain numeric identity. Exact-version npm requests returned definitive 200/404; no transient error became package absence. All ready commits are 40 hex characters and keys are unique.
- Discovery [44944691612](https://github.com/coolbat/awesome-dsh-plugins/actions/runs/44944691612) is partial: 5 queries, 60 repositories, 135 manifests and 3 responses exceeding 5000000 bytes (stablyai/orca, BerriAI/litellm, clanker25/agentic-awesome-skills). Attempt watermark 2026-11-21T20:09:08.950Z; last success 2026-11-15T11:29:16.938Z. Valid results are retained; complete review coverage does not imply complete discovery.
- Node 22.23.1 local gates passed: npm run check (125 tests plus data/docs/types/format), complete-ledger validation, git diff --check and NEXT_PUBLIC_SITE_URL=https://dshplugin.net npm run build. Export: 10586 static pages, 52936 files and 775657587 bytes. Frozen candidates match semantically. The local file count exceeds the historically authenticated 20000-file Pages ceiling; current API 401 prevents certifying the current limit or identifying the cause of any fresh preview failure. See [gate evidence](../reports/review/2026-11-22-gates.json). Only count/source expectations change in tests. No candidate package, hook, test, installer, binary, browser, server, Python environment, MCP server, native helper or candidate subprocess was executed.
- Release requires fresh exact-head quality and Pages preview SUCCESS, CLEAN state, unchanged PR #2 and verified production deployment authorization gates. Current Cloudflare API returns 401, leaving current canonical deployment/configuration and production same-commit CI-before-deploy dependency unverified. Earlier preview failures are not today's result. Read-only HTTP confirms root/plugins/review 200 and /en/ 301 to /. Public plugin identities (1020) and held/excluded evidence identities (689) exactly match unchanged main's 1709 records; the review index has no snapshot-date string. See [HTTP evidence](../reports/review/2026-11-22-production-http.json). No merge or production release is claimed.
- See [source evidence](../reports/review/2026-11-22.json) and [release preflight](../reports/review/2026-11-22-release-preflight.json). Static review does not prove runtime safety or compatibility.

## 2026-11-21 — Daily fixed-source review

- Beijing Saturday; no weekly reconciliation is due. Isolated codex/review-new-candidates-20261121 continues audit 8383d45678bf79e1386a97be73c2e407d1c08941 and contains origin/main 6dee785987fb983e4d585afd95abc155d112e3ab. The original dirty checkout and its two untracked m40 files are preserved.
- Frozen PR #2: db72a405289e4c94d5785fc91c623bd3d6db4a51. Queue 10018 = 1654 already-listed + 8307 ready + 57 discovery-held. Processed 148 fresh identities (87 new keys, 61 changed commits), reusing 8159 exact decisions. Fresh dispositions: 8 catalog-reviewed, 33 catalog-held, 51 duplicate/superseded, 16 source-conflict, 29 example/fixture/archive and 11 non-plugin; unavailable/catalog-excluded/structural-rejected 0. Pending 0.
- Full ledger: 8307 = 413 catalog-reviewed + 2431 catalog-held + 2618 duplicate + 1782 source-conflict + 668 fixture + 283 non-plugin + 105 unavailable + 3 catalog-excluded + 4 structural-rejected. Catalog: 5248 = 1555 reviewed + 3688 held + 5 excluded. Previous 5207 catalog snapshots are unchanged; reused decisions retain their original dates. Duplicate decisions do not re-certify retained snapshots.
- Admissions: AdsPilot, Date Model, Search Everything, Split Chat, Hindsight Manager, CC Dream Memory, Workflow Canvas and EGM. Fixed manifests/patches, native entries, repository/package license scope, npm or documented Git/local identity and versioned DSH declarations were checked. Date Model changes a prompt/display identity, not the actual inference provider. Search Everything uses a shared loopback boundary; CC Dream uses loopback Host/address, a process token and same-origin writes. Hindsight checks Connection admission. EGM includes native reviewer guards in addition to a preset and preserves upstream Apache notices.
- Holds preserve concrete evidence gaps. Push Hub, Prompt Lab, Lingcao Garden and Prompt Pilot have unresolved admission on inspected raw routes. Remote Host admits when its Connection service is absent and has a conflicting Cordis peer version. MCP Manager has GPLv3 README badges versus an MIT package declaration; its npm lookup failed at TLS, which is not evidence of package absence. Deepseek Design uses a restricted source-available license and missing generated entries. Huixiang can launch an out-of-package health script. ACP Resume defaults its bundle to permission allow, and YS Pojia modifies host/preset execution policy. Generated/native companion mappings and bounded large clients remain explicit holds, not demonstrated exploits.
- Axotopia has both pure official-plugin presets and a custom mdpdf module: eight pure compositions are non-plugins, while legal-financial-consul represents the native bundle and is held for companion mapping. Its MIT license is scoped to the selected directory, as is Markdown Diff's nested MIT license. Wishcoder and Ouroboros's external Python MCP configuration are non-plugins. Second Screen's discovery-only private root is not the install target; screen/ is evaluated separately. All 71 repository numeric identities match. Visual Browser's transient raw failure was recovered and not classified unavailable. Source conflicts, fixtures and other duplicates retain their specific evidence. All ready commits are 40 hex characters and keys are unique.
- Discovery [44818586696](https://github.com/coolbat/awesome-dsh-plugins/actions/runs/44818586696) is partial: 5 queries, 60 repositories, 91 manifests and 1 response exceeding 5000000 bytes (stablyai/orca). Attempt watermark 2026-11-20T21:15:03.046Z; last success 2026-11-15T11:29:16.938Z. Valid results are retained; complete review coverage does not imply complete discovery.
- Node 22.23.1 local gates passed: npm run check (125 tests plus data/docs/types/format), complete-ledger validation, git diff --check and NEXT_PUBLIC_SITE_URL=https://dshplugin.net npm run build. Export: 10508 static pages, 52546 files and 769990680 bytes. Frozen candidate JSON matches semantically; the export exceeds the historically authenticated 20000-file Pages ceiling, but current API 401 prevents checking the current limit or attributing a fresh preview failure to it. See [gate evidence](../reports/review/2026-11-21-gates.json). Only count/source expectations change in tests. No candidate package, hook, test, installer, binary, browser, server, Python environment, MCP server, native helper or candidate subprocess was executed.
- Release requires fresh exact-head quality and Pages preview SUCCESS, CLEAN state, unchanged PR #2 and verified production deployment authorization gates. Current Cloudflare API returns 401, leaving current canonical deployment/configuration and production same-commit CI-before-deploy dependency unverified. Earlier preview failures are not today's result. Read-only production HTTP matches main's 1709 records (1020 reviewed, 688 held, 1 excluded): /, /plugins/ and /review/ return 200; /en/ returns 301. No merge or production release is claimed.
- See [source evidence](../reports/review/2026-11-21.json) and [release preflight](../reports/review/2026-11-21-release-preflight.json). Static review does not prove runtime safety or compatibility.

## 2026-11-20 — Daily fixed-source review

- Beijing Friday; no weekly reconciliation is due. Isolated codex/review-new-candidates-20261120 continues audit 1f545343bf8e86e81cc375b6781e4d45569a12c3 and contains current origin/main 6dee785987fb983e4d585afd95abc155d112e3ab. The original dirty checkout and its two untracked m40 files are preserved.
- Frozen PR #2: 8b56e56f0d59e90e1be755a985644220e2e775fd. Queue 9930 = 1654 already-listed + 8220 ready + 56 discovery-held. Processed 186 fresh identities (92 new keys, 94 changed commits), reusing 8034 exact decisions. Fresh dispositions: 12 catalog-reviewed, 24 catalog-held, 85 duplicate/superseded, 30 source-conflict, 34 example/fixture/archive and 1 unavailable; non-plugin/catalog-excluded/structural-rejected 0. Pending 0.
- Full ledger: 8220 = 406 catalog-reviewed + 2405 catalog-held + 2584 duplicate + 1774 source-conflict + 666 fixture + 273 non-plugin + 105 unavailable + 3 catalog-excluded + 4 structural-rejected. Catalog: 5207 = 1547 reviewed + 3655 held + 5 excluded. Previous 5171 catalog snapshots are unchanged; reused decisions retain their original dates. Duplicate decisions do not re-certify retained snapshots.
- Admissions: Subscription Agents, Welcome, Jira, Neural Thoughts, JP Vocab, Triage Desk, Better Python, TapeLab, Tool Discovery, Local Peak Cost, Diff Review and Session Search. Fixed manifest/patch, repository/package licensing, native entries, versioned DSH declarations and documented source installation were checked. README compatibility claims resolve several initial heuristic misses; Session Search's npm metadata has no gitHead, so only its documented fixed Git/local path is covered.
- Sensitive reviewed capabilities include external CLI accounts and explicit full-access delegation, Jira/Git mutations, host-approved Python installation, session-log reads and edited-file writes. Triage Desk prepare changes Git core.hooksPath; that hook was read only. Diff Review and Better Python document heuristic shell coverage, not universal security barriers. TapeLab is a real native educational simulation, not a template; its 649026-byte client was completely captured under a targeted 700 KB text bound.
- Holds retain concrete gaps. Chrome Use and Manga Workflow can continue when the host admission function is absent; Naming Translator uses only a constant custom header; Yany accepts missing Origin; Grok Buddy, Edit In Place and Read Aloud lack established admission on inspected raw routes. Weft's raw API and dynamically assembled runtime/app mapping remain unresolved; its archive timeout is not source absence, and native entries were recovered by fixed raw reads. Panorama's third-party notices explicitly leave visual-reference ownership and shader revision unresolved. Other holds preserve missing licenses, versioned contracts, generated entries or complete companion/client mapping. These are static evidence gaps, not demonstrated exploits.
- Rukazax's research/plugin-spike is a contract probe fixture, distinct from its production mobile package's npm identity conflict. All 73 fresh repository numeric identities were checked: 72 match; PBXC20H/DSH_Go_Purge and its pinned manifest return HTTP 404 through repository, raw and Contents checks. Aliases preserve numeric identities for Reactive Resume, dsh-web and clean-plugin, without legitimizing unrelated vendored source identities. Every available fresh manifest resolves its same-commit patch; all ready commits are 40 hexadecimal characters and keys are unique.
- Discovery [44620860803](https://github.com/coolbat/awesome-dsh-plugins/actions/runs/44620860803) is partial: 5 queries, 60 repositories, 160 manifests and 1 response exceeding 5000000 bytes (stablyai/orca). Attempt watermark 2026-11-19T21:39:09.659Z; last success 2026-11-15T11:29:16.938Z. Valid results are retained; complete review coverage does not imply complete discovery.
- Node 22.23.1 local gates passed: npm run check (125 tests plus data/docs/types/format), complete-ledger validation, git diff --check and NEXT_PUBLIC_SITE_URL=https://dshplugin.net npm run build. Export: 10426 static pages, 52136 files and 763895291 bytes; frozen candidate JSON matches semantically. The file count exceeds the historically authenticated 20000-file Pages limit; current API 401 prevents verifying the current limit or attributing a fresh preview failure to it. See [gate evidence](../reports/review/2026-11-20-gates.json). Only count/source expectations change in tests. No candidate package, hook, test, installer, binary, browser, server, Python environment, MCP server, native helper or candidate subprocess was executed.
- Release requires fresh exact-head quality and Pages preview SUCCESS, CLEAN state, unchanged PR #2 and verified production deployment authorization gates. Current Cloudflare API returns 401, leaving current canonical deployment/configuration and production same-commit CI-before-deploy dependency unverified. Earlier preview failures are not today's result. Read-only production HTTP matches main's 1709 records (1020 reviewed, 688 held, 1 excluded): /, /plugins/ and /review/ return 200; /en/ returns 301. No merge or production release is claimed.
- See [source evidence](../reports/review/2026-11-20.json) and [release preflight](../reports/review/2026-11-20-release-preflight.json). Static review does not prove runtime safety or compatibility.

## 2026-11-19 — Daily fixed-source review

- Beijing Thursday; no weekly reconciliation is due. Isolated codex/review-new-candidates-20261119 continues audit 527a28886d45e86089b5696988d3c98b9d56883f and contains current origin/main 6dee785987fb983e4d585afd95abc155d112e3ab. Original dirty checkout and its two untracked m40 files are preserved.
- Frozen PR #2: 525542665600aa11ce1f20928e9d21c9c779002a. Queue 9837 = 1654 already-listed + 8128 ready + 55 discovery-held. Processed 100 fresh identities (53 new keys, 47 changed commits), reusing 8028 exact decisions. Fresh dispositions: 13 catalog-reviewed, 25 catalog-held, 43 duplicate/superseded, 12 source-conflict, 4 example/fixture/archive, 2 non-plugin and 1 unavailable; catalog-excluded/structural-rejected 0. Pending 0.
- Full ledger: 8128 = 395 catalog-reviewed + 2389 catalog-held + 2538 duplicate + 1757 source-conflict + 664 fixture + 274 non-plugin + 104 unavailable + 3 catalog-excluded + 4 structural-rejected. Catalog: 5171 = 1535 reviewed + 3631 held + 5 excluded. Previous 5133 catalog entries are unchanged; reused decisions retain original dates. Duplicate decisions do not re-certify historical snapshots.
- Admissions: WSL Config, Aftermath, FireRed ASR, Bookshelf, Session Beautify, Rate Limit Guard, Vertex Argon, Session Tree, ProviderMux, Git Bash, Combinagents, Any Background and Model Provider Info. Fixed native manifests/patches, repository/package license scope, versioned DSH declarations, committed modules and npm or documented Git/local installation identities were checked. Native model downloads, credentials, broad filesystem monitoring, external gateways and shell execution are explicitly recorded capabilities, not runtime-verified promises.
- Holds preserve compatibility, installation, license, artifact and authorization gaps. Prompt Polish, Session Trash, Prompt Smith, Background Switcher and Web Search Lite rely on Host/Origin fences without an established owner boundary. Code Viewer conditionally skips unavailable authorizeIndex. File Trace/Input History update endpoints use a literal click header and can launch pnpm. Resource Monitor serves its mutation token through an unadmitted dashboard GET. Compaction's direct session mutations use passthrough codecs without established per-session resource authorization. These are static evidence gaps, not demonstrated exploits.
- Scheduler, Persona Hub and DSH Memory expose generated entries absent at fixed raw paths; Whale Soulmate has a generated client and unresolved complete companion mapping. Mesh, Whale and Persona archive timeouts are not treated as source absence. Mesh's large client capture remains partial. Evidence Ledger's selected package has its own MIT license despite an unresolved monorepo root license; its hold concerns admission of an absolute request-file root, not a falsely missing package license.
- WSL Kit and Zar Desktop only compose other packages and are non-plugins; Hello World is an explicit example fixture. Two lhh010 mirrors are exact-source duplicates of their canonical omdsh-dev repositories. All 71 fresh repository numeric identities were checked: 70 match; EricWang1358/dsh-web-studyhub and its fixed manifest return HTTP 404 through independent raw/Contents checks. automagik-si preserves automagik-dev's numeric identity and existing catalog mapping. Amasaki's manifest points to a placeholder OWNER repository and is source-conflict.
- Discovery [44401693599](https://github.com/coolbat/awesome-dsh-plugins/actions/runs/44401693599) is partial: 5 queries, 60 repositories, 62 manifests, 3 responses exceeding 5000000 bytes (stablyai/orca, AceVik/baylee, gmh5225/awesome-game-security). Attempt watermark 2026-11-18T21:27:56.728Z; last success 2026-11-15T11:29:16.938Z. Valid results are retained; complete review coverage is not complete discovery.
- Local Node 22.23.1 gates passed: npm run check (125 tests, data/docs/types/format), complete-ledger validation, git diff --check and NEXT_PUBLIC_SITE_URL=https://dshplugin.net npm run build. Export: 10354 static pages, 51776 files and 758533661 bytes; frozen candidate JSON matches semantically. This exceeds the historically verified 20000-file Pages ceiling; current API 401 prevents confirming the current provider configuration or attributing a future preview failure to that limit. See [gate evidence](../reports/review/2026-11-19-gates.json). Only count/source expectations change in tests. No candidate package, hook, test, installer, binary, browser, server, Python environment, MCP server, helper or candidate subprocess was executed.
- Release remains conditional on exact-head quality and Pages preview success, CLEAN merge state, unchanged PR #2 and verified production deployment authorization gates. Current Cloudflare API returns 401, so canonical deployment/build configuration and the production same-commit CI gate remain unverified. Previous preview results are not today's release evidence. Independently checked production matches main's 1709 records (1020 reviewed, 688 held, 1 excluded): /, /plugins/, /review/ return 200; /en/ returns 301. No production release is claimed by this audit.
- See [source evidence](../reports/review/2026-11-19.json) and [release preflight](../reports/review/2026-11-19-release-preflight.json). Static review does not prove runtime safety or compatibility.

## 2026-11-18 — Daily fixed-source review

- Beijing Wednesday; no weekly reconciliation is due. Isolated codex/review-new-candidates-20261118 continues audit a3e4a723e6de7aaf050e4fd678188e45e44c8e2a and contains current origin/main 6dee785987fb983e4d585afd95abc155d112e3ab. Original dirty checkout and its two untracked m40 files are preserved.
- Frozen PR #2: 7476fbc40c16f242fc0b9a70dc9f52abbd51e329. Queue 9784 = 1654 already-listed + 8075 ready + 55 discovery-held. Processed 98 fresh identities (57 new keys, 41 changed commits), reusing 7977 exact decisions. Fresh dispositions: 8 catalog-reviewed, 34 catalog-held, 22 duplicate/superseded, 19 source-conflict, 13 example/fixture/archive and 2 non-plugin; unavailable/catalog-excluded/structural-rejected 0. Pending 0.
- Full ledger: 8075 = 383 catalog-reviewed + 2369 catalog-held + 2526 duplicate + 1751 source-conflict + 663 fixture + 273 non-plugin + 103 unavailable + 3 catalog-excluded + 4 structural-rejected. Catalog: 5133 = 1522 reviewed + 3606 held + 5 excluded. Previous 5091 catalog entries are unchanged; reused decisions retain original dates. Duplicates do not re-certify historical snapshots.
- Admissions: Dream Wander, Config Profiles, Toolbox, Codex Model Picker, AI Dream, Image Slider, Silent Model Switch and Vault. Fixed native manifests/patches, license evidence, versioned DSH declarations, committed entry modules and documented Git/local installation identities were checked. Dream Wander npm metadata lacks gitHead, so only its documented source installation is covered. Toolbox installer scripts were read only; it wraps private slot registry behavior. Vault exports plaintext logs into workspaces and automatically restores them; these remain explicit risks.
- Holds record concrete compatibility, source/artifact, license and authorization gaps. Chat Sync, Qwen usage, Token Monitor and QQbot routes do not establish an owner boundary for absent-Origin requests. Disk Cleaner falls back to a caller-provided Host even for a non-loopback peer and accepts null Origin. Worklog Calendar exposes raw store mutations without an admission guard. Memory Astra62 probes accept arbitrary absolute/traversing file paths without an established workspace approval boundary. These are static observations, not demonstrated exploits.
- Two structural non-plugins: SoduWork gateway only configures official llm-pi-ai; Answer Me With HTML has an empty installer entry and mounts the official filesystem skill provider. The legacy chat migration payload is archived reference material; the selected composer package is held because its README explicitly says its private fork contract is unported. Diwen's root/package custom source-available license is present but restricts redistribution and covers a closed core; it is not described as missing or open-source verified.
- All 71 fresh repository numeric identities were checked: 70 match. YiDaWuYi/dsh-manga-workflow now resolves to 1462020874 while frozen identity 1461932927 and its fixed manifest return 404. This is source-conflict, not permission to substitute a same-name repository. Patrol's ssh.github.com:443 URL normalizes to its own repository; the initial parser artifact was corrected. LarryE135 export-ignores plugins/ from archives; raw fixed host/client files were recovered and omission was not treated as source absence.
- Discovery [44183673043](https://github.com/coolbat/awesome-dsh-plugins/actions/runs/44183673043) is partial: 5 queries, 60 repositories, 58 manifests, 1 oversized stablyai/orca response. Attempt watermark 2026-11-17T21:48:59.428Z; last success 2026-11-15T11:29:16.938Z. Valid results are retained; a complete review ledger does not imply complete discovery.
- Local Node 22.23.1 gates passed: npm run check (125 tests, data/docs/types/format), complete-ledger validation, git diff --check and NEXT_PUBLIC_SITE_URL=https://dshplugin.net npm run build. Export: 10278 static pages, 51396 files and 752791689 bytes; frozen candidates match semantically. This exceeds the historically verified 20000-file Pages ceiling, but current API 401 prevents re-certifying the provider limit or the cause of a future preview failure. See [gate evidence](../reports/review/2026-11-18-gates.json). Only count/source expectations change in tests. No candidate package, hook, test, installer, binary, browser, server, Python environment, MCP server, helper or candidate subprocess was executed.
- Release remains conditional on exact-head quality and Pages preview success, CLEAN merge state, unchanged PR #2 and production deployment authorization gates. Current Cloudflare API returns 401, so canonical deployment/build configuration and the production same-commit CI gate remain unverified. Previous preview success/failure is not today's release evidence. The independently measured current production HTTP snapshot matches main's 1709 records (1020 reviewed, 688 held, 1 excluded): /, /plugins/, /review/ return 200; /en/ returns 301. No production release is claimed by this audit.
- See [source evidence](../reports/review/2026-11-18.json) and [release preflight](../reports/review/2026-11-18-release-preflight.json). Static review does not prove runtime safety or compatibility.

## 2026-11-17 — Daily fixed-source review

- Beijing Tuesday; no weekly reconciliation is due. Isolated codex/review-new-candidates-20261117 continues audit 0a0b1b1ea8f38205c57d323358a16dc88ab2c466 and contains origin/main 6dee785987fb983e4d585afd95abc155d112e3ab. The original dirty checkout and both untracked m40 files remain untouched.
- Frozen PR #2: d22bcbc6bdc143b130ef4e151643b8d95167bb01. Queue 9727 = 1654 already-listed + 8018 ready + 55 discovery-held. Reviewed 168 new fixed identities (60 new keys, 108 changed source commits), reusing 7850 exact decisions. Fresh dispositions: 3 catalog-reviewed, 39 catalog-held, 50 duplicate/superseded, 10 source-conflict, 63 example/fixture/archive, 1 non-plugin and 2 unavailable; catalog-excluded/structural-rejected 0. Pending 0.
- Full ledger: 8018 = 375 catalog-reviewed + 2337 catalog-held + 2519 duplicate + 1742 source-conflict + 662 fixture + 273 non-plugin + 103 unavailable + 3 catalog-excluded + 4 structural-rejected. Catalog: 5091 = 1514 reviewed + 3572 held + 5 excluded. The 5049 previous catalog records remain unchanged; exact decisions retain original dates. Duplicate decisions do not re-certify retained source snapshots.
- Admissions: MAINFRAME Activity Analytics, Session Title Tools and DocsMint. Each has fixed native manifest/patch, repository/package license evidence, captured complete shipped native modules, a versioned DSH declaration and a source installation mapping. MAINFRAME's standard-library packager stages declared files without package scripts; it was read, not run. DocsMint is reviewed for its documented local package path; npm gitHead is absent and npm artifact correspondence is not certified. Activity timing, session/model operations and OAuth document writes remain material capabilities.
- Holds preserve specific compatibility, license/media scope, installation and build/companion artifact gaps. Large clients remain bounded captures where explicit recovery was insufficient. Caidazi's 413424-byte client and Our Imagen's 568241-byte client were fully recovered; they are not held for truncation. Caidazi's public npm/release source mapping and Our Imagen's remote Python/model companions remain unresolved.
- Authority/execution holds are source observations, not demonstrated exploits: Project Teams setup accepts command checks and verify.js uses cmd.exe /c or /bin/sh -c despite documentation describing argument-array execution; Space Approve's approval keydown path lacks event.isTrusted; Butler permits a null browser-admission result. Text Translator's plaintext-key route permits absent Origin within its loopback fence; Compaction Weave, Web Search and Session Matrix also lack independently established owner boundaries for their described surfaces.
- Structural decisions: Cyua's private dev/verification probe declares itself a temporary DOM observer, so is a fixture; AST MCP Server's patch solely mounts the official DSH MCP client to launch its stdio CLI, so is non-plugin. Toolkit fixture/example trees remain fixtures rather than independent plugins. All 72 fresh repository numeric identities were checked: 70 match; 1-Vast/dsh-strong-inference and Sparkmolishang/Deep-Sea-Tides return repository and fixed raw/Contents manifest HTTP 404, confirming unavailable. Verified aliases preserve numeric identity.
- Discovery run [43974629897](https://github.com/coolbat/awesome-dsh-plugins/actions/runs/43974629897) partially failed: 5 queries, 60 repositories, 133 manifests and two responses exceeding 5000000 bytes (stablyai/orca and gmh5225/awesome-game-security). Last attempted watermark 2026-11-16T22:55:51.551Z, last success 2026-11-15T11:29:16.938Z. Valid partial results are retained; discovery is incomplete.
- Local Node 22.23.1 gates passed: npm run check (125 tests plus data/docs/types/format), complete-ledger validation, git diff --check and NEXT_PUBLIC_SITE_URL=https://dshplugin.net npm run build. Frozen candidate JSON is semantically identical. Export contains 50976 files and 746639772 bytes, above the historically authenticated 20000-file Pages ceiling; current API 401 prevents refreshing the limit or certifying the cause of any new preview failure. Tests only update current counts/source expectations. Original checkout status, binary diff and untracked-file hashes were verified unchanged.
- Source PR #2 quality is action_required (43975015684), with Pages SUCCESS 6bd4650d-c5eb-4f2e-8109-ddb6fc948f7c. Previous PR #28 head has quality SUCCESS and Pages FAILURE; this update requires its own exact-head results. Current Cloudflare provider/canonical deployment and the same-production-SHA CI-before-deploy dependency are unverified because API reads return 401. No merge or production release is authorized while those gates remain unresolved.
- Read-only production checks return 200 for root/plugins/review and 301 for /en/ to /. Public plugin URLs (1020) and held/excluded review URLs (689) match unchanged main's 1709 catalog records, not this 5091-record audit. The review index does not expose a snapshot-date string; identity/count sets are checked separately.
- Evidence: [static audit](../reports/review/2026-11-17.json), [local gates](../reports/review/2026-11-17-gates.json), [release preflight and HTTP](../reports/review/2026-11-17-release-preflight.json). No candidate code, hook, test, installer, binary, browser, server, Python environment, native helper or MCP server was executed. Static review does not prove runtime safety or compatibility.

## 2026-11-16 — Daily fixed-source review and weekly reconciliation

- Beijing Monday. Isolated codex/review-new-candidates-20261116 continues audit 4f6005eff6f9fbdfc186197091b890669cdd3ec3 and contains origin/main 6dee785987fb983e4d585afd95abc155d112e3ab. Original user edits and both untracked m40 files are preserved.
- Frozen PR #2: 361e7259c0768ccfa5cb451b9adcb59c3d92ab21. Queue 9667 = 1654 already-listed + 7958 ready + 55 discovery-held. Processed 188 fixed identities (124 new keys, 64 changed commits), reusing 7770 exact decisions. Fresh dispositions: 12 catalog-reviewed, 43 catalog-held, 45 duplicate/superseded, 50 source-conflict, 36 fixture/template/archive, 1 non-plugin, 1 unavailable; structural-rejected/catalog-excluded 0. Pending 0.
- Full ledger: 7958 = 372 catalog-reviewed + 2306 catalog-held + 2502 duplicate + 1739 source-conflict + 657 fixture + 274 non-plugin + 101 unavailable + 3 catalog-excluded + 4 structural-rejected. Catalog: 5049 = 1511 reviewed + 3533 held + 5 excluded. All 4994 prior catalog records remain unchanged, with original dates retained for exact reused decisions. Duplicate decisions do not re-certify old catalog snapshots.
- Admissions: Agent Browser, AGY BG, STL Viewer, Scheduled Message, Project Anchor, GLM Quota, Pure Mode, Info Check, Plug Store, LLM Resilience, Web Fallback Chain and Token Effi. Fixed native manifest/patch, complete captured shipped entries and literal relative modules, MIT repository/package evidence, npm gitHead or own-Git identity, and versioned DSH declarations were checked. Browser and store capabilities include downloads, credentials, package installation and subprocesses; scheduler can send later messages; model/search fallback may repeat billable/external requests. No safety guarantee is inferred from those checks. The three prepublishOnly hooks were read but never run.
- Holds retain specific compatibility, licensing, install/artifact and authority gaps. Research Suite ATTRIBUTION explicitly excludes copied third-party skill originals from MIT and says many have no declared license. Modpack Kit's fixed LICENSE establishes PolyForm Noncommercial 1.0.0; the collector's unresolved repository label was corrected, while missing versioned host evidence remains held. Sub2API's credential/billing HTTP surface uses socket loopback without an established user/origin binding. Toolchain Manager's action route accepts absent or same-site Sec-Fetch-Site. These are unresolved static boundaries, not demonstrated exploits.
- Generated/bounded artifacts and companions remain held where source correspondence is incomplete: personal agents' missing dist outputs, native screenshot/window/voice helpers, separate vault/Windows-MCP/rtk/rummage executables, runtime-generated official ui-chat replacement, and oversized Pixiv/Time Desk/Purge clients. Xinlan's archive exceeded 25 MB, but its fixed raw host/client/README were recovered; the source is not marked unavailable. Artwork/package scope remains unresolved. No omitted binary is reported missing merely because the archive reader only retains text.
- Structural corrections: Origin's own module is a no-op around the official Python MCP bridge (non-plugin); My Bench renders only a title and placeholder text (fixture); ncepu's @demo notebook is generated starter demo_output (fixture rather than source-conflict). All 100 fresh repository identities were queried; 99 match and Policturn/dsh-maomao-master returns repository/fixed manifest HTTP 404, confirmed through the Contents API. Verified aliases retain numeric identity.
- Weekly reconciliation compares main, frozen PR #2, prior/current audit and all other open audit PRs (#32, #33, #35), across candidates, snapshot, ledger, catalog and both READMEs. No duplicate key/id/repository, missing ledger in its own snapshot, unresolved catalog mapping, non-40 source commit or README drift was found. Latest-ready identities lacking an exact decision: current audit 0, prior audit 188, main/PR #2/#32/#33/#35 each 6870. PR #2 deliberately carries its old main review ledger; this is not evidence that its latest queue has been reviewed.
- Three-way count comparison: main has queue 3152 (1618/1517/17), ledger 1517, catalog 1709 (1020/688/1). PR #2 has queue 9667 (1654/7958/55), but still ledger 1517/catalog 1709. Current audit has queue 9667, complete ledger 7958 and catalog 5049 (1511/3533/5). PR #33 alone has catalog 1710 (1021/688/1); #32/#35 retain main's totals. Detailed disposition counts and immutable file hashes are in the weekly report.
- Other PRs remain separate: #32's Ultronen to Ultroncn rename was verified as repository id 1335515059, but its source update differs from the retained audit snapshot. #33 adds Version Guard with unknown compatibility; #35 changes Gacha Calendar's source. Their own fixed-source/compatibility acceptance is required. #32 and #35 quality runs are action_required with no successful preview check; #33 is CLEAN but its exact-head quality run failed and no preview success is present. CLEAN alone is not approval to merge, and none was created or updated by this task.
- Discovery latest run [43752177742](https://github.com/coolbat/awesome-dsh-plugins/actions/runs/43752177742) partially failed: 5 queries, 60 repositories, 92 manifests, one stablyai/orca response exceeding 5000000 bytes. Last successful watermark 2026-11-15T11:29:16.938Z, latest attempt 2026-11-15T19:24:05.102Z; PR #2 generatedAt matches that attempt. Valid results are retained; discovery is incomplete. A successful earlier run does not negate the latest partial failure.
- Node 22.23.1 local gates pass: npm run check (125 tests, validate/docs/types/format), complete ledger, git diff --check, and NEXT_PUBLIC_SITE_URL=https://dshplugin.net npm run build. Candidate JSON equals frozen PR #2 semantically. Export: 50556 files, 740636221 bytes, above the previously authenticated 20000-file Pages ceiling. Cloudflare API is currently 401; the older ceiling is not a current provider observation or proven cause of a new preview failure. Tests only update current count/source expectations.
- Source PR #2 remains UNSTABLE: Pages SUCCESS e075f436-347b-45bc-9eac-2d6576afcaf4, quality action_required run 43752370341 with zero jobs. Prior audit head 4f6005e has quality SUCCESS and Pages FAILURE; this update requires its own head checks. Current provider/canonical deployment and same-production-SHA quality-before-deploy dependency remain unconfirmed. No merge, production publish, rollback, local upload, workflow/provider/exporter or plan change is performed by this evidence update.
- Read-only production root/plugins/review return 200; /en/ returns 301 to /. Public plugin URL set 1020 and held/excluded evidence URL set 689 match unchanged main exactly, not the 5049-record audit. Next week: restore Cloudflare read access, resolve export capacity and production CI dependency through a separate reviewed release change, resolve action_required runs, separately review contributor PRs, and address discovery size-limit failures without dropping valid results.
- Evidence: [static audit](../reports/review/2026-11-16.json), [local gates](../reports/review/2026-11-16-gates.json), [weekly reconciliation](../reports/review/2026-11-16-weekly.json), [release preflight and HTTP](../reports/review/2026-11-16-release-preflight.json). No candidate code, hook, test, installer, browser, server, Python environment, native helper or MCP server was executed. Static review does not prove runtime safety or compatibility.

## 2026-11-15 — Daily fixed-source review

- Beijing Sunday; no weekly reconciliation is due. Isolated codex/review-new-candidates-20261115 continues audit 1d891c4d60b1271dc1a388e0e1e9bcd2feb4159b and contains unchanged origin/main 6dee785987fb983e4d585afd95abc155d112e3ab. The original dirty checkout and both untracked m40 files are preserved and hash-verified unchanged.
- Frozen PR #2: f51c13c303d0d975361ea2ca55d95d0ed3ba7a37. Queue 9543 = 1654 already-listed + 7834 ready + 55 discovery-held. Processed 201 fixed identities (92 new keys, 109 changed commits), reusing 7633 exact historical decisions. Fresh dispositions: 4 catalog-reviewed, 45 catalog-held, 78 duplicate/superseded, 47 fixture/template/archive, 24 source-conflict, 2 non-plugin and 1 unavailable; structural-rejected/catalog-excluded 0. Pending 0.
- Full ledger: 7834 = 361 catalog-reviewed + 2269 catalog-held + 2475 duplicate + 1699 source-conflict + 649 fixture + 274 non-plugin + 100 unavailable + 3 catalog-excluded + 4 structural-rejected. Catalog: 4994 = 1499 reviewed + 3490 held + 5 excluded. All 4945 prior catalog snapshots are unchanged; reused exact decisions retain their original dates. Duplicates do not re-certify retained older source snapshots.
- Admissions: Claude Style Deepseek, Weather Badge, Sidebar Shelf and Open at Last Input. Each has a fixed native manifest/patch and captured shipped host/client matching the archive, repository/package MIT evidence, a documented own-Git install and a versioned DSH declaration in manifest or README. All have no lifecycle hooks. Weather discloses external weather/geocoding/IP providers and coordinate egress; the UI plugins depend on host DOM/slot contracts. Optional installers and upstream runtime-test claims are not runtime evidence from this review.
- Holds preserve specific license, compatibility, installation/artifact and authority gaps. Cleaner accepts deletion ids from the model; conversational approval is described but a distinct receipt tied to those ids is not established. SSH Workbench, remote phone/WeChat bridges, owner-cookie Desktop Web, TTS key/streaming paths and shared-memory collection require fuller authority evidence. Jarvis, Enhanced Prompt, Topic Graph, Approval Mode and archive cleanup lack complete repository/package license grants; OPC Xuanji explicitly reserves all rights. Boot artwork statements conflict; Pet Mind explicitly requires checking third-party font rights. These are evidence gaps, not demonstrated exploits.
- Generated/companion holds include Mode Builder, native Windows Restart/Better Notice helpers, One-click New Session installer rewriting SCRATCH_DIR, TUI Skill MCP Panel, WeChat iLink and Inspiration Wall's bounded generated client. LoopForge is a real native DSH command/tool bridge that spawns project-local Python workflow code; archive timeout does not imply absence. Its fixed raw entry/README and Tool Mode's fixed raw TypeScript entry were retrieved, without executing them.
- Structural corrections: coder-lzh's localized hello badge is an explicit tutorial demo; M0reDr1nk's vinw bundle only configures the official MCP client with an author-local Python path; wbaxm2016's thin preset only composes official rows and loads a skill. They are respectively fixture, non-plugin and non-plugin. Test Pilot, archive-cleanup and Plugin Kit are substantive native plugins and were not excluded merely because of their names.
- Numeric repository identity was checked for all 91 fresh repositories: 90 match; panda11445/dsh-purge-go has repository, fixed raw manifest and Contents API HTTP 404. automagik-dev to automagik-si and FrozenYty/dsh-team-roster to dsh-team aliases preserve numeric identity. Conflicting fork/npm source mappings remain explicit source-conflict dispositions.
- Discovery run [43651120250](https://github.com/coolbat/awesome-dsh-plugins/actions/runs/43651120250) failed partially: 5 queries, 60 repositories, 79 manifests, 2 responses exceeding 5000000 bytes (Water-Run/deepseek-harness-uncensored and stablyai/orca). Last attempt 2026-11-14T23:02:13.508Z; last successful watermark 2026-11-11T07:47:45.104Z. Valid results are retained; discovery is incomplete.
- Local Node 22.23.1 gates pass: npm run check (125 tests, validate/docs/types/format), complete ledger, git diff --check and NEXT_PUBLIC_SITE_URL=https://dshplugin.net npm run build. Export contains 50006 files (732625174 bytes), beyond the previously authenticated 20000-file Pages ceiling. Current provider API returns 401, so the older limit is not a fresh provider observation or a proven explanation for a new preview failure. Candidate JSON matches frozen PR #2 semantically; tests only change count/source expectations.
- PR #2 remains MERGEABLE/UNSTABLE at the frozen head. Pages SUCCESS (498b9890-f8d3-4307-84b2-7f87111eb1c1) does not resolve quality run 43651329863 action_required with zero jobs. Prior audit PR #28 head 1d891c4d has quality SUCCESS and Pages FAILURE; this cumulative update requires its own exact-head checks. No merge is allowed until all gates are stable and successful.
- Current Cloudflare provider configuration/canonical deployment and same-production-SHA quality-before-deploy dependency remain unconfirmed (401). Read-only root/plugins/review HTTP 200 and /en/ HTTP 301 to / match unchanged main's 1709 records (1020 reviewed, 688 held, 1 excluded), not this 4994-entry audit. No production release, rollback, local upload, repeated production publish, workflow/provider/exporter or plan change is performed.
- Evidence: [static review](../reports/review/2026-11-15.json), [local gates](../reports/review/2026-11-15-gates.json), [release preflight and HTTP](../reports/review/2026-11-15-release-preflight.json). No candidate package, hook, plugin, test, installer, binary, browser, server, Python environment, MCP server, native helper or candidate subprocess was executed. Static review does not prove runtime safety or compatibility.

## 2026-11-14 — Daily fixed-source review

- Beijing Saturday; no weekly reconciliation is due. Isolated codex/review-new-candidates-20261114 continues audit 4522c6415d557f6424efbda00676c9e3d96223f6 and contains unchanged origin/main 6dee785987fb983e4d585afd95abc155d112e3ab. The original dirty checkout and both untracked m40 files are preserved and hash-verified unchanged.
- Frozen PR #2: a0484ad372d71a181324aace51d6e1aa1e0fff3b. Queue 9451 = 1654 already-listed + 7742 ready + 55 discovery-held. Processed 177 fixed identities (93 new keys, 84 changed commits), reusing 7565 exact historical decisions. Fresh dispositions: 1 catalog-reviewed, 42 catalog-held, 61 duplicate/superseded, 49 fixture/template/archive, 22 source-conflict, 1 non-plugin and 1 unavailable; structural-rejected/catalog-excluded 0. Pending 0.
- Full ledger: 7742 = 359 catalog-reviewed + 2235 catalog-held + 2446 duplicate + 1681 source-conflict + 643 fixture + 272 non-plugin + 99 unavailable + 3 catalog-excluded + 4 structural-rejected. Catalog: 4945 = 1495 reviewed + 3445 held + 5 excluded. All 4902 prior catalog snapshots are unchanged; reused exact decisions retain their original dates. Duplicates do not re-certify retained older source snapshots.
- Admission: Martincrea/dsh-aether-skin. Fixed manifest/patch and the complete native host/client relative closure match the archive. MIT repository/package evidence, README instructions cloning its own repository and selecting the local bundle, and a dsh-client-ui-theme 0.2.2-rc.1 contract are present. It applies theme tokens/overlays and localStorage preferences, without lifecycle hooks. The collector's narrow Git-install heuristic missed the two-step clone/local-bundle instructions; explicit manual evidence records that mapping.
- Holds record concrete licensing, versioned compatibility, install/artifact and authority gaps. Dutang and Bot Restart permit requests when host guards are absent; Agentrix and Sovereign register raw HTTP settings/policy routes without an established admission fence. Git Tree bounds cwd but does not establish admitted-peer ownership of the caller-selected session. QwenPaw permission writes resolve supplied session ids without checking the bridge-owned set. Constellation remote commands/credentials need owner-policy evidence. Daily Report has owner-only browser RPC and local-only summary defaults, but its model-facing tool reads profile-wide reports without a caller/session scope check, so remains held. These are static evidence gaps, not demonstrated exploits.
- Hero Theme's exact npm gitHead matches but generated lib outputs are absent from Git. Moki, Session Tools, Toolshed, Personal Agent and LAVS also need generated or companion artifact mapping. Personal Agent's primary native manifest is selected rather than a disabled browser companion. Chubby Whale's 3.1MB client is only partially captured and artwork has separate distribution terms. Baoyu's package license/NOTICE excludes Anthropic-derived materials from MIT and explicitly reports missing upstream licensing; the complete distributed scope remains held. External Python, model, browser, MCP and native companions were never executed.
- Structural distinctions: QwenPaw's credential probe is a diagnostic fixture; Feigo's media viewer explicitly retired on 2026-11-13; LAVS headless-resume is explicitly deprecated for old DSH releases. Codex CUA only exports an empty module and changes official configuration, so is non-plugin. Native Superpowers, the search adapter, WorkBuddy, EGM and LAVS integrations are not rejected merely because they use skills, MCP or preset composition.
- Numeric identity checks cover 75 repositories: 74 match, while LuisEduSouza/pi-archify-ptbr has repository and fixed-manifest 404 evidence and is unavailable. Every usable fresh manifest resolves its same-commit patch. All ready source commits have 40 hexadecimal characters and candidate keys are unique. Bounded archive omissions/timeouts do not prove remote absence; relevant raw source fallbacks and limits are recorded.
- Discovery run [43502242701](https://github.com/coolbat/awesome-dsh-plugins/actions/runs/43502242701) failed partially: 5 queries, 60 repositories, 90 manifests and 3 response-size errors (bojieli/OpenTallas, stablyai/orca and column-tax/tax-calc-bench exceed 5000000 bytes). Last attempt 2026-11-13T20:31:12.323Z; successful watermark remains 2026-11-11T07:47:45.104Z. Valid partial results are retained; discovery is incomplete.
- Node 22.23.1 local gates pass: npm run check (125 tests plus data/docs/type/format), complete-ledger validation, git diff --check and NEXT_PUBLIC_SITE_URL=https://dshplugin.net npm run build. Export: 9902 static pages, 49516 files, 725501737 bytes. This exceeds the historically authenticated 20000-file Pages ceiling, but the current API returns 401, so neither today's plan/limit nor the actual preview failure cause is certified. Candidate JSON semantically matches frozen PR #2. Test changes only advance counts/source expectations.
- PR #2 remains MERGEABLE / UNSTABLE: Pages 09ee9a01-53d9-40e0-92e0-ac805fcde95b SUCCESS, quality run 43502558633 action_required with zero jobs. Previous PR #28 head 4522c641 has quality SUCCESS and Pages FAILURE. The cumulative PR file set remains review data/docs/tests plus a prior mechanical validator allowance for the install lifecycle value. Updating PR #28 requires fresh checks on the new exact head; none of the old results can authorize a merge.
- Cloudflare API read is 401; current configuration/canonical production SHA and the same-production-commit CI-before-deploy dependency remain unconfirmed. Read-only HTTP at 2026-11-14T00:58:04.351Z returns 200 for root/plugins/review and 301 for /en/ to /. Public 1020 and evidence 689 URL sets exactly match main's 1709 records, not this 4945-entry audit. No merge, production release, rollback, local upload, workflow/provider/exporter or plan change is performed.
- Evidence: [static review](../reports/review/2026-11-14.json), [local gates](../reports/review/2026-11-14-gates.json), [release preflight and HTTP](../reports/review/2026-11-14-release-preflight.json). No candidate package, hook, plugin, test, installer, binary, browser, server, Python environment, MCP server, native helper or candidate subprocess was executed. Static review does not prove runtime safety or compatibility.


## 2026-11-13 — Daily fixed-source review

- Beijing Friday; no weekly reconciliation is due. Isolated codex/review-new-candidates-20261113 continues audit e9c2c357ccf896da9377b61662ff1cb85aaa592d and contains unchanged origin/main 6dee785987fb983e4d585afd95abc155d112e3ab. The original dirty checkout and both untracked m40 files are preserved separately and hash-checked before delivery.
- Frozen PR #2: 525485efdb3d5aebdc8a3c6ad0f4199436021ab7. Queue 9358 = 1654 already-listed + 7649 ready + 55 discovery-held. Processed 169 fixed identities (99 new keys, 70 changed commits), reusing 7480 exact historical decisions. Fresh outcomes: 2 catalog-reviewed, 38 catalog-held, 65 duplicate/superseded, 41 fixture/template/archive, 20 source-conflict, 2 non-plugin and 1 unavailable; structural-rejected/catalog-excluded 0. Pending 0.
- Full ledger: 7649 = 358 catalog-reviewed + 2198 catalog-held + 2421 duplicate + 1668 source-conflict + 628 fixture + 271 non-plugin + 98 unavailable + 3 catalog-excluded + 4 structural-rejected. Catalog: 4902 = 1494 reviewed + 3403 held + 5 excluded. All 4862 prior catalog snapshots are unchanged; reused exact decisions retain their original dates. Duplicates do not re-certify older catalog snapshots.
- Admissions: cyberx3mal/DSH-Sounds and kzhw615/dsh-opencode-go-usage. Both have fixed same-commit manifest/patch, native host/client, MIT repository/package evidence, documented own Git installation and DSH 0.2.2-rc.2 claims. Sounds observes session projections and plays notifications; OpenCode quota reads credentials/local auth and calls a fixed upstream API through a host route guarded by connection.admit. No runtime or account verification was performed.
- Holds record individual license, versioned compatibility, install/source, generated/companion artifact and authority gaps. Subagent Role Router uses a loopback fence for model/stop controls; Sidepanel Web's admission fallback allows requests when the connection guard is absent; Portfolio, lx000166 usage, Team Progress and Spend Trend have sensitive direct HTTP surfaces without established owner admission in the captured handlers. Pi delegation hands execution to an external pi-dev wrapper. These are incomplete static boundaries, not demonstrated exploits.
- Structure corrections: the JCCDex SDK patch only starts the official MCP client via unpinned npx; PPT Assistant composes official preset modules and Python/shell instructions. Both are non-plugin. Envoy has a native skill provider and pre-step hooks, so remains held rather than composition-only. DS-Harness-Plus benchmark is a substantive evaluation tool and RedHeartSecretMan title-template is a formatting feature: both are repository duplicates, not fixtures. Qdrant's native alias returns fixed-commit 404 and generated/compiled companions remain explicit artifact holds.
- Numeric identity checks cover 66 repositories: 65 match; phonowell/dsh-llm-hedge has repository 404 and fixed raw/Contents manifest 404, so is unavailable. GitHub aliases retain numeric IDs for Automagik, DS-Bot, JCCDex and kp-z. Source/npm mismatches remain source-conflict. ComfyUI and Visual Editor archive timeout/size limits were supplemented with fixed raw source; bounded capture failure is not proof of absence.
- Discovery run [43304886862](https://github.com/coolbat/awesome-dsh-plugins/actions/runs/43304886862) failed partially: 5 queries, 60 repositories, 130 manifests and one stablyai/orca response exceeding 5000000 bytes. Last attempt 2026-11-12T20:54:33.499Z; successful watermark remains 2026-11-11T07:47:45.104Z. Valid partial results are retained; discovery is incomplete.
- Local Node 22.23.1 gates pass: npm run check (125 tests plus data/docs/type/format), complete-ledger validation, git diff --check and NEXT_PUBLIC_SITE_URL=https://dshplugin.net npm run build. Export: 9816 static pages, 49086 files, 719241431 bytes. This exceeds the historically authenticated 20000-file Pages ceiling; current provider API returns 401, so the current plan/limit and actual preview failure cause are not certified. Candidate JSON semantically matches the frozen PR #2. Tests only update counts/source expectations, preserving behavioral assertions.
- PR #2 remains MERGEABLE / UNSTABLE at the frozen source: Pages bbdb1550-2c1d-4c1a-b125-f102aa5e4365 SUCCESS, quality 43305306407 action_required with zero jobs. Prior PR #28 e9c2c357 has quality SUCCESS and Pages FAILURE. Updating cumulative PR #28 requires new exact-head checks; no merge while any gate remains failed or unstable. The GitHub connector requested reauthentication, so authenticated GitHub CLI reads are the fallback.
- Cloudflare configuration/canonical production deployment and the same-production-SHA CI-before-deploy dependency remain unconfirmed (401). Read-only HTTP at 2026-11-13T01:09:01.113Z returns 200 for root/plugins/review and 301 for /en/ to /. Public 1020 and evidence 689 URL sets exactly match main's 1709 records, not this 4902-entry audit. No merge, production release, rollback, local upload, workflow/provider/exporter or plan change was performed.
- Evidence: [static review](../reports/review/2026-11-13.json), [local gates](../reports/review/2026-11-13-gates.json), [release preflight and HTTP](../reports/review/2026-11-13-release-preflight.json). No candidate package, lifecycle hook, plugin, test, installer, binary, browser, server, Python environment, MCP server, native helper or candidate subprocess was executed. Static review does not prove runtime safety or compatibility.

## 2026-11-12 — Daily fixed-source review

- Beijing Thursday; no additional weekly reconciliation is due. Isolated codex/review-new-candidates-20261112 continues audit 15f405a1c53b4ee2eba66b455a37620acb29bb3c with latest origin/main 6dee785987fb983e4d585afd95abc155d112e3ab as an ancestor. Original dirty checkout and both untracked m40 files remain separate and are hash-checked before delivery.
- Frozen PR #2: e3bbe4e6641ffde28037075b145d5882c85dd9a8. Queue 9258 = 1654 already-listed + 7550 ready + 54 discovery-held. Processed 119 fixed identities (80 new keys, 39 changed commits), reusing 7431 exact decisions. Fresh dispositions: 6 catalog-reviewed, 37 catalog-held, 45 duplicate/superseded, 14 source-conflict, 12 fixture/archive, 4 non-plugin and 1 unavailable; structural-rejected/catalog-excluded 0. Pending 0.
- Full ledger: 7550 = 356 catalog-reviewed + 2165 catalog-held + 2373 duplicate + 1659 source-conflict + 624 fixture + 269 non-plugin + 97 unavailable + 3 catalog-excluded + 4 structural-rejected. Catalog: 4862 = 1492 reviewed + 3365 held + 5 excluded. All 4819 prior catalog snapshots remain unchanged; exact decisions retain original review dates. Duplicate decisions do not re-certify retained catalog source snapshots.
- Admissions: CNY Cost, Advisory Impact (hzopc1031 repository representative), Web Dual Search, Pi Line, Retire This Session and Skill Management. Each has fixed same-commit manifest/patch, native host/client implementation, repository/package license, installation identity and versioned DSH declaration. Skill Management has matching npm gitHead and owner-only admission before body parsing; other admissions document Git/local installation. Retire This Session asks through userQuestions before archiving and queues filesystem relocation. CNY Cost's price estimates are not current-billing certification.
- Holds record specific compatibility, license/asset, npm/build/companion artifact, authorization and execution-policy gaps. Questtree reads the first workspace through a raw route; Featured Market uses a process token without established DSH owner admission; CompactUI upgrades through an Origin-optional route; Session Rollover consumes pending notices via a route relying on unverified host authentication; Chatframe's admission wrapper fails open; Path Tool exposes raw writable-root preferences. These are static boundary concerns, not claims of an executed exploit. Steak's raw Bash verifier and Report Mode's raw Git fallback require execution-policy acceptance.
- Structural distinctions: Dbgraph's private root is non-plugin while its own four-package native bundle is held; loyalchiiina's root only exports an empty module and composes other packages; Soduwork's private gateway only configures the official llm-pi-ai adapter. SIFU's separate coding preset is non-plugin while the actual native package is held. Atlas's deterministic fake model is a development fixture; the actual Atlas integration is held. Gentle AI's Spike description and Planning-with-files' skills ancestry do not negate their actual native implementations.
- Numeric identity checks cover 74 fresh repositories: 72 match; ferventrain/dsh-trade-review has repository and fixed raw/Contents manifest 404 and is unavailable. mamabuku/dsh-cindy-next now resolves to numeric ID 1453688492 instead of frozen 1453631124 and its old fixed manifest is 404, so it is source-conflict. cgartlab's renamed repository preserves numeric identity, but its npm gitHead still conflicts with frozen source. Archive limits/timeouts and large client truncation are incomplete evidence, not project absence.
- Discovery [43094480741](https://github.com/coolbat/awesome-dsh-plugins/actions/runs/43094480741) failed partially: 5 queries, 60 repositories, 66 manifests and one stablyai/orca response exceeding 5000000 bytes. Attempt/queue watermark 2026-11-11T20:13:46.923Z; successful watermark 2026-11-11T07:47:45.104Z. Valid results are retained; discovery is incomplete.
- Local Node 22.23.1 gates pass: npm run check (125 tests, validate/docs/types/format), complete-ledger validation, git diff --check and NEXT_PUBLIC_SITE_URL=https://dshplugin.net npm run build. Export contains 48686 files (713331204 bytes), beyond the previously authenticated 20000-file Pages ceiling. Current provider API returns 401, so the ceiling is historical evidence rather than a current plan/configuration verification or a proven preview-failure cause. Only count/source expectations changed in tests; behavioral assertions remain intact. Candidate JSON matches frozen PR #2 semantically.
- PR #2 remains MERGEABLE but UNSTABLE at the frozen source. Pages deployment 1a5fe792-6315-4553-9908-0ca1e899e2c7 is SUCCESS; quality run 43094810791 is action_required with zero jobs. The prior audit PR #28 head 15f405a1 has quality SUCCESS and Pages FAILURE; this update requires fresh exact-head checks. No merge is permitted until every gate is stable and successful.
- Cloudflare configuration/canonical production deployment and the same-production-SHA CI-before-deploy dependency remain unconfirmed (401). Read-only HTTP at 2026-11-12T01:17:48.804Z returned 200 for root/plugins/review and 301 for /en/ to /. Public 1020 and evidence 689 URL sets match unchanged main's 1709 records, not this 4862-entry audit. No production release, merge, rollback, local upload or repeated production publish is claimed or performed; workflow/provider/exporter/plan changes are outside this audit update.
- Evidence: [static review](../reports/review/2026-11-12.json), [local gates](../reports/review/2026-11-12-gates.json), [release preflight and HTTP](../reports/review/2026-11-12-release-preflight.json). No candidate package, lifecycle hook, plugin, test, installer, binary, browser, server, Python environment, MCP server, native helper or candidate subprocess was executed. Static review does not prove runtime safety or compatibility.

## 2026-11-11 — Daily fixed-source review

- Beijing Wednesday; no weekly reconciliation is due. Isolated codex/review-new-candidates-20261111 continues audit b1fa4d0108e6ad68f2cd1bcbe2f20d996778da5d from unchanged origin/main 6dee785987fb983e4d585afd95abc155d112e3ab. Original dirty checkout and both untracked m40 files are preserved and hash-checked separately.
- Frozen PR #2: 698e280f74e87cf4a1d82a24323d215a32a4f24d. Queue 9177 = 1654 already-listed + 7470 ready + 53 discovery-held. Processed 161 fixed identities (96 new keys, 65 changed commits), reusing 7309 exact decisions. Fresh dispositions: 9 catalog-reviewed, 28 catalog-held, 35 duplicate/superseded, 25 source-conflict, 58 fixture/archive, 5 non-plugin and 1 unavailable; structural-rejected/catalog-excluded 0. Pending 0.
- Full ledger: 7470 = 351 catalog-reviewed + 2136 catalog-held + 2346 duplicate + 1647 source-conflict + 621 fixture + 266 non-plugin + 96 unavailable + 3 catalog-excluded + 4 structural-rejected. Catalog: 4819 = 1486 reviewed + 3328 held + 5 excluded. All 4782 prior catalog snapshots remain unchanged; exact decisions retain original review dates. Duplicate decisions never re-certify older catalog snapshots.
- Admissions: Octo Channel, GSAP Skills, Remove DeepSeek Logo, System Prompt, Sidebar Pro Notes, Gruvbox Themes, Blue Theme, Workspace Groups and Sousuo. Each has a fixed same-commit manifest/patch and actual native host or client implementation, repository/package license and versioned DSH declaration. Sidebar Pro Notes has exact npm gitHead; the other admissions document Git-source/local source installation. GSAP's eight vendored skills and index match its same-commit checksums and NOTICE preserves upstream MIT attribution; GSAP library terms remain separate. Blue Theme preserves Lucide ISC/Feather MIT notices.
- Holds retain concrete compatibility, license/asset scope, installation/artifact and authorization/execution-policy gaps. Arbor tools and AG Artifact deliberately operate outside session filesystem policy; Workbench and LLM Account generated modules exceed bounded capture; BubbleAsk, desktop pets and Chat Embed need companion artifact mapping. Sensitive raw HTTP routes, Host-only/Origin-optional admission, restart control and arbitrary host Markdown tool writes are held without claiming a demonstrated exploit. Code MIT does not establish K-On artwork rights.
- Structural correction: OpenViking's examples directory contains a substantive native integration; exact npm 0.5.34 gitHead 3fab170545df1c801e8e430bff17bda6ef068afd conflicts with fixed source 7be89c23d21c438ce39aadf8d7939ef6f56a4b74, so this is source-conflict, not fixture. Man-roles' composition-only product profile exports nothing and is non-plugin; its separate application implementation was not mistaken for this profile entry. The optional Lynn MCP bundle only configures the official MCP client; the separate native sticker package remains held for compatibility. Existing structural regression assertions remain intact.
- Numeric repository identity was checked for all 71 fresh repositories: 70 match; Wyplayground/dsh-gb is unavailable with fixed raw/Contents manifest HTTP 404 and repository 404. Bounded archive timeouts for Cooleye, Man-roles and Sticker are recorded as evidence limitations, not proof of absence. Necessary fixed raw source files were captured without executing them.
- Discovery run [42895730194](https://github.com/coolbat/awesome-dsh-plugins/actions/runs/42895730194) failed partially: 5 queries, 60 repositories, 104 manifests and one stablyai/orca response exceeding 5000000 bytes. Latest attempt/queue watermark 2026-11-10T20:29:34.583Z; last successful watermark 2026-11-10T08:28:41.865Z. Valid results are retained; discovery is incomplete.
- Local Node 22.23.1 gates pass: npm run check (125 tests, validate/docs/types/format), complete ledger, git diff --check and NEXT_PUBLIC_SITE_URL=https://dshplugin.net npm run build. Export contains 48256 files (707007714 bytes), beyond the previously authenticated 20000-file Pages ceiling. Current provider API returns 401, so that older ceiling is not a freshly verified plan/configuration or proven cause of any new preview failure. Candidate JSON matches the frozen PR #2 semantically; only count/source expectations changed in tests.
- PR #2 is MERGEABLE but UNSTABLE at the frozen source. Pages SUCCESS is separate from quality run 42896164793 action_required with zero jobs. Prior audit PR #28 at b1fa4d01 has quality SUCCESS and Pages FAILURE; this cumulative update requires fresh exact-head checks. No merge is permitted until every gate is stable and successful.
- Current Cloudflare provider configuration/canonical deployment and same-production-SHA quality-before-deploy dependency remain unconfirmed (401). Read-only HTTP root/plugins/review return 200 and /en/ returns 301 to /. Public 1020 and evidence 689 URL sets match unchanged main's 1709 records, not this 4819-entry audit. No production release or merge is claimed, and no rollback, local upload, repeat production publish, workflow/provider/exporter or plan change is performed.
- Evidence: [static review](../reports/review/2026-11-11.json), [local gates](../reports/review/2026-11-11-gates.json), [release preflight and HTTP](../reports/review/2026-11-11-release-preflight.json). No candidate package, hook, plugin, test, installer, binary, browser, server, Python environment, MCP server, native helper or candidate subprocess was executed. Static review does not prove runtime safety or compatibility.

## 2026-11-10 — Daily fixed-source review

- Beijing Tuesday; no weekly reconciliation is due. Isolated codex/review-new-candidates-20261110 continues audit 75634932ad1ab7b36d6cbecf069cdaa83e58dbfc and contains unchanged main 6dee785987fb983e4d585afd95abc155d112e3ab. Original dirty checkout and both untracked m40 files are hash-verified unchanged.
- Frozen PR #2: 69e3670596f3f781bdf0abc10a0bd8109048bcff. Queue 9079 = 1654 already-listed + 7374 ready + 51 discovery-held. Processed 140 fixed identities (76 new keys, 64 changed commits), reusing 7234 exact decisions. Fresh outcomes: reviewed 2, held 26, duplicate 56, source-conflict 23, fixture/archive 31, non-plugin 1 and unavailable 1; structural-rejected/catalog-excluded 0. Pending 0.
- Full ledger: 342 catalog-reviewed, 2113 catalog-held, 2331 duplicate, 1631 source-conflict, 594 fixture, 261 non-plugin, 95 unavailable, 3 catalog-excluded and 4 structural-rejected. Catalog 4782 = 1477 reviewed + 3300 held + 5 excluded; all 4754 prior catalog snapshots remain unchanged. Exact key/commit reuse preserves historical review dates; duplicate decisions do not re-certify retained snapshots.
- Admissions: 2048 and Decision Trace. Fixed archive manifest/patch, native implementation, license and versioned DSH declarations are present. 2048 has exact npm gitHead, a no-op host and a native client using localStorage and read-only session reminders. Decision Trace documents repository clone/local install; default-off native decision cards and projections derive from existing tool events. Its read-only topology/status uses the host resource route API. Neither admission is a runtime compatibility or safety test.
- Holds record concrete gaps: WikiSkill's public literal USER-APPROVED tool argument does not independently prove human approval; Loom, GPT Image, Session View and OpenCode quota raw routes lack observed caller trust enforcement. Local Machine fails open when the connection admission method is absent; Kanban checks the loopback socket only; Workspace Session Filter advertises wildcard CORS on its local relay. AI Team explicitly enforces danger-full-access/never. These are source observations/evidence gaps, not demonstrated exploits.
- Pocket iOS intentionally separates root MIT and plugin GPL-2.0; nested license text is captured, so it is not falsely labeled a license conflict. ACP quota's scoped MIT notice and Microsoft SkillOpt/vendor router MIT notices are also preserved. EVA Skin's embedded WebP provenance remains unresolved. Generated lib outputs, external Python environments, a release-only 95-package vendor closure and oversized client capture remain explicit artifact holds. A timed-out source archive is not a missing repository; Pet Bridge and Seal branding raw native source were retrieved.
- Template placeholders and the private Loom research skeleton are fixtures. Setup is a configuration-only aggregate with no native entry. Desktop Next has a real native extensions apply() and stays a repository duplicate, not a false non-plugin classification. Clawock is a substantive native plugin despite its examples path; npm gitHead differs from the frozen commit, so source-conflict takes precedence. Windows Notifications fixed manifest is unavailable through both raw and GitHub contents HTTP 404.
- Discovery run 42716897367 failed partially: 5 queries, 60 repositories, 88 manifests; yieldchaser/Shipping HTTP 500 and ice5kysl/dsh-insights exceeded 5000000 bytes. Attempt/queue watermark 2026-11-09T23:01:14.596Z; last successful watermark remains 2026-11-08T22:56:44.145Z. Valid results are retained; discovery is incomplete.
- Node 22.23.1 local gates pass: npm run check (125 tests, validate/docs/types/format), complete ledger, git diff --check and production-origin build. Export contains 9576 static pages and 47886 files, beyond the previously authenticated 20000-file Pages ceiling; current provider configuration cannot be refreshed. Count/source-SHA assertions advance mechanically and all existing regression assertions remain intact. Candidate JSON semantically matches frozen PR #2. No candidate package was installed or executed.
- Before push, PR #2 is MERGEABLE / UNSTABLE with Pages SUCCESS but quality action_required and zero jobs. Prior audit PR #28 at 75634932 has quality SUCCESS and Pages FAILURE. Only cumulative PR #28 is updated; its new exact head requires fresh checks. No merge while any release gate fails. Cloudflare API returns 401, and current provider/canonical deployment plus the same-production-SHA quality-before-deploy dependency remain unconfirmed.
- Read-only HTTP root/plugins/review return 200; /en/ returns 301 to /. Public 1020 and evidence 689 URL sets match main's 1709 records, not today's audit. No production deployment, rollback, workflow/exporter/provider or plan change is performed.
- Evidence: [static review](../reports/review/2026-11-10.json), [local gates](../reports/review/2026-11-10-gates.json), [release preflight and HTTP](../reports/review/2026-11-10-release-preflight.json). No candidate package, hook, plugin, test, installer, binary, browser, server, Python environment, MCP server, native helper or candidate subprocess was executed. Static review does not prove runtime safety or compatibility.

## 2026-11-09 — Daily fixed-source review and Monday reconciliation

- Beijing Monday; isolated codex/review-new-candidates-20261109 continues audit 2eb5ee22a61116c6ebb86e6e53e398b3cb1df9e1 and contains unchanged main 6dee785987fb983e4d585afd95abc155d112e3ab. Original dirty checkout and both untracked m40 files are hash-verified unchanged.
- Frozen PR #2: 50e72466c78662bb10c73cc09a87d1926305eb6a. Queue 9003 = 1654 already-listed + 7298 ready + 51 discovery-held. Processed 235 fixed identities (135 new keys, 100 changed commits), reusing 7063 exact decisions. Fresh outcomes: reviewed 3, held 63, duplicate 65, source-conflict 62, fixture/archive 32, non-plugin 8 and unavailable 2; structural-rejected/catalog-excluded 0. Pending 0.
- Full ledger: 343 catalog-reviewed, 2095 catalog-held, 2300 duplicate, 1615 source-conflict, 583 fixture, 261 non-plugin, 94 unavailable, 3 catalog-excluded and 4 structural-rejected. Catalog 4754 = 1475 reviewed + 3274 held + 5 excluded; all 4688 prior catalog snapshots remain unchanged. Exact key/commit reuse does not re-certify later duplicate source.
- Admissions: Host Health, VisualRules and sredevopsorg/dsh-plugins code-editor. Fixed archive manifest/patch identity, native implementation, versioned compatibility, Git/local installation and MIT license evidence are present. Host Health requests host admission and protects process targets; destructive panel clicks and tools remain sensitive. VisualRules uses fail-closed Connection Fetch and explicitly installed repository-local Git hooks; these hooks are bypassable, not a security boundary. Code Editor applies connection/session/workspace admission, path containment and live-file conflict checks. No runtime behavior was tested.
- Holds include missing licenses/install or artifact mapping, compatibility, HTTP caller boundaries and automated policy changes. ThinkSummary's raw route explicitly skips connection authentication on lookup failure; CommandCodeQuota has a Host/sec-fetch-site fallback; ClaudeMode uses a public fixed header. PersonaMemory and ScheduleCalendar expose raw routes needing owner-boundary evidence; the latter disables TLS certificate verification in the IMAP watcher. ReviewHub, Yuanling and PersonaMemoryConsolidate automate approval/memory decisions, RussianUI rewrites global AGENTS.md, and HistoryKeeper changes live sessions. These are static findings and evidence gaps, not demonstrated exploits.
- License corrections retain HistoryKeeper's PolyForm Noncommercial code and CC-BY-NC docs, Vidi's actual PolyForm Noncommercial LICENSE.md and Fujiang's restrictive terms. Native MCP adapters and multi-plugin implementations are distinguished from eight configuration-only/no-op aggregates. Two disabled/sample templates join fixtures. Numeric repository ID confirms the Tingxue rename. Two unavailable manifests return fixed-source 404 through raw and GitHub contents; DSRed's oversized archive is only an incomplete capture, with native raw files retrieved successfully.
- Weekly reconciliation covers main, PR #2, prior/current audit, and open #32/#33/#35. No duplicate keys/catalog ids/repositories, missing own-snapshot ledger, mapping failures, non-40-character commits or README drift remain. Historical main/PR #2 ledgers lack 6210 current identities; prior audit lacks 235; current audit lacks 0. Contributor source replacements and unknown compatibility remain separate manual decisions.
- Discovery run 42532695075 succeeds with 5 queries, 60 repositories, 88 manifests and 0 errors. Queue and success watermarks match 2026-11-08T22:56:44.145Z. Recent 12 runs: 4 success, 8 failure. Run 42472719823 is partial with 1 error; valid results retained without advancing successful watermark. Bounded incremental success does not establish exhaustive discovery.
- Node 22.23.1 local gates pass: npm run check (125 tests, validate/docs/type/format), complete ledger, git diff --check and production-origin build. Export: 9520 static pages, 47606 files, beyond the previously authenticated 20000-file ceiling. Current count/source expectations advance mechanically; all existing regression assertions remain intact. Candidate JSON semantically matches the frozen PR #2.
- Before push, PR #2 is MERGEABLE / UNSTABLE with Pages SUCCESS but quality action_required and zero jobs. Audit PR #28 at 2eb5ee22 has quality SUCCESS and Pages FAILURE. Only cumulative PR #28 is updated; its new exact head needs fresh checks. No merge while any gate fails. Current Cloudflare API returns 401; provider/canonical deployment and same-production-SHA quality-before-deploy dependency remain unconfirmed.
- Read-only HTTP root/plugins/review return 200; /en/ returns 301 to /. Public 1020 and evidence 689 URL sets match main's 1709 records, not today's audit. No production deployment, rollback, workflow/exporter/provider or plan change was performed.
- Evidence: [static review](../reports/review/2026-11-09.json), [local gates](../reports/review/2026-11-09-gates.json), [release preflight](../reports/review/2026-11-09-release-preflight.json), [weekly report](../reports/review/2026-11-09-weekly.md), [weekly machine evidence](../reports/review/2026-11-09-weekly.json). No candidate package, hook, plugin, test, installer, binary, browser, server, Python environment, MCP server, native helper or candidate subprocess was executed. Static review does not prove runtime safety or compatibility.

## 2026-11-08 — Daily fixed-source review

- Beijing Sunday; no weekly reconciliation is due. Isolated codex/review-new-candidates-20261108 continues audit 4b8b8735253d9107cf8f9ebca3c345cdee76612f and contains unchanged main 6dee785987fb983e4d585afd95abc155d112e3ab. Original dirty checkout and both untracked m40 files are hash-verified unchanged.
- Frozen PR #2: 03e7e3a0d4059688721813e8fdb603393ac7a312. Queue 8866 = 1654 already-listed + 7163 ready + 49 discovery-held. Processed 213 fixed identities (142 new keys, 71 changed commits), retaining 6950 exact historical decisions. Fresh outcomes: reviewed 2, held 44, duplicate 67, source-conflict 62, fixture/archive 31 and non-plugin 7; unavailable, structural-rejected and catalog-excluded 0. Pending 0.
- Catalog 4688 = 1472 reviewed + 3211 held + 5 excluded. All 4642 prior catalog snapshots remain unchanged. Admissions are pstack-dsh and Recent Sessions: fixed archive manifest/patch identity, native implementation, explicit Git/local installation, MIT license evidence and versioned DSH declarations are present. The pstack upstream license at 6b0300214a09fd6029cfb7077043125758cd1fd2 was independently read and matched; its native provider excludes Cursor-only setup-pstack but retains documented prompt-porting limitations. Recent Sessions replaces the official sidebar and uses host services/local UI state; private UI coupling remains a compatibility risk.
- Holds distinguish evidence gaps. System One has explicit panel admission and denial-preserving tool hooks, but its caller-supplied image path reads and external model transmission need file-authorization evidence. Memory Hub's raw configuration endpoint only checks the socket's loopback address; OpenCode Router's raw status route and Wiki Notes/Market Lens routes need owner-boundary evidence. Side Chat changes inherited approval to never, Ungate/Purge modify approval policies, Provider Usage self-updates, and GitHub Publish stages the workspace and defaults to public visibility. These are static findings and unresolved policy/boundary evidence, not demonstrated runtime exploits.
- Missing generated or companion artifact mapping holds MonkeyAI Sessions, PLCDev, Inline Diff, Tool Ultra, Annotation, Bridge Doctor, AnySearch and others. Bounded archive/source captures for Automagik and Novel Studio are incomplete, not proof of unavailable repositories. Python, Windows/browser, game and video companions were only inspected as text; no installer or executable was run. Artwork and repository/package license scope remain explicit holds where unresolved.
- Websearch, Draw.io and JavaLens packages only compose the official MCP client; System One's personas sibling and the three DeepSeek Harness Plus core bundles are also non-plugin compositions. The actual System One implementation is evaluated separately. BotHarness todo remains an explicitly labeled ADR-0203 example: existing regression tests caught its initial duplicate classification, which was corrected in data without weakening the tests. Numeric repository identity verifies lvy-jsd/dsh-tool-manager to dsh-tool-ultra, BotHarness/BotHarness to DeepSeekBot, and cgartlab/dsh-project-board to dsh-tac. Duplicate decisions do not re-certify retained catalog snapshots.
- Discovery run 42422303700 failed partially: 5 queries, 60 repositories, 82 manifests and two response-size errors (carlzimmerman/zimmerman-formula and oaustegard/experiments exceeded 5000000 bytes). Attempt 2026-11-07T22:48:32.226Z; successful watermark 2026-11-07T14:11:09.043Z. Valid partial results are retained; discovery is incomplete.
- Node 22.23.1 local gates pass: npm run check (125 tests plus validation, docs, types and formatting), complete ledger, git diff --check and NEXT_PUBLIC_SITE_URL=https://dshplugin.net npm run build. Export contains 9388 static pages and 46946 files, beyond the previously authenticated 20000-file Pages ceiling. Candidate JSON semantically matches frozen PR #2. Count/source expectations advance mechanically; existing regression assertions remain intact.
- PR #2 remains MERGEABLE but UNSTABLE at its frozen head. Pages SUCCESS is separate from quality run 42422487577 action_required with zero jobs. Prior audit PR #28 at 4b8b8735 has quality SUCCESS and Pages FAILURE. Only cumulative audit PR #28 is updated; its new head requires fresh checks. No merge or production deployment while any gate fails.
- Cloudflare API read returns 401; current provider/canonical deployment and the same-production-SHA quality-before-deploy dependency remain unconfirmed. Read-only HTTP root/plugins/review return 200 and /en/ returns 301 to /. Public 1020 and evidence 689 URL sets match main's 1709 records, not this audit catalog. No workflow/provider/exporter/plan change, rollback or local production upload is performed.
- Evidence: [static review](../reports/review/2026-11-08.json), [local gates](../reports/review/2026-11-08-gates.json), [release preflight and HTTP](../reports/review/2026-11-08-release-preflight.json). No candidate package, hook, plugin, test, installer, binary, browser, server, Python environment, MCP server, native helper or candidate subprocess was executed. Static review does not prove runtime safety or compatibility.

## 2026-11-07 — Daily fixed-source review

- Beijing Saturday; no weekly reconciliation is due. Isolated codex/review-new-candidates-20261107 continues audit efa7c6c276382ae3a7fa12b8512bafffb383f6d3 and contains unchanged main 6dee785987fb983e4d585afd95abc155d112e3ab. Original dirty checkout and both untracked m40 files are hash-verified unchanged.
- Frozen PR #2: c49e9082a05f13c8ac90bd480f370c7f0f0a9065. Queue 8724 = 1654 already-listed + 7021 ready + 49 discovery-held. Processed 109 fixed identities (63 new keys, 46 changed commits), retaining 6912 exact historical decisions. Fresh outcomes: reviewed 3, held 25, duplicate 42, source-conflict 12, fixture/archive 25 and non-plugin 2; unavailable, structural-rejected and catalog-excluded 0. Pending 0.
- Catalog 4642 = 1470 reviewed + 3167 held + 5 excluded. All 4614 prior catalog snapshots remain unchanged. Admissions: Capability Router, Readme and Typing Practice. Source and archive manifest/patch identities match; native modules, documented Git/npm installation, DSH version statements, lifecycle hooks and license scope were inspected. Typing Practice includes fixed local pronunciation/audio chunks with MIT/BSD notices and optional recent-conversation access through Connection Fetch. Readme trusts the user-configured file as model instructions, not host permission enforcement.
- Holds distinguish evidence gaps: Compact Region's admission fallback, Multi Device's Host-header-only authorization fallback, raw unread/WeRead/arXiv routes, DailyBoard's local-origin fence without owner identity, and Review Comments' shared temporary files need trust-boundary resolution. Claim Verify imports two files returning fixed-commit 404. AgentPilot and Void control need built/companion artifact mapping; Java/browser/video/model companions are not certified by a plugin commit. Bilibili Radio includes a separate GSAP license notice. Autofit's automatic trial execution and peer-range repair need policy acceptance. These are static findings, not demonstrated runtime exploits.
- The PerryLink scaffold root has an empty patch and is a helper library, not a plugin; its child remains a fixture. Void's aggregate wrapper is non-plugin and its seam demo is a fixture, while void-dsh-control has a real native implementation and is held. Context7 has native host/client code and retains its npm/source conflict. The EIGHTfs migration path is a native plugin despite its scripts directory. Numeric repository identity verifies Fei2411/DeepSeek-Bot to Fei2411/DS-Bot. Duplicate outcomes do not re-certify retained catalog snapshots.
- Discovery run 42284293894 failed partially: 5 queries, 60 repositories, 60 manifests and two response-size errors (stablyai/orca and yieldchaser/Shipping exceeded 5000000 bytes). Attempt 2026-11-06T19:58:43.241Z; successful watermark 2026-11-06T07:59:12.917Z. Valid partial results are retained; discovery is incomplete.
- Node 22.23.1 local gates pass: npm run check (125 tests plus validation, docs, types and formatting), complete ledger, git diff --check and NEXT_PUBLIC_SITE_URL=https://dshplugin.net npm run build. Export contains 46486 files, beyond the previously authenticated 20000-file Pages ceiling. Current candidate JSON semantically matches the frozen PR #2 commit. Existing count/source expectations advance mechanically; historical regression assertions remain intact.
- PR #2 remains MERGEABLE but UNSTABLE at its frozen head. Pages SUCCESS is separate from quality run 42284583864 action_required with zero jobs. Prior audit PR #28 at efa7c6c2 has quality SUCCESS and Pages FAILURE. Only cumulative audit PR #28 is updated; its new head requires new checks. No merge or production deployment while any gate fails.
- Cloudflare API read returns 401; current provider/canonical deployment and the same-production-SHA quality-before-deploy dependency remain unconfirmed. Read-only HTTP checks return 200 at root/plugins/review and 301 from /en/ to /. Public 1020 and evidence 689 URL sets match main's 1709 records, not this audit catalog. No workflow/provider/exporter/plan change, rollback or local production upload is performed.
- Evidence: [static review](../reports/review/2026-11-07.json), [local gates](../reports/review/2026-11-07-gates.json), [release preflight and HTTP](../reports/review/2026-11-07-release-preflight.json). No candidate package, hook, plugin, test, installer, binary, browser, server, Python environment, MCP server, native helper or candidate subprocess was executed. Static review does not prove runtime safety or compatibility.

## 2026-11-06 — Daily fixed-source review

- Beijing Friday; no weekly reconciliation is due. Isolated codex/review-new-candidates-20261106 continues audit 49d219b7e9aab99f924ef125910d66f4c626ba59 and contains unchanged main 6dee785987fb983e4d585afd95abc155d112e3ab. Original dirty checkout and both untracked m40 files are hash-verified unchanged.
- Frozen PR #2: 62c3422b649686630bf81a72c5fc204b84d2b1a1. Queue 8660 = 1654 already-listed + 6958 ready + 48 discovery-held. Processed 173 fixed identities (91 new keys, 82 changed commits), retaining 6785 exact historical decisions. Fresh outcomes: reviewed 6, held 31, duplicate 69, source-conflict 37, fixture/archive 27, non-plugin 3; unavailable, structural-rejected and catalog-excluded 0. Pending 0.
- Catalog 4614 = 1467 reviewed + 3142 held + 5 excluded. All 4577 prior catalog snapshots remain unchanged. Admissions: Business Planner, Spotlight, Butler Archive, MCP Proxy, dsh-setup Observability and DeepSeek Status Pill. The individual Observability market version 0.27.0 maps exactly to source ffeade1772aa4bf1fe2eec7aa1b68e6c693248b4 and its nested package path; later market versions and the full setup are not certified by that admission. Six reviewed source chains have matching archive manifest/patch evidence and complete captured native entry modules.
- MyAid core is explicitly an empty shell with no apply or business services; the pre-gateway Agents Anywhere package is under a deprecated archive. Dungsil tools/UI presets and the full dsh-setup package only compose other plugin rows, so they are non-plugin packages. Native iPhone skill registration is kept distinct from configuration-only MCP bundles. Numeric identities confirm the dsh-tauri-desk rename; sibling repository source conflicts remain distinct. Duplicate decisions do not re-certify retained catalog snapshots.
- Holds cover licensing, versioned compatibility, installation or artifact mapping and authorization/execution-policy evidence. ZCode Memory defaults to widening memory-root write policy to danger-full-access. ComfyUI and Feishu configuration routes and Preflight local/profile inspection need caller-boundary evidence. Managed Python/embedding models, Android images, browser login and Windows HUD payloads need external artifact mapping. These are static evidence gaps, not demonstrated runtime exploits. The actual CGArtLab license text is CC BY-NC-SA 4.0 despite the automatic detector returning NOASSERTION. NetEase Lyrics has an explicit Git checkout install; its hold is compatibility, not install identity.
- Discovery run 42105810283 failed partially: 5 queries, 60 repositories, 119 manifests and two response-size errors (stablyai/orca and gmh5225/awesome-game-security exceeded 5000000 bytes). Attempt 2026-11-05T20:42:27.368Z; successful watermark remains 2026-11-01T22:54:06.121Z. Valid partial results are retained; discovery is incomplete.
- Node 22.23.1 local gates pass: npm run check (125 tests, validate/docs/type/format), complete ledger, git diff --check and NEXT_PUBLIC_SITE_URL=https://dshplugin.net npm run build. Export contains 46206 files, beyond the previously authenticated 20000-file Pages ceiling. Existing count/source expectations advance mechanically and historical regression assertions remain intact.
- PR #2 remains MERGEABLE but UNSTABLE at the frozen head. Pages SUCCESS is separate from quality run 42106122943 action_required with zero jobs. Prior audit PR #28 at 49d219b7 has quality SUCCESS and Pages FAILURE. Only cumulative audit PR #28 is updated; its new head requires new checks. No merge or production deployment while any gate fails.
- Current Cloudflare API read returns 401; current provider/canonical deployment and same-production-SHA quality-before-deploy dependency remain unconfirmed. HTTP root/plugins/review return 200 and /en/ returns 301 to /. Public 1020 and evidence 689 URL sets match main's 1709 records, not the audit catalog. No rollback, repeat production publication, local upload, workflow/provider/exporter or plan change is performed.
- Evidence: [static review](../reports/review/2026-11-06.json), [local gates](../reports/review/2026-11-06-gates.json), [release preflight and HTTP](../reports/review/2026-11-06-release-preflight.json). No candidate package, lifecycle hook, plugin, test, installer, binary, browser, server, Python environment, MCP server, native helper or candidate subprocess was executed. Static review does not prove runtime safety or compatibility.

## 2026-11-05 — Daily fixed-source review

- Beijing Thursday; no weekly reconciliation is due. Isolated codex/review-new-candidates-20261105 continues audit f08b1f38ec09e9dc156510eab683e27504395b16 and contains unchanged main 6dee785987fb983e4d585afd95abc155d112e3ab. Original dirty checkout and both untracked m40 files are hash-verified unchanged.
- Frozen PR #2: 226f0bad897a6a3f2d9837743d0c76c90dd44bc2. Queue 8569 = 1654 already-listed + 6867 ready + 48 discovery-held. Processed 109 fixed identities (66 new keys, 43 changed commits), retaining 6758 exact historical decisions. Fresh outcomes: reviewed 4, held 33, duplicate 40, source-conflict 16, fixture 12, unavailable 3, non-plugin 1. Pending 0.
- Catalog 4577 = 1461 reviewed + 3111 held + 5 excluded. All 4540 prior catalog snapshots remain unchanged. Admissions: Fotor Plugin, Change Model, Task Decision and Conversation Links. The first three cover documented fixed Git source; Conversation Links has matching exact npm gitHead. Fotor owns native skill and OAuth/MCP lifecycle code rather than merely an official bridge patch; its external uploads, provider charges and stdio subprocess are disclosed.
- Holds record missing licenses, public install/source bindings, versioned compatibility, built/companion artifacts and authorization or execution-policy gaps. Watchdog edits goal budgets and resumes/rearms work; Answer Notify exposes a raw route to its PowerShell helper; video intake passes URLs to direct FFmpeg execution. Rustvy key/config routes, transport changes and plaintext telemetry need boundary evidence. These are static evidence gaps, not demonstrated runtime exploits. Layered Quasar artwork and GLM-Hourness third-party notices are not reduced to a blanket MIT/open-source claim.
- The title-template sibling is a substantive title provider and is duplicate, not a fixture. BotHarness todo explicitly remains an ADR-0203 example; the existing regression tests caught and corrected its preliminary duplicate classification without weakening assertions. AST MCP Server only configures the official MCP bridge and is non-plugin. Eval Harness is a native skill provider, held for compatibility rather than excluded as skill-only. Numeric identity confirms kein02/ke was renamed to kein02/free-share. Duplicate dispositions never re-certify retained catalog snapshots.
- Three unavailable fixed manifests were confirmed 404 through raw and GitHub contents: both taotie-purge entries and dsh-quota-bubble. Source conflicts retain distinct manifest repository or exact npm gitHead evidence. All source commits are full 40-character identities; bounded archive omissions do not prove source absence.
- Discovery run 41906692289 failed partially: 5 queries, 60 repositories, 56 manifests and three errors (yieldchaser/Shipping HTTP 500; CSneko/whale-whale and carlzimmerman/zimmerman-formula responses exceeded 5000000 bytes). Attempt 2026-11-04T20:27:10.787Z; successful watermark remains 2026-11-01T22:54:06.121Z. Valid partial results are retained; discovery is incomplete.
- Node 22.23.1 local gates pass: npm run check (125 tests, validate/docs/type/format), complete ledger, git diff --check and NEXT_PUBLIC_SITE_URL=https://dshplugin.net npm run build. Export contains 45836 files, beyond the previously authenticated 20000-file Pages ceiling. Current count/source expectations advance mechanically; existing regression assertions remain intact.
- PR #2 remains MERGEABLE but UNSTABLE at the frozen head. Pages SUCCESS is distinct from quality run 41907074902 action_required with zero jobs. Prior audit PR #28 at f08b1f38 has quality SUCCESS and Pages FAILURE. This update targets only cumulative audit PR #28; new exact-head checks are required. No merge or production deployment while release gates fail.
- Current Cloudflare API read returns 401. Provider configuration/canonical deployment and same-production-SHA quality-before-deploy dependency remain unresolved. Read-only HTTP root/plugins/review return 200; /en/ returns 301 to /. Public 1020 and evidence 689 URL sets exactly match unchanged main's 1709 records, not the audit catalog. No rollback, repeat publication, local upload, workflow/provider/exporter or plan change is performed.
- Evidence: [static review](../reports/review/2026-11-05.json), [local gates](../reports/review/2026-11-05-gates.json), [release preflight and HTTP](../reports/review/2026-11-05-release-preflight.json). No candidate package, lifecycle hook, plugin, test, installer, binary, browser, server, Python environment, MCP server, native helper or candidate subprocess was executed. Static review does not prove runtime safety or compatibility.

## 2026-11-04 — Daily fixed-source review

- Beijing Wednesday; no weekly reconciliation is due. Isolated codex/review-new-candidates-20261104 continues audit b36cd1ff9582456d723066ebd7f933f0067246e3 and contains unchanged main 6dee785987fb983e4d585afd95abc155d112e3ab. Original dirty checkout and both untracked m40 files are hash-verified unchanged.
- Frozen PR #2: 38153d022148e58981a03d980d9bfca0f4f78c24. Queue 8503 = 1654 already-listed + 6801 ready + 48 discovery-held. Processed 124 fixed identities (100 new keys, 24 changed commits), retaining 6677 exact historical decisions. Fresh outcomes: reviewed 7, held 35, duplicate 37, source-conflict 21, fixture 23, unavailable 1; no fresh non-plugin, structural-rejected or catalog-excluded. Pending 0.
- Catalog 4540 = 1457 reviewed + 3078 held + 5 excluded. All 4498 prior catalog snapshots remain unchanged. Admissions: Batch Install, Attendance Clock, Agent Skilltree, Slim Agent, Agent Compare, Chat Search and Sidebar Organizer. Git-source admissions do not certify similarly named npm packages or separately built release archives. The deferred Skilltree UI is disclosed; Slim Agent's dynamically referenced preset core is captured and its configuration writes and optional local shell are disclosed.
- Holds record licensing, compatibility, source/build or companion bindings and authorization gaps. Delete Session raw routes lack observed host admission; Agent Roster requires connection injection but still permits a missing requestRejection method. Tiangong and context-menu guards allow missing/throwing authentication; Soul Evolve and Appearance Kit rely on fixed headers/origin fallbacks for sensitive writes. These are static evidence gaps, not demonstrated runtime exploits. Encrypted Zako payload and proprietary CatPaw binary licensing remain unresolved; archive limits do not prove missing source.
- Reactive Resume numeric repository identity preserves its existing catalog mapping. DeepBot and Lingshu are native plugins despite companion CLI/Python tooling. Studio/DSH Go templates, chapter spikes and toolkit fixtures have separate dispositions. The Midclick Close Tabs fixed manifest returned 404 through both raw and GitHub contents paths. Duplicate decisions do not re-certify or replace retained catalog snapshots.
- Discovery run 41709801806 failed partially: 5 queries, 60 repositories, 87 manifests and two oversized responses for sickn33/agentic-awesome-skills and gmh5225/awesome-game-security. Attempt 2026-11-03T20:09:48.733Z; successful watermark remains 2026-11-01T22:54:06.121Z. Valid partial results are retained; discovery is incomplete.
- Node 22.23.1 local gates pass: npm run check (125 tests, validate/docs/type/format), complete ledger, git diff --check and NEXT_PUBLIC_SITE_URL=https://dshplugin.net npm run build. Export contains 9092 static pages and 45466 files, beyond the previously authenticated 20000-file Pages ceiling. Snapshot count/source-SHA expectations advance mechanically while existing regression assertions remain intact.
- PR #2 remains MERGEABLE but UNSTABLE at the frozen head. Pages SUCCESS is distinct from quality run 41710359848 action_required with zero jobs. Prior audit PR #28 at b36cd1ff has quality SUCCESS and Pages FAILURE. This update targets only cumulative audit PR #28; new exact-head checks are required. No merge or production deployment while release gates fail.
- Current Cloudflare API read returns 401. Provider configuration and canonical deployment cannot be refreshed; the previously authenticated 20000-file Pages ceiling and same-production-SHA quality-before-deploy dependency remain unresolved. Read-only HTTP root/plugins/review return 200; /en/ returns 301 to /. Public 1020 and evidence 689 URL sets exactly match unchanged main's 1709 records, not the new audit catalog. No rollback, repeat publication, local upload, workflow/provider/exporter or plan change is performed.
- Evidence: [static review](../reports/review/2026-11-04.json), [local gates](../reports/review/2026-11-04-gates.json), [release preflight](../reports/review/2026-11-04-release-preflight.json). No candidate package, lifecycle hook, plugin, test, installer, binary, browser, server, Python environment, MCP server, native helper or candidate subprocess was executed. Static review does not prove runtime safety or compatibility.

## 2026-11-03 — Daily fixed-source review

- Beijing Tuesday; no weekly reconciliation is due. Isolated codex/review-new-candidates-20261103 continues audit dfb0795a58279da8e2ec79bf233888f74cc41220 and contains unchanged main 6dee785987fb983e4d585afd95abc155d112e3ab. Original dirty checkout and both untracked m40 files are hash-verified unchanged.
- Frozen PR #2: 20cf8532976e520af61e346b44d417152ffcd6fa. Queue 8402 = 1654 already-listed + 6701 ready + 47 discovery-held. Processed 117 fixed identities (59 new keys, 58 changed commits), retaining 6584 exact historical decisions. Fresh outcomes: reviewed 10, held 24, duplicate 44, source-conflict 31, fixture 8; no fresh non-plugin, unavailable, structural-rejected or catalog-excluded. Pending 0.
- Catalog 4498 = 1450 reviewed + 3043 held + 5 excluded. All 4464 prior catalog snapshots remain unchanged. New admissions: Turkish Language, Image Zoom, Output Style, UI Fit, Conversation Import, Oh My Claude, Git Graph View, Prompt Recall, Russian Language and Freeweb. Versioned README/engines evidence counts alongside peers; Freeweb names the older 0.1.1-rc.2 host contract and is not certified for newer hosts. Checked-in dynamic keeper and injected-client text was inspected without execution.
- Holds record absent source/build bindings, versioned compatibility, repository/asset licensing, external credential contracts and authorization boundaries. DSH Balance fails open when its optional connection admission service is absent. Cmd Guard direct filesystem trash operations do not establish session read-only enforcement. Second Engine declares unavailable approvals and a full-access fallback. These are static evidence gaps, not runtime test results.
- Numeric GitHub identity preserves Reactive Resume's existing catalog mapping. Clawock is substantive despite its examples path; npm gitHead differs from its new frozen commit, so source-conflict takes precedence over the path heuristic. Zotero's absolute-path Hello World package and OmniMux's empty-result design scaffold are fixtures. Duplicate decisions do not re-certify or replace older catalog snapshots.
- Discovery run 41536561989 failed partially: 5 queries, 60 repositories, 54 manifests and one oversized response for ice5kysl/dsh-insights. Attempt 2026-11-02T22:21:49.502Z; successful watermark remains 2026-11-01T22:54:06.121Z. Valid partial results are retained in PR #2; discovery is incomplete.
- Node 22.23.1 local gates pass: npm run check (125 tests, validate/docs/type/format), complete ledger, git diff --check and NEXT_PUBLIC_SITE_URL=https://dshplugin.net npm run build. Export contains 45046 files, beyond the previously authenticated 20000-file Pages ceiling. Count and source-SHA expectations advance mechanically without removing regression assertions.
- PR #2 remains MERGEABLE but UNSTABLE at the frozen head; Pages SUCCESS is distinct from quality run 41536855209 action_required. Previous audit PR #28 at dfb0795a has quality SUCCESS and Pages FAILURE. This update targets only the cumulative audit PR #28; fresh exact-head checks are required. No merge or production deployment is allowed while release gates fail.
- Current Cloudflare API read returns 401. Provider configuration and canonical deployment cannot be refreshed; same-production-SHA quality-before-deploy dependency remains unproved. Read-only HTTP root/plugins/review return 200; /en/ returns 301 to /. Public 1020 and evidence 689 URL sets exactly match unchanged main's 1709 records, not the new audit catalog. No rollback, repeat publication, local upload, workflow/provider/exporter or plan change is performed.
- Evidence: [static review](../reports/review/2026-11-03.json), [local gates](../reports/review/2026-11-03-gates.json), [release preflight](../reports/review/2026-11-03-release-preflight.json). No candidate package, lifecycle hook, plugin, test, installer, binary, browser, server, Python environment, MCP server, native helper or candidate subprocess was executed. Static review does not prove runtime safety or compatibility.

## 2026-11-02 — Daily fixed-source review and weekly reconciliation

- Beijing Monday. Isolated codex/review-new-candidates-20261102 continues audit 11bd01640fcca5575b96b69efa7c9c875ac7e4c5 and contains unchanged main 6dee785987fb983e4d585afd95abc155d112e3ab. Original dirty checkout and two untracked m40 files are hash-verified unchanged.
- Frozen PR #2: d2d64b4c52093483a0fb5c6a24556751bd415cab. Queue 8343 = 1654 already-listed + 6642 ready + 47 discovery-held. Processed 258 changed identities (109 new keys, 149 changed commits), preserving 6384 exact historical decisions. Fresh dispositions: reviewed 5, held 53, duplicate 105, source-conflict 56, fixture 32, non-plugin 4, unavailable 3. Pending 0.
- Catalog 4464 = 1440 reviewed + 3019 held + 5 excluded. All 4406 prior catalog snapshots are unchanged. New reviewed native plugins: Carrick Optimize, System1, Jiuwen Adapter, Mulqi GetFable and Shelfry. README/engines/dsh.compatibility evidence is considered alongside peers; no runtime compatibility is inferred. Reasonix is configuration-only. Three unavailable fixed manifests returned 404 through both raw and GitHub contents reads.
- Numeric repository IDs resolve dsh-tauri-desk redirects and preserve the existing Reactive Resume and Memex/dsh-memory catalog IDs. The first test run exposed those two duplicate proposals; they were corrected in data, preserving the existing regression assertions. Duplicate decisions do not re-certify newer source against old retained catalog snapshots.
- Weekly totals reconcile across main, PR #2, prior/current audit and contributor PRs #32/#33/#35. Main catalog remains 1709 (1020/688/1); PR #33 has 1710 (1021/688/1), the other contributor refs 1709. No duplicate candidate/ledger keys, missing ledger records, catalog mapping failures, non-40-character source commits or generated README drift remain. The current ledger totals 6642: source-conflict 1475, held 1890, duplicate 2110, reviewed 315, fixture 516, non-plugin 241, excluded 3, unavailable 88, structural-rejected 4. These ledger totals describe the current queue, not the historical catalog totals.
- Latest discovery run 41359400093 succeeds: 5 queries, 60 repositories, 49 manifests, 0 errors; attempt and success watermark 2026-11-01T22:54:06.121Z. PR #2 includes this watermark. Preceding run 41336647994 was partial: 83 manifests, three oversized responses (ntars/Ondra, sickn33/agentic-awesome-skills, gmh5225/awesome-game-security), valid results retained. Bounded incremental discovery is not exhaustive coverage.
- Local Node 22.23.1 gates pass: npm run check (125 tests, including validate/docs/type/format), complete ledger, git diff --check and NEXT_PUBLIC_SITE_URL=https://dshplugin.net npm run build. Export: 8940 static pages and 44706 files, beyond the previously authenticated 20000-file Pages ceiling.
- PR #2 remains MERGEABLE but UNSTABLE at the frozen head: Pages SUCCESS is separate from quality run 41359558703 action_required. Prior audit PR #28 head 11bd0164 has quality SUCCESS and Pages FAILURE. The current push updates only cumulative audit PR #28 and requires new exact-head checks; no merge or production deployment while gates fail. Contributor PRs #32/#33/#35 are also UNSTABLE, with action_required workflows and no Pages preview check. #33's unknown compatibility and #32/#35 source replacements require separate review decisions.
- Fresh Cloudflare API read returns 401; current canonical deployment/configuration cannot be provider-certified. Same-production-SHA CI-before-deploy dependency remains unproved. HTTP root/plugins/review return 200 and /en/ returns 301 to /. Public 1020 and evidence 689 URL sets match main's 1709 records; this is not the new audit deployment. No rollback, retry publication, local upload, workflow/provider/exporter change or plan change is performed.
- Next week: separately resolve export capacity and checked-SHA production gating; restore provider reads, resolve action_required workflows and contributor compatibility/source questions; continue immutable review and preserve partial discovery results.
- Evidence: [static review](../reports/review/2026-11-02.json), [local gates](../reports/review/2026-11-02-gates.json), [weekly reconciliation](../reports/review/2026-11-02-weekly.json), [release preflight](../reports/review/2026-11-02-release-preflight.json). No candidate package, hook, test, installer, binary, browser, server, Python environment, MCP server, native helper or candidate subprocess was executed. Static review does not prove runtime safety or compatibility.

## 2026-11-01 — Daily fixed-source review

- Beijing Sunday; no weekly reconciliation is due. The isolated date branch continues audit 3418a63598d884201cab083c159eca19bca1c0bf, containing unchanged main 6dee785987fb983e4d585afd95abc155d112e3ab. Original checkout changes were preserved and their hashes rechecked.
- Frozen PR #2: a441e32cac9626d2439c73a6b8622fc34283677f. Queue 8233 = 1653 already-listed + 6533 ready + 47 discovery-held. Processed 157 fixed identities (115 new keys, 42 changed commits), preserving 6376 exact historical decisions. Fresh outcomes: 7 reviewed, 53 held, 54 duplicate, 23 source-conflict, 3 non-plugin, 16 fixture and 1 unavailable. No fresh structural-rejected or catalog-excluded entries. Pending 0.
- Catalog 4406 = 1435 reviewed + 2966 held + 5 excluded; all 4346 prior catalog snapshots remain unchanged. Blobby Pet, ASK First, Ripple, One Click Update, LLM API Call Tuning, Web Mobile and Bilibili have fixed native source, installation mapping, repository/package licensing and versioned DSH declarations. PowerShell and C# helper text was read without compilation or execution; reviewed does not mean runtime safe.
- Version declarations in README and engines count alongside peers. CodeGraph and Xerj only configure the official MCP client; Full Access only overrides official permission rows, so these are non-plugin packages. Solar Bench and Plugin Toolkit have real native implementations; their actual fixtures remain separate. Three apparent source mismatches were checked by repository id and are distinct repositories, not verified renames. NanGePlus/dsh-hello fixed manifest returned 404 through both raw and GitHub contents endpoints.
- Holds distinguish missing compatibility, license or install mapping, built/native companion identity, raw route authorization and automatic execution boundaries. Auto Preset Guard prevents shutdown promotion to Full access, but its missing-integration fallback still needs permission-boundary evidence. Archive size/retention limits are not absence: large voice/client files were obtained through bounded fixed-commit raw requests. No historical catalog snapshot is re-certified by a duplicate decision.
- Discovery run 41248729750 failed partially: 5 queries, 60 repositories, 55 manifests and two oversized responses (stablyai/orca, jkzero87/dsh-desktop-linux). Valid results retained. Latest attempt 2026-10-31T22:33:53.411Z; last successful watermark 2026-10-31T13:42:52.740Z. Discovery is not complete.
- Local gates pass on Node 22.23.1: npm run check (125 tests), complete-ledger, generated README/type/format checks, git diff --check and NEXT_PUBLIC_SITE_URL=https://dshplugin.net npm run build. Export: 8824 static pages, 44126 files. Existing count/source regression expectations advance mechanically; their assertions remain intact.
- Fresh authenticated provider evidence confirms prior audit preview 623531d9-748f-4735-acbf-e308606500b4 failed the 20000-file asset limit. Same-production-commit CI-before-deploy dependency remains unproved. No workflow, exporter, provider, plan or production changes are mixed into this audit.
- PR #2 remains UNSTABLE at the frozen head: Cloudflare preview SUCCESS is separate from quality run 41248887362, action_required with zero jobs. Only cumulative audit PR #28 is updated, subject to fresh exact-head CI/preview checks. No merge or production deployment is performed while gates fail.
- Read-only HTTP root/plugins/review return 200; /en/ returns 301 to /. Public 1020 and evidence 689 URL sets match unchanged main's 1709 records. Canonical production f2e32f47-7e17-4b05-ac53-ff129d91acc8 is provider-verified successful on main 6dee7859; it is not the 4406-record audit deployment.
- Evidence: [fixed-source review](../reports/review/2026-11-01.json), [local gates](../reports/review/2026-11-01-gates.json), [release preflight](../reports/review/2026-11-01-release-preflight.json). No candidate package, hook, test, installer, binary, browser, server, Python environment, MCP server, native helper or candidate subprocess was executed. Static review does not prove runtime safety or compatibility.

## 2026-10-31 — Daily fixed-source review

- Beijing Saturday; no weekly reconciliation is due. The isolated date branch continues audit 0b2c6e41db9180e7951deb6a759629d54b82fa13, which contains unchanged main 6dee785987fb983e4d585afd95abc155d112e3ab. The original dirty checkout remains untouched.
- Frozen PR #2: daf4022bcfb75b9009ca02310dcd462e42121e99. Queue 8118 = 1653 listed + 6418 ready + 47 discovery-held. Processed 117 fixed identities (73 new keys, 44 changed commits), retaining 6301 exact historical decisions. Fresh outcomes: 5 reviewed, 34 held, 49 duplicate, 22 source-conflict, 4 non-plugin and 3 fixture. No fresh unavailable, structural-rejected or catalog-excluded entries. Pending 0.
- Catalog 4346 = 1428 reviewed + 2913 held + 5 excluded. All 4307 prior catalog snapshots remain unchanged. Provider Proxy, Todos DIY, Island Bridge, DeepSeek Usage and Rewind have fixed manifest/patch and native source evidence, mapped installation, repository/package licensing and explicit versioned DSH declarations. The Swift helper and installer text were only read; no runtime compatibility claim follows from static review.
- Versioned declarations in engines, dsh compatibility fields and README are recognized instead of requiring a DSH peer field alone. Reasonix and three kkiyama117 configuration bundles are non-plugin; disposable live checks and two acceptance pilots are fixtures. DSH Evolve is the multi-package repository's native representative; Prompt Compact's intentionally empty opt-in patch is not itself a reason for rejection. Two repository renames were verified by repository id, preserving the historical catalog records.
- Holds document installation/package-output gaps, license and character-asset scope, missing version contracts, conditional or raw-route authorization, model-controlled confirmation and automatic execution policy, and unpinned companion downloads. Source/archive capture limits do not prove remote absence. Expanded captures resolve previously truncated native files without claiming complete dependency or tarball equivalence.
- Discovery run 41141801152 succeeded: 5 queries, 60 repositories, 53 manifests and zero reported query errors. Latest attempt/success watermark is 2026-10-30T23:01:08.800Z. This is bounded incremental coverage, not exhaustive discovery.
- Full local gates pass on Node 22.23.1: npm run check (125 tests), complete-ledger, generated README/type/format checks, git diff --check and production-origin build. Export: 8704 static pages and 43526 files, above the provider-observed 20000-file limit. Existing regression snapshot counts and source SHA expectations are mechanically advanced; assertions are retained.
- Fresh authenticated provider evidence confirms the previous audit-head preview aa8cf737-8ea5-43a5-a87e-578abae26a4e failed the 20000-file asset limit. Same-production-commit CI-before-deploy dependency remains unproved. No workflow, provider, production, plan or exporter change is mixed into this audit.
- PR #2 is UNSTABLE at the frozen head: Cloudflare preview SUCCESS is separate from quality run 41142017445, which is action_required with zero jobs and no detailed required action exposed. Only cumulative audit PR #28 is updated, subject to fresh exact-head checks. No merge or production release is performed while gates fail.
- Read-only HTTP root/plugins/review return 200; /en/ returns 301 to /. Public 1020 and evidence 689 URL sets match unchanged main's 1709 records. Canonical production f2e32f47-7e17-4b05-ac53-ff129d91acc8 is provider-verified successful on main 6dee7859. This is the existing release, not the 4346-record audit deployment.
- Evidence: [fixed-source review](../reports/review/2026-10-31.json), [local gates](../reports/review/2026-10-31-gates.json) and [release preflight](../reports/review/2026-10-31-release-preflight.json). No candidate package, hook, test, installer, binary, browser, server, Python environment, MCP server, native helper or candidate subprocess was executed. Static review does not prove runtime safety or compatibility.

## 2026-10-30 — Daily fixed-source review

- Beijing Friday; no weekly reconciliation is due. The isolated date branch continues audit 060d33e2703d1889b202fb34ca4c842e89e20a6e, which contains unchanged main 6dee785987fb983e4d585afd95abc155d112e3ab. Original dirty checkout remains untouched.
- Frozen PR #2: 13fa12a0c2f10544acc40b131a835d6f40adf47e. Queue 8045 = 1653 listed + 6345 ready + 47 discovery-held. Processed 123 fixed identities (68 new keys, 55 changed commits), retaining 6222 exact historical decisions. Fresh outcomes: 9 reviewed, 43 held, 37 duplicate, 19 source-conflict, 9 non-plugin, 5 fixture and 1 unavailable. No fresh structural-rejected or catalog-excluded entries. Pending 0.
- Catalog 4307 = 1423 reviewed + 2879 held + 5 excluded. All 4255 prior catalog snapshots remain unchanged. Nine admissions have fixed manifests/patches, native sources, mapped installation, licensing and versioned DSH declarations. Collaboration Client's authenticated connection and host/origin checks, Git Plugin Sync's host plugin-manager and destructive-action confirmation, OpenRouter/ZAI credential use and System One's optional automatic decisions retain explicit risk disclosures. No runtime claims are inferred from static checks.
- Native implementation is distinguished from official MCP configurations/persona presets and diagnostic probes. Clawock and OpenViking examples remain substantive native packages with conflicting npm gitHead, not fixtures. Holds cover installation, compatibility, license/asset scope, missing or bounded companion artifacts, unproven raw-route authorization and approval-policy overrides. Plannotator's dual root licenses and Pet's code/asset license split are resolved without implying that their other holds are cleared. Archive capture limits do not prove remote absence.
- Discovery run 40972572574 is partial: 5 queries, 60 repositories, 50 manifests and one oversized-response error for stablyai/orca. Last attempt 2026-10-29T23:21:43.095Z; retained successful watermark 2026-10-29T14:27:05.770Z. Valid results retained; discovery is incomplete and not exhaustive.
- Full local gates pass on Node 22.23.1: npm run check (125 tests), complete-ledger, README/type/format checks, git diff --check and production-origin build. Export: 8626 static pages, 43136 files. Existing regression snapshot counts and source SHA expectations are mechanically advanced to this frozen queue; assertions are retained.
- Fresh authenticated provider evidence confirms prior audit-head preview 90c363f9-df1a-4e04-94c0-0e61429b93ad failed the 20000-file asset limit after its successful Next build. Same-production-commit CI-before-deploy dependency remains unproved. No workflow, provider, production, plan or exporter change is mixed into this audit.
- PR #2 is UNSTABLE at the frozen head: Cloudflare preview SUCCESS is separate from quality run 40972903482, which is action_required with zero jobs and no detailed required action exposed. Only cumulative audit PR #28 is updated, subject to fresh exact-head checks. No merge or production release is performed while gates fail.
- Read-only HTTP root/plugins/review return 200; /en/ returns 301 to /. Public 1020 and evidence 689 URL sets match unchanged main's 1709 records. Canonical production f2e32f47-7e17-4b05-ac53-ff129d91acc8 is provider-verified successful on main 6dee7859. This is the existing release, not the 4307-record audit deployment.
- Evidence: [fixed-source review](../reports/review/2026-10-30.json), [local gates](../reports/review/2026-10-30-gates.json), [release preflight](../reports/review/2026-10-30-release-preflight.json). No candidate package, hook, test, installer, binary, browser, server, Python environment, MCP server, native helper or candidate subprocess was executed. Static review does not prove runtime safety or compatibility.

## 2026-10-29 — Daily fixed-source review

- Beijing Thursday; no weekly reconciliation is due. The isolated date branch continues audit 45e1875ce96763abbe11fc3ba2589dc17ae48cdc, which contains unchanged main 6dee785987fb983e4d585afd95abc155d112e3ab. Original dirty checkout remains untouched.
- Frozen PR #2: 37b2959eff6ff15fe35215ee911976f054b29e99. Queue 7977 = 1653 listed + 6277 ready + 47 discovery-held. Processed 155 fixed identities (123 new keys, 32 changed commits), retaining 6122 exact historical decisions. Fresh outcomes: 11 reviewed, 52 held, 66 duplicate, 18 source-conflict, 6 fixture and 2 non-plugin; no fresh unavailable, structural-rejected or catalog-excluded. Pending 0.
- Catalog 4255 = 1414 reviewed + 2836 held + 5 excluded. All 4192 previous catalog snapshots remain unchanged. Admissions have fixed manifest/patch and native source, mapped installation, licensing and versioned DSH claims. Desktop Sidecar PowerShell and native FFI sources were read only; Codex Pets embeds Electron 43.3.0 macOS hashes matching the official release checksum metadata. No binary was downloaded or executed, and optional community pet rights are outside the built-in asset review.
- Native implementations are distinguished from official MCP configuration, mock/provider probes and additional repository manifests. The examples-path clawock-dsh remains a substantive native package with a conflicting npm gitHead, not a fixture; existing regression assertions caught and prevented a heuristic misclassification. Holds record installation, license/asset scope, versioned compatibility, missing or bounded/companion artifacts and HTTP authorization gaps. Archive or text capture limits do not prove remote absence.
- Discovery run 40786332706 is partial: 5 queries, 60 repositories, 47 manifests and 2 oversized-response errors (yangheng95/opencorvus and gmh5225/awesome-game-security). Last attempt 2026-10-28T23:18:07.845Z; retained successful watermark 2026-10-28T14:05:07.917Z. Valid results retained; discovery is incomplete and not exhaustive.
- Local gates pass on Node 22.23.1: npm run check (125 tests), complete-ledger, generated README/type/format checks, git diff --check and production-origin build. Export: 8522 static pages, 42616 files. Fresh authenticated provider logs confirm prior audit-head preview 6030fb2a-8e47-4b8f-95c4-19fb9a0db34d failed the 20000-file asset limit. Same-production-commit CI-before-deploy dependency also remains unproved. No workflow, provider, production, plan or exporter change is mixed into this audit.
- PR #2 is UNSTABLE at the frozen head: Cloudflare preview SUCCESS is separate from quality run 40786577594, which is action_required with zero jobs and no detailed required action exposed. Only cumulative audit PR #28 is updated, subject to fresh exact-head checks. No merge or production release is performed while gates fail.
- Read-only HTTP root/plugins/review return 200; /en/ returns 301 to /. Public 1020 and evidence 689 URL sets match unchanged main's 1709 records. Canonical production f2e32f47-7e17-4b05-ac53-ff129d91acc8 is provider-verified successful on main 6dee7859. This is the existing release, not the 4255-record audit deployment.
- Evidence: [fixed-source review](../reports/review/2026-10-29.json), [local gates](../reports/review/2026-10-29-gates.json), [release preflight](../reports/review/2026-10-29-release-preflight.json). No candidate package, hook, test, installer, binary, browser, server, Python environment, MCP server, native helper or candidate subprocess was executed. Static review does not prove runtime safety or compatibility.

## 2026-10-28 — Daily fixed-source review

- Beijing Wednesday; no weekly reconciliation is due. The isolated date branch continues audit 579ae01aa65cf2e879511240d5b7ff554fe23c25, which contains current main 6dee785987fb983e4d585afd95abc155d112e3ab. Original dirty checkout remains untouched.
- Frozen PR #2: 43a49b1a34a23f8ef6ecbf2af2befa4339aa58bc. Queue 7853 = 1653 listed + 6154 ready + 46 discovery-held. Processed 146 fixed identities (89 new keys, 57 changed commits), retaining 6008 exact historical decisions. Fresh outcomes: 2 reviewed, 46 held, 49 duplicate, 30 source-conflict, 13 fixture and 6 non-plugin. Pending 0.
- Catalog 4192 = 1403 reviewed + 2784 held + 5 excluded. All 4144 previous catalog snapshots remain unchanged. Command Centre and Desktop Notify have fixed source/install identity, repository/package licensing, native entries and explicit README DSH 0.2.1-rc.3 compatibility claims. Upstream test claims are not local runtime proof. Desktop Notify's optional host subprocess fallback is disabled by its patch.
- RSI and FIST only adapt official MCP clients, Reasonix configures official ACP/subagent plugins, two persona presets contain no native implementation, and MyGo is an application host component. Installation probes and the BotHarness todo example remain fixtures. Holds cover installation, license scope, generated/companion artifacts, versioned compatibility and authorization/execution boundaries. Closet's raw HTTP routes and caller-provided workspace paths are held despite exact npm identity. Capture limits do not imply remote source unavailability.
- Discovery run 40598872598 succeeded: 5 queries, 60 repositories, 72 manifests, 0 errors. Last attempt/success watermark 2026-10-27T22:59:32.724Z. This is bounded incremental coverage, not exhaustive discovery.
- Full local validation passes: npm run check (125 tests), complete-ledger, generated README/type/format checks, git diff --check and production-origin build. Export: 8396 static pages, 41986 files. Fresh Cloudflare authenticated read confirms the prior audit-head preview failed output validation after a successful Next build: Pages only supports 20000 files. Same-production-commit quality-before-deploy dependency also remains unproved. Neither gate is bypassed; no workflow, provider, production or exporter changes are mixed into this audit.
- Read-only HTTP root/plugins/review return 200; /en/ returns 301 to /. Public 1020 and evidence 689 URL sets match unchanged main's 1709 records. Provider canonical production f2e32f47-7e17-4b05-ac53-ff129d91acc8 points to main 6dee7859 and succeeded. This is the existing release, not today's audit deployment.
- Evidence: [fixed-source review](../reports/review/2026-10-28.json), [local gates](../reports/review/2026-10-28-gates.json), [release preflight](../reports/review/2026-10-28-release-preflight.json). Only cumulative audit PR #28 is updated, subject to exact-head checks. No merge or production deployment is performed while release gates fail. No candidate code or lifecycle hooks were executed. Static review does not prove runtime safety or compatibility.

## 2026-10-27 — Daily fixed-source review

- Beijing Tuesday; no weekly reconciliation is due. Isolated date branch continues audit 31c95e9ada6c1090c364ca07ac4f516531eee47a, which contains current main 6dee785987fb983e4d585afd95abc155d112e3ab. Original dirty checkout remains untouched.
- Frozen PR #2: fe64dee18a9484592475658e6636f85f83422d65. Queue 7764 = 1653 listed + 6065 ready + 46 discovery-held. Processed 142 fixed identities (87 new keys, 55 changed commits), retaining 5923 exact historical decisions. Fresh outcomes: 9 reviewed, 48 held, 60 duplicate, 21 source-conflict, 3 fixtures and 1 non-plugin. Pending 0.
- Catalog 4144 = 1401 reviewed + 2738 held + 5 excluded; all 4087 prior catalog records remain unchanged. Nine admissions have fixed source/install identity, repository and package license evidence, native entrypoints and versioned DSH declarations. Swift and shell helper sources were read as text only; prepare hooks were never run.
- Reasonix only configures official ACP/subagent plugins and is non-plugin; Lead Mode registers native skill/command implementations. README version declarations count as compatibility claims when peer fields omit them. Media Filter has MIT evidence in LICENSE.en; ANet root uses modified Apache terms distinct from its plugin package. Conditional connection authentication, unguarded raw routes, installation mapping and companion-artifact gaps retain explicit holds.
- Discovery run 40417803936 is partial: 5 queries, 60 repositories, 45 manifests, one oversized response for stablyai/orca. Last attempted 2026-10-26T23:09:58.586Z; last successful watermark 2026-10-26T14:22:32.813Z. Valid results retained; this is not exhaustive discovery.
- Full local gates pass on Node 22.23.1: npm run check (125 tests), complete-ledger, generated README/type/format checks, diff check and production-origin build. Export: 8300 static pages, 41506 files, above the previously verified 20000-file ceiling.
- Cloudflare API read returns 401, so current provider configuration and canonical deployment are unverified. Prior audit-head preview failed; the previously verified 20000-file ceiling and same-production-commit CI dependency remain unresolved. Only cumulative audit PR #28 is updated, subject to fresh exact-head checks. PR #2 preview success does not satisfy audit or production gates.
- Read-only HTTP root/plugins/review return 200; /en/ returns 301 to /. Public 1020 and evidence 689 URL sets match unchanged main. Production remains 1709 records. No merge, production deployment, workflow/provider change or local upload is performed while release gates fail.
- Evidence: [fixed-source review](../reports/review/2026-10-27.json), [local gates](../reports/review/2026-10-27-gates.json), [release preflight](../reports/review/2026-10-27-release-preflight.json). No candidate code or lifecycle hooks were executed. Static review does not prove runtime safety or compatibility.

## 2026-10-26 — Daily static review and Monday reconciliation

- Frozen PR #2: 95793221767fbf429d701f6cd164a999c8040260; prior audit e517505df29f438c0a20f0b72e22c8ea4e62d333. Current main 6dee785987fb983e4d585afd95abc155d112e3ab is already contained. Original dirty checkout was preserved.
- Queue 7675 = 1653 listed + 5978 ready + 44 discovery-held. Processed 228 fixed identities (121 new keys, 107 changed commits), retained 5750 exact historical decisions. Fresh outcomes: 10 reviewed, 80 held, 86 duplicate, 33 source-conflict, 15 fixtures, 2 unavailable and 2 non-plugin. Pending 0.
- Catalog 4087 = 1392 reviewed + 2690 held + 5 excluded; prior 3997 catalog snapshots unchanged. LICENSE headings, actual native implementations and runtime versus JSDoc imports override heuristic classifications. Lifecycle and capability risks remain explicit.
- Full local gates pass: npm run check (125 tests), complete-ledger, README/type/format checks, diff check and production-origin build. Export: 8186 pages, 40936 files; still above the previously provider-verified 20000-file ceiling.
- Cloudflare API is unauthorized today (401); provider configuration and production records cannot be freshly verified. PR #2 preview SUCCESS is separate from action_required quality. PR #28 needs fresh exact-head checks; no merge or production deployment is authorized while the file ceiling and production CI dependency remain unresolved.
- Current HTTP root/plugins/review return 200; /en/ returns 301 to /. All 1020 published and 689 evidence URLs match main, not the new audit catalog. Latest discovery is partial: 5 queries, 60 repositories, 61 manifests, 2 oversized responses. Valid results retained; latest queue is current but discovery is not exhaustive.
- Weekly comparison covers main, PR #2, PR #28 checkpoint/current audit, PRs #32/#33, and read-only original WIP. Current audit has no duplicate keys/ids/repositories, invalid commits, missing decisions, catalog mapping failures or README drift. Other PRs are not automatic merge targets.
- See [daily evidence](../reports/review/2026-10-26.json) and [weekly report](../reports/review/2026-10-26-weekly.md). No candidate code or lifecycle hooks were executed. Static review does not prove runtime safety or compatibility.

## 2026-10-25 — Daily fixed-source review

- Beijing Sunday; no weekly reconciliation is due. Isolated date branch
  `codex/review-new-candidates-20261025` continues audit commit
  `50460861584c14a02f569ccaa5a5a1522fa74978`, which contains current main
  `6dee785987fb983e4d585afd95abc155d112e3ab`. Original checkout WIP is preserved.
- Frozen PR #2: `963a82c1fa737227d42bc368e62e219c8cab5b51`.
  Queue: 7,554 = 1,653 already-listed + 5,858 ready + 43 discovery-held.
  Processed 188 fixed identities: 106 new keys and 82 changed commits;
  5,670 exact key/commit decisions retain their prior outcomes and dates.
- Fresh dispositions: 4 reviewed, 67 held, 52 source-conflict, 44 duplicate,
  18 fixture/archive, 2 non-plugin and 1 unavailable. No fresh catalog-excluded
  or structural-rejected records; pending is zero. All 187 available fixed
  manifest/patch pairs match; one fixed manifest returns 404.
- Catalog: 3,997 = 1,382 reviewed + 2,610 held + 5 excluded. The original
  3,926 retained catalog snapshots remain unchanged. New reviewed entries are
  EDA Review, AuraCardea, Trace Waterfall and Session Delete, with explicit Git
  source, licensing, DSH contracts, native entries and same-commit archive checks.
  Lifecycle and capability evidence are recorded; static review is not runtime proof.
- Reasonix and Xerj only configure official ACP/MCP clients and are non-plugin.
  Corn diagnostic probes are fixtures; its repository and package license is
  PolyForm-Noncommercial-1.0.0, not unresolved. SSiD's fixed desktop README says
  `shell/profile-template` remains the live release baseline: three foreign-source
  vendor packages are source-conflicts and four own components are duplicates,
  not archived templates. Regression checks preserve that distinction.
- Held records retain concrete installation, licensing, generated/companion
  artifact, DSH version, HTTP authorization and execution-policy evidence gaps.
  Archive or text limits are not assertions that remote files are absent.
  No candidate package, hook, entrypoint, test, installer, binary, browser,
  server, Python environment, MCP server, native helper or candidate subprocess ran.
- Local gates pass on Node 22.23.1: `npm run check` (122 tests), complete ledger,
  generated bilingual README checks, `git diff --check` and production-origin
  build. Output: 8,006 static pages and 40,036 files.
- Cloudflare read access is restored. Provider logs for the prior audit-head
  deployment `a78f75ea-ad1f-4d55-b848-02effb69d844` explicitly report the 20,000-file
  Pages limit. Current output exceeds that limit. The independent Git-integrated
  build also lacks a proved dependency on successful same-production-commit
  GitHub quality. Neither gate is bypassed; no workflow/provider/plan changes.
- PR #2 preview succeeds, but exact-head quality run 40135314084 is
  `action_required` with zero jobs; the specific required action is not exposed.
  Only audit PR #28 is updated. Its new head requires fresh quality and preview
  success; no merge or production deployment is claimed here.
- Discovery run 40135184070 is partial: 5 queries, 60 repositories, 48 manifests,
  three response-size errors (gmh5225/awesome-game-security, stablyai/orca,
  steveseguin/b70-optimization-lab). Latest attempt 2026-10-24T21:39:49.148Z;
  last successful watermark 2026-10-24T16:40:56.357Z. Valid results are retained;
  this is not exhaustive discovery.
- Production deployment `f2e32f47-7e17-4b05-ac53-ff129d91acc8` is provider-verified
  successful at unchanged main. Read-only HTTP confirms root/plugins/review 200,
  legacy `/en/` 301 to `/`, and exact main IDs: 1,020 public plus 689 held/excluded.
  Production remains 1,709 records, not the 3,997-record audit branch.
- Evidence: [fixed-source review](../reports/review/2026-10-25.json),
  [local gates](../reports/review/2026-10-25-gates.json) and
  [release preflight](../reports/review/2026-10-25-release-preflight.json).
  Static review does not prove runtime safety or compatibility.

## 2026-10-20 — Daily fixed-source review

- Beijing Tuesday; no weekly reconciliation was due. Original checkout WIP and
  m40 artifacts remain untouched. Isolated branch
  `codex/review-new-candidates-20261020` continues audit
  `d0f07f3faf06936855781dc93481ed2d18776427`, containing origin/main
  `6dee785987fb983e4d585afd95abc155d112e3ab`. Only cumulative audit PR #28 is
  updated; discovery PR #2 and independent PRs #32/#33 are not merge targets.
- Frozen PR #2: `c965153ad0642372882b5a8639e360ff6d68985d`.
  Queue 6,924 = 1,656 already-listed + 5,227 ready + 41 discovery-held.
  Processed 183 fixed identities: 64 new keys and 119 changed-source records;
  5,044 exact key/commit decisions preserve original dates and outcomes.
  All 183 fixed manifest/patch pairs match. Of 42 possible catalog representatives,
  41 archive manifest/patch pairs match and one archive exceeds the 25 MB capture
  ceiling; that limitation is not evidence of upstream unavailability.
- Fresh dispositions: 2 catalog-reviewed, 37 catalog-held, 82 duplicate/superseded,
  46 source-conflict, 14 example/fixture/archive and 2 non-plugin-package.
  Fresh catalog-excluded, unavailable and structural-rejected: 0; pending: 0.
  Ledger 5,227 = 262 catalog-reviewed + 1,307 catalog-held + 3 catalog-excluded +
  1,686 duplicate/superseded + 1,251 source-conflict + 425 fixture/archive +
  214 non-plugin-package + 75 unavailable + 4 structural-rejected.
  Catalog 3,680 = 1,367 reviewed + 2,308 held + 5 excluded. All prior 3,641
  catalog records remain JSON-equivalent; duplicate revisions do not recertify
  or silently replace those retained snapshots. Discovery-held is a queue status,
  distinct from both catalog-held and ledger pending.
- Admissions: Caishen theme (MIT artwork scope, exact DSH engine, path-contained
  read-only asset routes and local prompt cards) and ZCode Coding Plan integration
  (versioned DSH contract, local credential-store access, provider network calls
  and redacted read-only status). Own Git installation, same-commit native patch
  and entry files, licensing, lifecycle and capability signals were inspected.
  Literal relative source closure was checked for these and three held packages;
  it is not an exhaustive dynamic/transitive dependency or runtime verification.
- Holds retain specific evidence gaps. Design Studio's same-origin generated HTML
  and POST API need an established host authorization boundary. Engram's global
  callId archive recall does not check the caller workspace in its inspected
  handler. Multitask's automatic WRITE_OWNER repair and guard/approval changes
  require execution-policy review. Trae's author warns of upstream terms/account
  risk; this is a source claim, not a legal determination. Voice-pack redistribution
  and television-dialogue scope remain distinct from MIT code licensing.
- AlphaSolve explicitly distinguishes published npm 0.4.0 from the current
  unpublished DSH-targeting source, so it is source-conflict. Character-extras has
  an empty patch; Answer-me-with-HTML is an empty entry plus official skill
  composition. Clawock and OpenViking are documented installable integrations
  despite their examples paths: their mismatched npm gitHeads, not path names,
  establish source-conflict. The SDLC mock is explicitly TEST-ONLY. Hyperion's Bun
  and Tauri repositories have different numeric IDs, leaving installation mapping
  unresolved rather than treating them as a rename.
- Discovery [run 39338221692](https://github.com/coolbat/awesome-dsh-plugins/actions/runs/39338221692)
  failed partially: 5 queries, 60 repositories, 65 manifests and two 5 MB response
  ceiling errors (Ephemeral-AI-Lab/layerfs, stablyai/orca). Valid results retained;
  latest attempt 2026-10-19T22:55:26.919Z, last successful watermark
  2026-10-18T16:35:30.489Z. This is not exhaustive discovery.
- See [daily evidence](../reports/review/2026-10-20.json),
  [local gates](../reports/review/2026-10-20-gates.json) and
  [release preflight](../reports/review/2026-10-20-release-preflight.json).
  Provider API returned HTTP 401, so current configuration, canonical production
  commit and logs cannot be refreshed. The last verified 20,000-file limit and
  unproven same-production-commit quality-before-deployment dependency remain
  independent release blockers. A source PR preview success does not certify
  audit PR #28 or production. No workflow/provider/plan/protection changes,
  candidate execution, automatic merge, local production deployment or rollback
  were performed by this review.
- Static review is evidence classification, not runtime safety or compatibility
  proof. Exact post-push checks and production HTTP observations are reported
  separately from the local source/build result.
- Node 22.23.1 passes 88/88 focused and 107/107 full tests, complete-ledger,
  README/type/format/whitespace gates and the production-origin build. Export:
  7,372 pages / 36,866 files / 540,225,333 bytes, above the last verified
  20,000-file ceiling. Local build success does not establish deployability.

## 2026-10-19 — Daily fixed-source review and weekly reconciliation

- Beijing Monday. Original checkout WIP and m40 artifacts remain untouched.
  Isolated dated branch `codex/review-new-candidates-20261019` continues audit
  `e229e5e2f2fc458c1c726f8924b4a4557e0c75eb`, containing latest origin/main
  `6dee785987fb983e4d585afd95abc155d112e3ab`. Only audit PR #28 is updated;
  discovery PR #2 and independently authored PRs #32/#33 are not merge targets.
- Frozen PR #2: `d5f5b2007a901ac04bb4c28c319e1bb6307d0cfb`.
  Queue 6,858 = 1,656 already-listed + 5,163 ready + 39 discovery-held.
  Processed 248 fixed identities: 133 new keys and 115 changed-source records;
  4,915 exact key/commit decisions preserve their original dates and outcomes.
  245 manifest/patch pairs match; three fixed manifests return 404 and are
  recorded unavailable. Archive capture remains bounded (25 MB compressed,
  100 MB uncompressed, 18 MB retained text, normally 300 KB per file).
- Fresh dispositions: 17 catalog-reviewed, 64 catalog-held, 81 duplicate/superseded,
  75 source-conflict, 4 example/fixture/archive, 3 non-plugin-package,
  3 unavailable and 1 structural-rejected. Fresh catalog-excluded: 0; pending: 0.
  Ledger 5,163 = 260 catalog-reviewed + 1,277 catalog-held + 3 catalog-excluded +
  1,676 duplicate/superseded + 1,229 source-conflict + 426 fixture/archive +
  213 non-plugin-package + 75 unavailable + 4 structural-rejected.
  Catalog 3,641 = 1,365 reviewed + 2,271 held + 5 excluded. All prior 3,560
  catalog rows remain byte-equivalent as JSON records; duplicate revisions do not
  recertify or silently replace those retained snapshots.
- Seventeen admissions cover Bilibili notes, MT MCP, confirmed session deletion,
  Jev gates, WSL file opening, read-only Git worktree status, boot compass,
  prompt forecast, turn recap, image viewer, model selector, thinking API,
  archived sessions, official UI cleanup and three reasoning-stream extensions.
  Fixed native entries/patches, licenses, public Git or exact npm identities,
  lifecycle scripts and versioned DSH claims were inspected. Thirty relative
  closure checks plus explicit Python/PowerShell/boot asset reads are bounded
  static evidence, not exhaustive transitive-dependency or runtime certification.
- Holds distinguish insufficient HTTP authorization from installation, artifact,
  licensing and version evidence. Restart force-kills any remaining old-port
  listener; GUI-auth URL tools expose a credential-bearing URL to model context;
  proxy/Git cleanup, approval-never modes and DNS-fail-open forwarding need policy
  acceptance. These are recorded concerns, not claims of demonstrated exploitation.
  Ulanworker uses Sustainable Use License 1.0; Portfolio has a commercial-attribution
  condition; MIT code does not settle theme, emblem or character asset rights.
- GitHub numeric repository ID confirms the BotHarness rename; retained identity
  is preserved. Its todo package is an explicit example. Reasonix is configuration
  only. Seiuna's scoped package is inserted under an unmatched unscoped patch name,
  so receives structural-rejected. Scene-template is an actual native module, not
  a starter template; it remains a duplicate of its repository representative.
- Discovery [run 39168370647](https://github.com/coolbat/awesome-dsh-plugins/actions/runs/39168370647)
  failed partially: 5 queries, 60 repositories, 91 manifests and two 5 MB response
  ceiling errors (steveseguin/b70-optimization-lab, gmh5225/awesome-game-security).
  Valid results retained. Attempt watermark 2026-10-18T21:33:47.976Z; last successful
  watermark 2026-10-18T16:35:30.489Z (run 39145665017). Not exhaustive discovery.
- See [daily evidence](../reports/review/2026-10-19.json),
  [local gates](../reports/review/2026-10-19-gates.json) and
  [weekly reconciliation](../reports/review/2026-10-19-weekly.json).
  The weekly report separately compares main, PR #2, prior PR #28, PRs #32/#33,
  the updated audit and the untouched user WIP; it checks counts, keys, catalog
  mappings, 40-character source SHAs and generated README drift.
  See the [weekly summary](../reports/review/2026-10-19-weekly.md) for anomalies
  and human decisions. Node 22.23.1 passes 85/85 focused and 104/104 full tests,
  complete ledger, README/type/format/whitespace gates and production-origin build.
  Two stale historical test expectations were corrected before rerunning all gates.
  Export produces 7,294 pages / 36,476 files / 534,558,308 bytes, exceeding the
  last verified 20,000-file limit; build success does not imply deployability.
- [Release preflight](../reports/review/2026-10-19-release-preflight.json) returned
  Cloudflare HTTP 401 at 2026-10-19T01:01:17.342Z. Provider configuration, build logs
  and canonical production commit cannot be refreshed. The last verified
  20,000-file ceiling and unproven same-commit CI-before-production dependency
  remain separate release gates. Existing workflows/provider configuration are
  unchanged; same-head GitHub quality and Cloudflare preview must be checked after
  push. A successful discovery preview does not certify audit or production.
- Read-only production checks at 2026-10-19T01:01:19Z: root, /plugins/, /review/
  return 200; /en/ returns 301 to root. Live exact IDs match main's 1,020 reviewed
  and 689 held/excluded, not this unmerged audit. No merge, rollback, local
  production deploy, manual upload, or deployment retry is performed.
- No candidate package, code, hook, test, installer, binary, browser/server,
  Python environment, native helper or MCP server was executed. Static review
  is not runtime safety or compatibility proof.

## 2026-10-18 — Daily fixed-source review

- Beijing Sunday; weekly reconciliation is not due. Original checkout WIP and
  m40 artifacts remain untouched. Isolated branch
  `codex/review-new-candidates-20261018` continues prior audit
  `d2d4b1b2db36dfd303dd36d140a230cf01e7c7fb`, containing latest origin/main
  `6dee785987fb983e4d585afd95abc155d112e3ab`. Only cumulative audit PR #28 is
  updated; discovery PR #2 is not a merge target.
- Frozen PR #2: `735e7013f38b7401cfe95501a2d30eaeda03a254`.
  Queue 6,725 = 1,656 already-listed + 5,030 ready + 39 discovery-held.
  Processed 237 fixed identities: 105 new keys and 132 changed-source identities;
  4,793 exact key/commit decisions retain their original dates and outcomes.
  All 237 fixed manifest/patch pairs match discovery evidence. Archive capture is
  bounded: 25 MB compressed / 100 MB uncompressed / 18 MB retained text, normally
  300 KB per file. Korean locale client was fully captured under an explicit
  800 KB exception. QinglanPierce archive patch has a BOM stripped by API text:
  decoded normalized contents match, not raw byte identity. It remains held.
- Fresh dispositions: 13 catalog-reviewed, 54 catalog-held, 114 duplicate/superseded,
  37 source-conflict, 18 example/fixture/archive and 1 non-plugin-package.
  Fresh excluded/unavailable/structural-rejected: 0; pending: 0.
  Ledger 5,030 = 249 catalog-reviewed + 1,229 catalog-held + 3 catalog-excluded +
  1,654 duplicate/superseded + 1,182 source-conflict + 426 fixture/archive +
  212 non-plugin-package + 72 unavailable + 3 structural-rejected.
  Catalog 3,560 = 1,348 reviewed + 2,207 held + 5 excluded. All prior 3,493
  catalog entries remain unchanged; duplicate newer revisions are not recertified.
- Thirteen admissions: DeepSeek Web Search, Spanish locale, Korean locale, Tower,
  Enter Keymap, vector session query, session search, UI reload, Nalikco Memory,
  the Subin Cost Meter fork, Usage State, Whale Pond and DeepSeek Search.
  Fixed license, native patch/entry, public Git or exact npm installation identity,
  lifecycle hooks and versioned DSH claims were inspected. Mixed historical/current
  compatibility declarations do not prove current runtime compatibility. Local
  relative-import closure checks are bounded; Nalikco dynamic plugin/store imports
  were explicitly included. Third-party/dynamic dependencies are not exhaustively
  certified. Disclosures include credentials, remote session content, filesystem
  persistence, model spending, subprocesses, subagents and privileged Git operations.
- Phone Bridge local-admin bypass, Tidy Display file reveal, WeKnora proxy/config,
  DSH UX usage routes, Offpeak session controls and Visual Memory raw file route
  remain held for authorization evidence. Agy's default permission skip, TurboWarp
  debugger control and LaTeX subprocess/output cleanup remain held for execution
  policy acceptance. This is not a claim of demonstrated exploitation.
  Genshin/NaiLong/character assets are not covered merely by MIT code licensing;
  QinglanPierce has additional prohibited-use terms. Source-only builds, external
  companions, local-only installations and unknown DSH versions remain separately held.
- Git Core has an empty patch and helper exports, so is infrastructure rather than
  a native plugin. LoopX repository rename is verified by matching repository ID;
  distinct forks are not aliases. FlyBot's source-conflicted companion is not cleared
  by its native social adapter. Previously reviewed snapshots are retained unchanged.
- Discovery [run 39071203272](https://github.com/coolbat/awesome-dsh-plugins/actions/runs/39071203272)
  succeeded: 5 queries, 60 repositories, 36 manifests, zero errors, partial=false.
  Attempt/success watermark: 2026-10-17T21:30:27.240Z. Earlier run 39049586901
  failed. This successful bounded batch is not exhaustive internet discovery.
- Local verification and production-origin build results are recorded in
  [gate evidence](../reports/review/2026-10-18-gates.json). Node 22.23.1 passes
  82/82 focused tests and 101/101 full tests, complete ledger, type/format/README
  checks and whitespace checks. A missing gate-report link target was first
  supplied as explicitly pending, then the full gates were rerun. Build produces
  7,132 pages and 35,666 files, above the last verified 20,000-file ceiling;
  local build success is not deployment success. Remote quality and
  Cloudflare preview must be checked against the pushed audit head; PR #2's
  successful preview is not evidence for the audit head.
- [Release preflight](../reports/review/2026-10-18-release-preflight.json) returned
  Cloudflare HTTP 401 at 2026-10-18T00:58:14.291Z. Current configuration,
  deployment logs and canonical production commit cannot be refreshed. The last
  verified 20,000-file ceiling and unproven same-commit CI-before-production dependency
  remain unresolved. Existing workflows and provider configuration are unchanged.
  No merge, rollback, manual upload or local production deployment is performed.
- Read-only live checks at 2026-10-18T00:58:15Z: root, /plugins/ and /review/
  return 200; /en/ returns 301 to root. Live IDs match main's 1,020 reviewed and
  689 held/excluded records, not this unmerged audit catalog.
- See [daily evidence](../reports/review/2026-10-18.json). No candidate package,
  code, hook, test, installer, binary, browser/server, Python environment, native
  helper or MCP server was executed. Static review is not runtime safety or
  compatibility proof.

## 2026-10-17 — Daily fixed-source review

- Beijing Saturday; weekly reconciliation is not due. Original checkout WIP and
  m40 artifacts remain untouched. Isolated dated branch
  `codex/review-new-candidates-20261017` continues prior audit
  `a1376e6ec219c9f327c83bcfce19b444e220b983`, containing origin/main
  `6dee785987fb983e4d585afd95abc155d112e3ab`. Only audit PR #28 is updated;
  discovery PR #2 and unrelated PRs are not merge targets.
- Frozen PR #2: `7df66f3c690f95ab4f1ef2bea150d75181b3bd9d`.
  Queue 6,619 = 1,656 already-listed + 4,925 ready + 38 discovery-held.
  Reviewed 204 fixed identities: 92 new keys and 112 changed-source identities;
  4,721 exact key/commit decisions retain their original dates and outcomes.
  All 204 fixed manifest/patch pairs match. Of 66 representative archives,
  63 pairs match and 3 exceed the 25 MB compressed capture bound (DeepSeekBot,
  pm-tool, Tavotto). Capture absence does not prove missing upstream files.
- Fresh dispositions: 6 catalog-reviewed, 55 catalog-held, 91 duplicate/superseded,
  38 source-conflict, 11 example/fixture/archive and 3 non-plugin-package.
  Fresh excluded/unavailable/structural-rejected: 0; remaining pending: 0.
  Ledger 4,925 = 239 catalog-reviewed + 1,191 catalog-held + 3 catalog-excluded +
  1,619 duplicate/superseded + 1,162 source-conflict + 425 fixture/archive +
  211 non-plugin-package + 72 unavailable + 3 structural-rejected.
  Catalog 3,493 = 1,335 reviewed + 2,153 held + 5 excluded. All prior 3,432
  catalog entries are preserved unchanged; duplicate newer revisions are not
  silently recertified or substituted for retained source snapshots.
- Admissions: FX Marquee, Write Protect, Orchestrator Preset, AI Roundtable,
  Tidewatch and Local Solution First. Fixed license, source/entry/patch mapping,
  public installation identity and versioned DSH claims were checked. No hooks
  are declared in those six manifests. Relative import scans are bounded text
  checks, not exhaustive dynamic-dependency or runtime proofs. Disclosures cover
  public market-data fetching, sandbox/grant changes and runner limitations,
  skill/tool routing, model usage/session writes, cost estimates and prompt data.
- Git worktree RPC's optional admission check, raw notification/todo/doctor
  routes, and default-on quote diagnostics remain held for concrete boundary
  evidence or policy acceptance. Source-only builds, oversized/truncated entries,
  local-only installation, incomplete licenses and unversioned compatibility are
  separately recorded. Arabic fonts have governing PDF terms and README-described
  custom restrictions; hold is for unresolved full license scope, not absent
  license files. Background video is not flattened into the code MIT license.
- BotHarness/BotHarness and BotHarness/DeepSeekBot resolve to the same repository
  ID 1373676024: preserve existing catalog identity. asgitnow and Yee-h Zen Proxy
  IDs differ, so cross-repository installation remains source-conflict. WSL kit,
  Ouroboros MCP integration and root-planner YAML are non-native compositions.
  Selfcheck, todo example and UI showcase packages are explicit fixtures.
- Discovery [run 38973789986](https://github.com/coolbat/awesome-dsh-plugins/actions/runs/38973789986)
  failed partially: 5 queries, 60 repositories, 76 manifests and one GitHub 500
  for yieldchaser/Shipping. Valid results retained. Attempt watermark
  2026-10-16T22:07:27.891Z; successful watermark 2026-10-15T22:25:41.530Z.
  This is not a successful complete discovery run or exhaustive internet coverage.
- Local validation/build results are recorded in [gate evidence](../reports/review/2026-10-17-gates.json).
  Node 22.23.1 passes 79/79 focused and 98/98 full tests, complete ledger,
  type/format/README checks and whitespace checks. One stale expected source SHA
  in a historical test was updated, then all gates rerun. Production-origin
  build succeeds with 6,998 pages / 34,996 files / 513,103,465 bytes, exceeding
  the last verified 20,000-file Pages limit. Local build is not deployability.
  Remote quality and Cloudflare preview must be checked on the pushed audit head;
  earlier audit or PR #2 check successes are not evidence for that new commit.
- [Release preflight](../reports/review/2026-10-17-release-preflight.json) received
  HTTP 401 from Cloudflare. Current provider configuration, deployment logs and
  canonical production commit cannot be refreshed. The last verified 20,000-file
  ceiling and missing proven same-commit CI-before-production dependency remain
  unresolved. The repository workflow checks/builds/uploads but has no gated
  production deployment job. No workflow/provider/plan/protection change, merge,
  rollback, manual upload or local production deployment is performed.
- Read-only live checks at 2026-10-17T01:03:13.316Z: root, /plugins/ and /review/
  return 200; /en/ returns 301 to root. Live IDs exactly match main's 1,020
  reviewed and 689 held/excluded records, not this unmerged audit catalog.
- See [daily evidence](../reports/review/2026-10-17.json). No candidate package,
  hook, test, installer, binary, browser/server, Python environment, native helper
  or MCP server was executed. Static review is not runtime safety or compatibility proof.

## 2026-10-16 — Daily fixed-source review

- Beijing Friday; no weekly reconciliation due. Original dirty checkout and m40
  artifacts remain untouched. Isolated dated branch `codex/review-new-candidates-20261016`
  continues audit `92ba304fad055fde510aa86da79b9813eed0ac08`, which contains current
  origin/main `6dee785987fb983e4d585afd95abc155d112e3ab`. Only cumulative audit PR #28
  is updated; discovery PR #2 is not a merge target.
- Frozen PR #2: `436d309ae7c59ebd059553c2e74fc57bc070b46f`.
  Queue 6,527 = 1,656 already-listed + 4,833 ready + 38 discovery-held.
  Processed 193 identities: 117 new keys and 76 changed commits. Reused 4,640
  exact key/commit decisions with original dates. All 193 manifest/patch pairs
  match fixed source. Of 66 proposed catalog archives, 63 pairs match and 3
  exceed the 25 MB compressed bound (rustdsh, whale-musume fork and ai-kb).
  Missing bounded captures do not prove remote absence; large entry captures
  are explicitly marked truncated rather than described as complete.
- Fresh dispositions: 3 catalog-reviewed, 62 catalog-held, 59 duplicate/superseded,
  40 source-conflict and 29 example/fixture/archive. Fresh non-plugin/excluded/
  unavailable/structural-rejected: 0. Remaining pending: 0.
  Ledger 4,833 = 234 catalog-reviewed + 1,151 catalog-held + 3 catalog-excluded +
  1,596 duplicate/superseded + 1,143 source-conflict + 423 fixture/archive +
  208 non-plugin-package + 72 unavailable + 3 structural-rejected.
  Catalog 3,432 = 1,329 reviewed + 2,098 held + 5 excluded. All previous 3,367
  catalog entries remain unchanged; duplicate newer commits are not recertified.
- Admissions: Starsector skills/case tools, Git Panel and Better Session Title.
  Fixed licenses, manifest/patch/entry mappings, documented public installation
  and explicit versioned DSH evidence were checked. Disclosures include prompt
  injection, case-file writes, destructive Git actions, possible Git hooks,
  model-bound source diffs, and workspace/session changes. Nothing was executed.
- Raw process-management, local task-state, clipboard, patch-notice and remote
  websocket routes remain held where authenticated admission is unproven or
  optional. Advisory Flow catches restriction failure but still claims writes
  blocked; desktop window control modifies app.asar. These execution policies
  require separate acceptance. Custom noncommercial and CZGD-PL license terms
  are retained explicitly, not flattened to MIT.
- A live scene-template host/client package is a repository duplicate, not a
  fixture just because of its name. Selfcheck/mock/development-template/backup
  packages are explicitly fixtures. Distinct lhh010 and omdsh-dev repository IDs
  prevent shared commits from being treated as a rename or installation identity.
  Verified transfer aliases are recorded separately in the evidence.
- Discovery [run 38816993356](https://github.com/coolbat/awesome-dsh-plugins/actions/runs/38816993356)
  succeeded: 5 queries, 60 repositories, 60 manifests, 0 errors and partial=false.
  Attempt/success watermark: 2026-10-15T22:25:41.530Z. This bounded incremental
  batch does not establish exhaustive internet discovery.
- Local validation/build results are recorded in [gate evidence](../reports/review/2026-10-16-gates.json).
  Node 22.23.1 passes 76/76 focused and 95/95 full tests, complete-ledger,
  formatting, README generation, type and whitespace checks. Production-origin
  build succeeds: 6,876 pages / 34,386 files / 504,294,939 bytes. This exceeds
  the last verified 20,000-file Pages ceiling; local build success is not deployability.
  New-head remote quality and preview are independently checked after push.
  Prior-head success and PR #2 preview success do not certify this audit commit.
- [Release preflight](../reports/review/2026-10-16-release-preflight.json) received
  HTTP 401 from Cloudflare; current provider configuration/deployment cannot be
  refreshed. Last verified configuration had a 20,000-file ceiling and no proven
  same-commit CI-before-production dependency. No workflow, provider setting,
  production configuration, merge, rollback or local deployment is performed.
- Read-only live checks at 2026-10-16T01:06:59Z: root, /plugins/ and /review/
  return 200; /en/ returns 301 to root. Live IDs exactly match current main's
  1,020 reviewed and 689 held/excluded records, not the unmerged audit totals.
  Current canonical provider deployment is not reconfirmed because of HTTP 401.
- See [daily evidence](../reports/review/2026-10-16.json). No candidate package,
  hook, test, installer, binary, browser/server, Python environment, native helper
  or MCP server was executed. Static review is not runtime safety or compatibility proof.

## 2026-10-15 — Daily fixed-source review

- Beijing Thursday; no weekly reconciliation due. Original checkout WIP and
  untracked m40 artifacts are preserved. Isolated dated branch
  `codex/review-new-candidates-20261015` starts from latest origin/main and
  fast-forwards prior audit `edbecb2adf8a65921bee76d9fa5e5be4a20b657a`.
  Only cumulative audit PR #28 is updated; PR #2, #32 and #33 are not merge targets.
- Frozen PR #2: `b772363e3399281403b591a29e067a985eec421e`.
  Queue 6,411 = 1,657 already-listed + 4,716 ready + 38 discovery-held.
  Processed 212 fixed identities: 96 new keys and 116 changed commits;
  reused 4,504 exact key/commit decisions with original review dates.
  All 212 manifest/patch pairs match. Of 57 proposed catalog archive pairs,
  55 match; oh-my-agent and agent-knock-knock exceed the 25 MB compressed bound.
  Missing bounded captures do not prove remote files absent. The MEB .patch and
  desktop LICENSE.details files required explicit text-extension capture.
- Fresh dispositions: 9 reviewed, 46 held, 101 duplicate/superseded,
  38 source-conflict, 16 example/fixture/archive and 2 non-plugin-package.
  Fresh excluded/unavailable/structural-rejected: 0. Pending: 0.
  Ledger 4,716 = 231 catalog-reviewed + 1,102 catalog-held + 3 catalog-excluded +
  1,559 duplicate/superseded + 1,127 source-conflict + 411 fixture/archive +
  208 non-plugin-package + 72 unavailable + 3 structural-rejected.
  Catalog 3,367 = 1,326 reviewed + 2,036 held + 5 excluded.
  All prior 3,312 catalog records remain unchanged. Duplicate newer snapshots
  do not re-certify retained catalog commits.
- Admissions: Subagent Limit Slider, Babel, Session Tabs, Russian Locale,
  owner-bound WeChat bridge, Windows Computer Use adapter, Followup Suggestions,
  Japanese Locale and Tavily search provider. Static evidence includes fixed
  source, package/patch mapping, license scope, documented Git installation and
  versioned peers or explicit README compatibility targets. Disclosures include
  model usage, session data, settings writes, external messaging, MCP subprocesses
  and Windows UI Automation/PowerShell/native compilation. None was executed.
- Daemon management, MCP Studio, Bio Genie and other management routes are held
  where captured raw HTTP guards do not establish authenticated Host identity.
  Feishu is held for sender-to-existing-session ownership acceptance evidence.
  Other holds cover installation, built/companion artifacts, licensing and
  compatibility. These are evidence gaps, not demonstrated runtime exploits.
  LICENSE.details adds noncommercial secondary-development terms to the Tauri
  desktop repository; artwork rights are not inferred from code MIT licenses.
  Skill-only HTML/HanaWorlds wrappers and the development UI playground are
  explicitly classified outside the native-plugin catalog.
- Stable repository IDs confirm ANOLISA, DeepSeekBot and the Tauri desktop
  transfers. The distinct dsh-tauri-desk/dsh-tauri-plugins repository is not
  conflated with the desktop transfer. See the per-record evidence and alias checks.
- Discovery [run 38647029923](https://github.com/coolbat/awesome-dsh-plugins/actions/runs/38647029923)
  failed closed after preserving valid partial results: 5 queries, 60 repositories,
  49 manifests. nocobase/nocobase and gmh5225/awesome-game-security exceeded the
  5,000,000-byte response bound. Attempt: 2026-10-14T22:21:25.446Z; last successful
  watermark: 2026-10-14T06:12:40.904Z. Discovery is not exhaustive.
- Local results are recorded in [gate evidence](../reports/review/2026-10-15-gates.json).
  Node 22.23.1 passes 73/73 focused tests, full check with 92/92 tests,
  complete-ledger and whitespace checks. Production-origin build succeeds:
  6,746 pages, 33,736 files, 494,965,119 bytes, exceeding the observed file ceiling.
  Draft test null expectation, signal casing and resulting README drift were
  corrected before the successful final gates. New-head quality and Cloudflare
  preview must be checked after push; old-head
  quality success and PR #2 preview success do not certify this audit commit.
- Release remains independently blocked by Pages' observed 20,000-file ceiling
  and the absence of a proven same-production-commit CI-before-deploy dependency.
  Read-only [release preflight](../reports/review/2026-10-15-release-preflight.json)
  confirms the current Git integration builds independently. This audit does not
  alter workflows, exporter/UI, plans, protection or production configuration.
- Read-only production checks match main
  `6dee785987fb983e4d585afd95abc155d112e3ab`, deployment
  `f2e32f47-7e17-4b05-ac53-ff129d91acc8`: /, /plugins/, /review/ return 200;
  /en/ returns 301 to root. Live IDs match 1,020 reviewed and 689 held/excluded
  with no missing or extra entries. These are not the unmerged audit totals.
- See [daily evidence](../reports/review/2026-10-15.json). No candidate package,
  hook, test, installer, binary, browser/server, Python environment, native helper
  or MCP server was executed. Static review is not runtime safety or compatibility proof.

## 2026-10-14 — Daily fixed-source review

- Beijing Wednesday; no weekly reconciliation due. The original dirty checkout
  and both untracked m40 artifacts are preserved. Isolated branch
  `codex/review-new-candidates-20261014` starts from latest origin/main and
  fast-forwards prior audit `8c9658c053e5009efe8cf01a42675af5c3401000`.
  Only cumulative audit PR #28 is updated; PR #2 and PR #32 are not merge targets.
- Frozen PR #2: `0dd1deb1683fa86acf2fe9075f51684e311aec49`.
  Queue 6,316 = 1,658 already-listed + 4,620 ready + 38 discovery-held.
  Reviewed 90 identities: 48 new keys and 42 changed commits; reused 4,530 exact
  key/commit decisions and their original dates. All 90 fixed manifest/patch
  pairs match. Of 26 proposed catalog archive checks, 24 match; Corum and the
  launcher archives exceed the bounded compressed-size limit. Missing captured
  files are not proof that remote files are absent.
- Fresh dispositions: 1 catalog-reviewed, 22 catalog-held, 44 duplicate/superseded,
  18 source-conflict, 3 example/fixture/archive and 2 non-plugin-package; zero
  fresh catalog-excluded, unavailable or structural-rejected. Pending 0.
  Ledger 4,620 = 223 catalog-reviewed + 1,065 catalog-held + 3 catalog-excluded +
  1,521 duplicate/superseded + 1,120 source-conflict + 406 fixture/archive +
  207 non-plugin-package + 72 unavailable + 3 structural-rejected.
  Catalog 3,312 = 1,317 reviewed + 1,990 held + 5 excluded. All prior 3,289
  catalog records remain unchanged. Duplicate newer snapshots do not re-certify
  or replace retained catalog commits.
- Admission: Cost Breakdown. Apache-2.0/NOTICE, documented Git installation,
  versioned DSH declarations, native patch and committed entries are checked.
  The host uses connection-fetch registration for balance/context routes;
  disclosures cover session contents, credential-backed balances, estimated
  costs and optional loopback credit queries. Large generated client capture
  is bounded; client source entry and host imports were inspected separately.
- Document Review is held because lexical path checks precede direct filesystem
  reads without realpath/host-policy enforcement; symlink containment is not
  established. Session CD is held for generated-entry mapping and model-supplied
  confirmation of workspace/sandbox relocation. SkillsHub, WeChat Media, Pharos
  and other local write/control routes remain held where loopback/Host checks
  do not establish mandatory account authorization. These are static evidence
  gaps, not runtime exploit findings. Corum is a host distribution; FIST's bundle
  only launches the official MCP client with a developer-specific local path.
  The fnOS UI showcase is a fixture; the copied memory package's installation
  documentation points to another source repository.
- Discovery run [38458385300](https://github.com/coolbat/awesome-dsh-plugins/actions/runs/38458385300)
  is partial: 5 queries, 60 repositories, 46 manifests. Three repository responses
  exceeded 5,000,000 bytes: Dicklesworthstone/flywheel_connectors,
  nuroctane/nur-cli and bojieli/OpenTallas. Valid results are retained; latest
  attempt 2026-10-13T19:53:29.658Z, last successful watermark
  2026-10-11T18:08:53.846Z. This is not exhaustive discovery.
- Local validation and production-origin build results are recorded in
  [gate evidence](../reports/review/2026-10-14-gates.json). Node 22.23.1 passes
  70/70 focused tests, full check with 89/89 tests, complete-ledger and diff
  checks. The production-origin build succeeds: 6,636 pages, 33,186 files and
  486,983,318 bytes. This exceeds the observed 20,000-file ceiling. Two draft
  category names were normalized to the existing schema before all gates ran.
  Exact new-head quality
  and Cloudflare preview results must be checked after push. A prior successful
  quality check or PR #2 preview cannot certify this audit's new commit.
- Separate release blockers remain: Pages' 20,000-file ceiling, and production
  Git integration running `npm run build` without a proven dependency on required
  GitHub checks for that same production commit. See the read-only
  [release preflight](../reports/review/2026-10-14-release-preflight.json).
  No merge, production deploy, local upload, UI/exporter change, evidence
  deletion, paid-plan change, protection bypass or rollback is included.
- Read-only production checks still match main
  `6dee785987fb983e4d585afd95abc155d112e3ab` / deployment
  `f2e32f47-7e17-4b05-ac53-ff129d91acc8`: root, plugins and review HTTP 200;
  /en/ redirects 301 to root. Live IDs match 1,020 reviewed and 689 held/excluded
  entries, with no missing or extra IDs. These are not the unmerged audit counts.
- See [daily evidence](../reports/review/2026-10-14.json). No candidate package,
  code, hook, test, installer, binary, browser/server, Python environment,
  native helper or MCP server was executed. Static review is not runtime
  safety or compatibility proof.

## 2026-10-13 — Daily fixed-source review

- Beijing Tuesday; no weekly reconciliation due. The original dirty checkout and
  two untracked m40 artifacts are preserved. Isolated branch
  `codex/review-new-candidates-20261013` starts from origin/main and fast-forwards
  prior audit `d842184ed57cd60b30c4522bb52759f7af6c8651`. Only cumulative audit PR #28
  is updated; discovery PR #2 and author PR #32 are not merge targets.
- Frozen PR #2: `b051b31786de3009ffeaeb265752bcb9f4fbf328`.
  Queue 6,268 = 1,658 already-listed + 4,572 ready + 38 discovery-held.
  Reviewed 95 identities: 42 new keys and 53 changed source commits; reused
  4,477 exact key/commit decisions with original dates. All 95 manifest/patch
  pairs and all 24 proposed catalog archive pairs match their fixed source.
  Missing bounded captures are not proof that remote files are absent.
- Fresh dispositions: 3 catalog-reviewed, 21 catalog-held, 32 duplicate/superseded,
  14 source-conflict, 24 example/fixture/archive and 1 non-plugin-package; zero
  fresh catalog-excluded, unavailable or structural-rejected. Pending 0.
  Ledger 4,572 = 222 catalog-reviewed + 1,050 catalog-held + 3 catalog-excluded +
  1,502 duplicate/superseded + 1,110 source-conflict + 405 fixture/archive +
  205 non-plugin-package + 72 unavailable + 3 structural-rejected.
  Catalog 3,289 = 1,316 reviewed + 1,968 held + 5 excluded. All prior 3,265
  catalog records are unchanged, including yesterday's LoopX alias correction.
- Admissions: SSH Remote, Human Microbiome Function Mining and WorkBuddy.
  Fixed licenses, native patches, Git installation, versioned DSH declarations
  and committed entry chains were checked. Risk disclosures cover remote
  processes/files and the fixed Python helper, preset-writing postinstall,
  optional external scientific tools, OAuth credentials and provider usage.
  Static relative-import checks do not certify dynamic dependencies or runtime
  behavior, and peer declarations do not implicitly admit later prerelease lines.
- Skills/MCP Manager remains held: loopback Host/Origin checks do not provide
  mandatory DSH session authorization for recursive delete and server-start
  routes. SSH Shell's direct terminal WebSocket upgrade lacks a visible account
  fence. VS Code Themes remains held for unvalidated caller URL components and
  unbounded VSIX buffering/inflation. These are evidence-based holds, not runtime
  exploit claims. The Duckweed hello package is an explicit template; catalog
  selection instead uses its separate preflight package. ACRYL Desktop is a
  complete host distribution, not an independent plugin.
- Discovery run [38312656938](https://github.com/coolbat/awesome-dsh-plugins/actions/runs/38312656938)
  is partial: 5 queries, 60 repositories, 75 manifests. gmh5225/awesome-game-security
  and morganlinton/VulcanBench exceeded the 5,000,000-byte response ceiling.
  Valid results are retained; attempt watermark 2026-10-12T21:46:13.758Z, last
  successful watermark 2026-10-11T18:08:53.846Z. This is not exhaustive discovery.
- Local validation and production-origin build results are recorded in
  [gate evidence](../reports/review/2026-10-13-gates.json). Node 22.23.1 passes
  67/67 focused tests, full check with 86/86 tests, require-complete and diff
  gates. Production-origin build succeeds with 6,590 pages and 32,956 files
  (483,613,077 bytes), exceeding the 20,000-file ceiling. A preliminary missing
  gate-report link was repaired before all gates were rerun. The prior exact-head
  quality check passed, but Cloudflare preview
  `8365a510-1878-45ca-bcf7-b65450139869` failed at the 20,000-file ceiling. New-head
  checks must be inspected separately. No merge or production release is allowed
  without every gate; same-commit CI must precede gated automatic Cloudflare
  production deployment. No local deploy, UI/exporter change, evidence deletion,
  paid-plan change, protection bypass or rollback is included.
- Additional release blocker: a read-only project API check shows automatic
  production Git integration on main with build command `npm run build`.
  `.github/workflows/catalog.yml` independently checks PR/main and uploads an
  artifact; it does not gate that Pages deployment. Therefore same-production-
  commit CI-before-deploy ordering is not established. The pipeline must be
  corrected separately before any merge/release, even if the file limit is fixed.
  See [release preflight](../reports/review/2026-10-13-release-preflight.json).
- Read-only production verification still resolves to main
  `6dee785987fb983e4d585afd95abc155d112e3ab`, deployment
  `f2e32f47-7e17-4b05-ac53-ff129d91acc8`: root/plugins/review HTTP 200 and /en/ 301
  to root. Live IDs match main: 1,020 reviewed and 689 review entries
  (688 held + 1 excluded). These production counts are not the unmerged audit.
- See [daily evidence](../reports/review/2026-10-13.json). No candidate package,
  code, hook, tests, installer, binary, browser/server, Python environment,
  native helper or MCP server was executed. Static review is not runtime safety,
  compatibility or scientific-validity proof.

## 2026-10-12 — Daily review and weekly reconciliation

- Beijing Monday. Original dirty checkout and both untracked m40 artifacts are
  preserved; work uses isolated `codex/review-new-candidates-20261012`, based on
  origin/main then fast-forwarded to prior audit `ae287c22fdb2cb629558fe9177d2559a546c04de`.
  Only cumulative audit PR #28 is updated; PR #2 and author PR #32 are not merge targets.
- Frozen PR #2: `a09609dee06422fd72e8c7f98ec86cc4f475ed2c`.
  Queue 6,226 = 1,658 already-listed + 4,530 ready + 38 discovery-held.
  Reviewed 181 identities: 108 new keys and 73 changed source commits; reused
  4,349 exact key/commit decisions and original dates. All 181 fixed manifests
  and same-commit patches match; all 58 proposed catalog archive pairs match.
  Bounded capture is not proof that uncaptured remote files are absent.
- Fresh dispositions: 4 catalog-reviewed, 54 catalog-held, 72 duplicate/superseded,
  31 source-conflict, 18 example/fixture/archive, 2 non-plugin-package, and zero
  catalog-excluded/unavailable/structural-rejected. Pending 0. Current ledger:
  219 catalog-reviewed + 1,031 catalog-held + 3 catalog-excluded + 1,492 duplicate/
  superseded + 1,102 source-conflict + 403 fixture/archive + 205 non-plugin-package
  + 72 unavailable + 3 structural-rejected = 4,530.
- Four admissions: Turn Budget Guard, DSH Cost, Projectless and Skill Router.
  Fixed license, installation, native patch and versioned host contract evidence
  are recorded alongside cancellation, cost-estimation, bounded cleanup,
  diagnostic-log and prompt-injection capabilities. No runtime claims are made.
  Ark, Obsidian Memory and Usage Dashboard remain held because local socket/
  Host/Origin fences alone do not establish mandatory account authorization.
  Motor AI has PolyForm Noncommercial licensing; Spindoctor's fixed GPL text is
  not replaced by mutable GitHub AGPL metadata. ACMer Coach's third-party dataset
  redistribution provenance and boot-animation audio licensing remain unresolved.
- Mechanical alias correction: numeric repository ID 1255217938 confirms both
  LoopX paths refer to the same repository. `loopx-project-loopx` becomes excluded;
  retained canonical `huangruiteng-loopx` stays held. Both historical IDs, fixed
  commits, prior notes and evidence paths survive. No current ledger mapping is
  changed. Catalog 3,265 = 1,313 reviewed + 1,947 held + 5 excluded; this is a
  retained-record count, not a global canonical-unique repository claim.
- Weekly reconciliation covers main, PR #2, prior PR #28, PR #32 and this audit.
  No duplicate literal keys/IDs/repositories, non-40-character commits, missing
  own-snapshot ledger entries, invalid catalog mappings or generated README drift.
  PR #2 still carries its old 1,517-row ledger: 3,434 current ready identities are
  not represented there; this audit covers all 4,530. PR #32 changes one archive
  plugin source/description and two READMEs but has no exact-head checks.
- Discovery run [38182465138](https://github.com/coolbat/awesome-dsh-plugins/actions/runs/38182465138)
  is partial: 5 queries, 60 repositories, 60 manifests, one 5,000,000-byte response
  ceiling error for stablyai/orca. Valid results retained. Attempt watermark
  2026-10-11T22:57:59.699Z; last successful watermark 2026-10-11T18:08:53.846Z.
  PR #2 includes the latest attempt, not an exhaustive discovery claim.
- Local gates and production-origin build are recorded separately in
  [gate evidence](../reports/review/2026-10-12-gates.json). On Node 22.23.1, focused
  tests pass 64/64 and complete check passes 83/83 tests plus data/docs/type/lint
  gates; require-complete and diff checks pass. Production build generates 6,542
  pages and 32,716 files (479,986,937 bytes), above the 20,000-file ceiling.
  Candidate JSON remains semantically identical to the frozen source. Previous-head quality
  passed but Cloudflare preview `b5e64dc0-8876-425a-8bd2-d8dec51988af` failed at
  20,000 files. Exact new-head quality and preview SUCCESS remain mandatory.
  No source/UI/exporter changes, evidence deletion, paid-plan change, protection
  bypass, rollback or production redeploy is included.
- Production remains `6dee785987fb983e4d585afd95abc155d112e3ab`, successful deployment
  `f2e32f47-7e17-4b05-ac53-ff129d91acc8`: root/plugins/review HTTP 200, old /en/ HTTP
  301 to root. Live plugin IDs match main: 1,020 reviewed and 689 review entries
  (688 held + 1 excluded), with no missing/extra IDs. Review page does not display
  the snapshot date; its exact ID comparison, not a nonexistent date, is checked.
- See [daily evidence](../reports/review/2026-10-12.json),
  [weekly report](../reports/review/2026-10-12-weekly.md) and
  [machine-readable reconciliation](../reports/review/2026-10-12-weekly.json).
  No candidate code, lifecycle hooks, tests, installers, binaries, browser/server,
  Python environment, native helper or MCP server ran. Static review is not
  runtime safety or compatibility proof.

## 2026-10-11 — Daily fixed-source review

- Beijing Sunday; no weekly reconciliation due. Original dirty checkout and
  both untracked m40 artifacts remain unchanged. Isolated branch
  `codex/review-new-candidates-20261011` starts from current origin/main and
  fast-forwards prior audit `8f00982ebacbb86e149841c12ea5864f09b7f099`.
  Only cumulative audit PR #28 is updated; discovery PR #2 and independent
  author PR #32 are not merge targets.
- Frozen PR #2: `8caa755a474e54d30d994c80ef24062700df0f82`.
  Queue: 6,105 = 1,658 already-listed + 4,422 ready + 25 discovery-held.
  Reviewed 167 changed identities: 74 new keys and 93 changed source commits.
  Reused 4,255 exact key/commit decisions with their dates. Of the fresh records,
  166 manifest/patch pairs match fixed source; Yum-wu/dsh-memory's fixed manifest
  is unavailable, without replacing its source identity with a mutable branch.
- Fresh dispositions: 10 catalog-reviewed, 37 catalog-held, 69 duplicate or
  superseded, 32 source-conflict, 15 example/fixture/archive, 3 non-plugin-package,
  1 unavailable; no fresh catalog-excluded or structural-rejected. Pending 0.
  Current ledger: 4,422 = 215 catalog-reviewed + 988 catalog-held +
  3 catalog-excluded + 1,457 duplicate/superseded + 1,090 source-conflict +
  389 example/fixture/archive + 205 non-plugin-package + 72 unavailable +
  3 structural-rejected. Catalog: 3,207 records = 1,309 reviewed + 1,894 held +
  4 excluded. All prior 3,160 catalog records are unchanged; a duplicate decision
  does not re-certify an older retained commit.
- Ten additions have complete static native/source evidence: MCP Tool Filter,
  Git Explorer, Simple Memory, Feature Map, Ponytail Sync, Postgres Expert,
  Client Freedom Diving, Session Restore, Reclaim and Enhance Prompt. Explicit
  risks include fail-open registration filters, Git writes/discard and hooks,
  prompt injection, documentation writes, remote MCP/LLM data transfer,
  archive/session restoration and irreversible purge. Git Explorer's same-commit
  INSTALL document resolves the root bundle and committed nested lib entries;
  npm 404 alone does not invalidate this Git installation identity.
- Token Billing's bare balance route contradicts a patch comment claiming no
  host behavior. Thinking Slider writes a diagnostic log through a bare route;
  the client-only feature description does not make its host an inert stub.
  Host/Origin/Fetch-Metadata fences do not establish account authentication.
  These and the other unresolved route/identity/artifact cases remain held.
- Focus Guard has documented clone-plus-packages/core installation and versioned
  peers, but a machine-specific Sentinel Python helper chain remains unverified.
  WorkBuddy's native credential-decryption helpers and automatic system shutdown
  need runtime policy acceptance. Decision Gate has real BUSL-1.1 licensing with
  a 2030-10-10 Apache-2.0 change date, not missing license text or unrestricted MIT;
  its public installation mapping remains held. Skill-provider adapters are not
  misclassified as non-plugins merely because they include Markdown skills.
- GitHub numeric IDs confirm BotHarness/BotHarness is now BotHarness/DeepSeekBot
  (1373676024) and huangruiteng/loopx is now loopx-project/loopx (1255217938).
  Fresh aliases do not add catalog rows. A pre-existing alias duplication remains:
  `huangruiteng-loopx` and `loopx-project-loopx` are both retained held snapshots
  in the prior catalog. Today's count is records, not canonical-unique repositories.
  Canonical consolidation and old evidence URL handling are explicitly left for
  reconciliation; no historical evidence was silently removed or re-certified.
- All 47 proposed catalog entries received individual evidence review. 46 archive
  manifest/patch pairs match; Guilduo's archive exceeded the 25 MB compressed
  ceiling, so fixed raw host text supplements the capture and the artifact remains
  held. Bounded capture or an uncaptured file never proves remote absence.
  See [daily evidence](../reports/review/2026-10-11.json).
- Discovery run [38092167164](https://github.com/coolbat/awesome-dsh-plugins/actions/runs/38092167164)
  succeeded: 5 queries, 60 repositories, 102 bundle manifests, partial=false and
  zero recorded query errors. Attempt/success watermark:
  2026-10-10T22:38:33.336Z. This is bounded incremental discovery, not exhaustive
  internet coverage. The preceding failed run is not confused with this recovery.
- Three old snapshot-count tests failed as expected while 56 historical tests
  passed. Counts were updated and two capability/identity/boundary regressions
  added. Initial catalog validation caught uppercase signal labels and a missing
  gate-report link; both were corrected without changing review decisions and
  generated READMEs were refreshed. On Node 22.23.1, focused tests pass 61/61,
  npm run check passes all 80 tests, complete-ledger validation and diff checks
  pass. The production-origin build passes with 6,426 static pages and 32,136
  files (471,452,736 bytes), above the observed Cloudflare file ceiling.
  Candidate JSON is semantically identical to the pinned source. See
  [gate evidence](../reports/review/2026-10-11-gates.json).
- The prior audit head's Cloudflare deployment
  `ca44be5d-bf3c-4c4d-abd6-ea0e705b8918` failed at the 20,000-file ceiling.
  Exact new-head quality and preview SUCCESS remain mandatory. No exporter/site
  change, evidence deletion, paid-plan change, protection bypass, rollback or
  repeated production release is authorized. PR #2 preview success is unrelated
  to this audit preview. Production remains main
  `6dee785987fb983e4d585afd95abc155d112e3ab` until every release gate passes.
- No candidate package, lifecycle hook, test, installer, binary, browser/server,
  Python environment, MCP server, native helper or candidate subprocess ran.
  Static review does not prove runtime safety or compatibility.

## 2026-10-10 — Daily fixed-source review

- Beijing Saturday; no weekly reconciliation due. Original dirty checkout and
  both untracked m40 artifacts are preserved. Isolated dated branch
  `codex/review-new-candidates-20261010` starts from current origin/main and
  fast-forwards prior audit `bcdcd6786cdba80244f92bdb4859812cd77a1a74`.
  Only cumulative audit PR #28 is updated; source queue PR #2 and independent
  author PR #32 are not automatic merge targets.
- Frozen PR #2: `72535f11f03b9574d32a6e5b65274e2f99833f39`.
  Queue: 6,029 = 1,658 already-listed + 4,348 ready + 23 discovery-held.
  Processed 190 identities: 88 new keys and 102 changed source commits.
  Retained 4,158 exact key/commit decisions and dates. All 190 fixed manifests
  and same-commit declared patch paths match; existence alone does not prove
  that a patch contains valid native loader operations.
- Fresh dispositions: 2 catalog-reviewed, 39 catalog-held, 69 duplicate or
  superseded, 52 source-conflict, 22 example/fixture/archive, 5 non-plugin-package
  and 1 structural-rejected. No fresh unavailable or catalog-excluded record.
  Pending 0. Current ready ledger: 4,348 = 206 catalog-reviewed + 959 catalog-held
  + 3 catalog-excluded + 1,434 duplicate/superseded + 1,080 source-conflict +
  387 example/fixture/archive + 205 non-plugin-package + 71 unavailable +
  3 structural-rejected. Catalog: 3,160 = 1,299 reviewed + 1,857 held + 4 excluded.
  All prior 3,119 catalog records are unchanged. Duplicate outcomes do not
  re-certify older retained source commits.
- Reviewed additions: Cited and Russian Locale. Fixed native entries/patches,
  repository/package licenses, explicit public Git installation, versioned
  compatibility evidence and committed artifact source are recorded; both
  archive manifest/patch pairs match. Cited has Apache-2.0 plus NOTICE and
  exposes native tools over a configured remote endpoint; queries/session IDs,
  bearer credentials and remote billing are explicit risks. Its source permits
  HTTP, so remote credentials require an operator-selected trusted HTTPS URL.
  Russian Locale has a documented 0.1.5-rc.2 baseline and a precise monorepo
  subpath install; reviewing its dictionaries does not approve sibling voice
  components, Python environments or installers.
- Side Chat and Quick Prompts assume outer protection on raw webServer routes.
  Prompt Tuner checks loopback/Host/Origin but does not establish a signed-user
  boundary. WorkBuddy's shim secret is not its status/control trust boundary:
  the status handler exposes the control key after header checks. These remain
  held authorization questions, not demonstrated runtime exploits. WorkBuddy's
  desktop credential reads, OAuth, probes and growth-task actions were not run.
- EVA-Inspired-Theme has layered MIT code, CC-BY-NC-SA marks, OFL font and
  external wallpaper rights; it is not unrestricted MIT. Rhine Lab branding,
  QQ Bridge companions and HanaMesh provision artifacts have distinct asset or
  dependency scope questions. QQ Bridge also hard-codes a developer's Windows
  file import. Own-code licensing is not confused with third-party permissions.
- Arcade's declared patch contains only comments: structural-rejected.
  Yanshifu only configures official filesystem skills: non-plugin-package.
  ACRYL Desktop is a host application, not a catalog plugin. Command Template
  is a real native slash-command feature, not a fixture just because of its
  name; the existing toolset repository represents it as a duplicate.
- Historical regression tests caught a draft duplicate of Reactive Resume.
  GitHub API re-confirmed old/new names share repository ID 249995750. The
  draft duplicate was removed and the new snapshot linked to retained catalog
  id `amruthpillai-reactive-resume`; historical tests and catalog were not weakened.
  Its archive exceeded the 25MB capture limit; raw fixed source confirmed its
  native apply() function. Knowledge Graph large entries are truncated.
  Bounded evidence does not establish full published-tarball equivalence.
- Discovery run [38003761161](https://github.com/coolbat/awesome-dsh-plugins/actions/runs/38003761161)
  failed partially: 5 queries, 60 repositories, 56 bundle manifests; one
  `bojieli/OpenTallas` response exceeded 5,000,000 bytes. Last attempt:
  2026-10-09T23:18:50.745Z; success watermark: 2026-10-08T07:29:47.688Z.
  Valid results remain available, but coverage is not exhaustive.
  See [daily evidence](../reports/review/2026-10-10.json).
- Local gates pass on Node 22.23.1: focused tests 59/59, full `npm run check`
  (78 tests), complete-ledger validation and `git diff --check`. The production
  origin build generated 6,332 static pages and 31,666 files (464,377,098 bytes),
  exceeding the observed Cloudflare ceiling. Candidate JSON is semantically
  identical to the pinned PR source. The draft rename error was corrected in
  data; historical identity tests were preserved. See
  [local gate evidence](../reports/review/2026-10-10-gates.json).
- Cloudflare's observed 20,000-file limit remains a separate release blocker.
  No exporter change, evidence deletion, plan upgrade, protection bypass,
  rollback or repeated production release is authorized here. Main remains
  `6dee785987fb983e4d585afd95abc155d112e3ab`; PR #2 preview success is not
  success for this audit or for production. Exact-head quality and preview
  SUCCESS plus all other gates are mandatory before any merge.
- No candidate package, lifecycle hook, test, installer, binary, browser/server,
  Python environment, MCP server, native helper or candidate subprocess was
  executed. Static review does not prove runtime safety or compatibility.

## 2026-10-09 — Daily fixed-source review

- Beijing Friday; no weekly reconciliation due. The original dirty checkout
  and untracked m40 files remain untouched. Isolated dated branch
  `codex/review-new-candidates-20261009` starts at current origin/main and
  fast-forwards prior audit `10272b749a144bcf9cb59c882f9a383e645326b1`.
  Only cumulative audit PR #28 is updated; PR #2 is the source queue and
  independent author PR #32 remains read-only.
- Freeze PR #2 at `939c33cbde330c65240049b6142e44928309b07c`:
  5,942 candidates = 1,659 already-listed + 4,260 ready + 23 discovery-held.
  Process 105 changed identities: 66 new keys and 39 changed source commits;
  retain 4,155 exact key/commit outcomes and dates. 104 fresh manifests and
  same-commit patches match; Famwu/dsh-obsidian-panel's fixed manifest returns
  404 and is unavailable, without substituting a different branch or SHA.
  A second GitHub Contents API lookup confirms no commit found for that ref.
- Fresh dispositions: 3 catalog-reviewed, 26 catalog-held, 26 duplicate or
  superseded, 20 source-conflict, 24 example/fixture/archive, 5 non-plugin-package
  and 1 unavailable. No new structural-rejected or catalog-excluded record.
  Pending: 0. Current ready ledger: 4,260 = 204 catalog-reviewed + 931
  catalog-held + 3 catalog-excluded + 1,410 duplicate/superseded + 1,047
  source-conflict + 388 example/fixture/archive + 204 non-plugin-package + 71
  unavailable + 2 structural-rejected. Catalog: 3,119 = 1,297 reviewed +
  1,818 held + 4 excluded; all prior 3,090 catalog records remain unchanged.
  Duplicate outcomes do not re-certify retained older source snapshots.
- Reviewed: Orquestrator, Gauntlet and dsh-hooks. Native fixed manifests,
  patches, MIT licenses, npm gitHead or public Git-source identity, versioned
  DSH declarations and relevant source are recorded. Orquestrator delegates
  route trust checks to connection.requestRejection and registers a model-
  invocable skill. Gauntlet uses host RPC and staged shell/file-capable agents;
  its opt-in kit installer can replace kit entries. dsh-hooks checks direct
  socket peers plus Host/Origin before routes; operator allowlist overrides,
  configured shell commands and external notifications remain explicit risks.
- WorkBuddy Search reads credentials through a private Electron native binding;
  its helper mapping is held. MCP Connector's Host-based fence and Study's
  assumed outer protection do not establish full route authorization. These
  are unresolved boundaries, not demonstrated runtime exploits.
- Odoo lint and Manoo patches only configure official adapters with external
  commands; they are non-plugin-package. Novelist and Obscura contain their
  own native entries and remain held, not rejected merely for using MCP.
  Code Review has an explicit custom non-commercial source license, not a
  missing license or MIT. WB Enhance Prompt's clean-room provenance notice
  is a clarification item, not a finding of infringement.
- Additional fixed compatibility documents establish Cetus 0.1.7-alpha.1 and
  Context Manager 0.2.0-rc.2 baselines, so those holds do not claim missing
  version declarations. Cetus exceeds the 25MB archive limit; Context Manager
  and Tavern have truncated large entries. Artifact closure remains unresolved.
  All three reviewed archive manifest/patch pairs match. Bounded static source
  capture and npm metadata do not establish full published-tarball equivalence.
- Discovery run [37830932486](https://github.com/coolbat/awesome-dsh-plugins/actions/runs/37830932486)
  failed partially: 5 queries, 60 repositories and 43 bundle manifests.
  yieldchaser/Shipping returned HTTP 500; irvallensar/engagement-analyzer-llm
  exceeded 5,000,000 response bytes. Last attempt: 2026-10-08T19:18:36.771Z;
  last-success watermark: 2026-10-08T07:29:47.688Z. Valid results are retained;
  coverage is not exhaustive. See [daily evidence](../reports/review/2026-10-09.json).
- Cloudflare's previously confirmed 20,000-file limit remains a separate release
  gate. This audit does not modify the exporter, delete evidence, change plans
  or bypass checks. Current main remains `6dee785987fb983e4d585afd95abc155d112e3ab`;
  production is independent of this pending audit. Fresh exact-head quality and
  preview SUCCESS are required before any merge.
- Local gates pass on Node 22.23.1: focused tests 57/57, full `npm run check`
  (76 tests), complete-ledger validation and `git diff --check`. The production
  build with `NEXT_PUBLIC_SITE_URL=https://dshplugin.net` generated 6,250 static
  pages and 31,256 files (458,360,347 bytes), exceeding the Cloudflare limit.
  Candidate JSON remains semantically identical to the frozen PR source.
  See [local gate evidence](../reports/review/2026-10-09-gates.json).
- No candidate package, lifecycle hook, test, installer, binary, browser/server,
  Python environment, MCP server, native helper or candidate subprocess was
  executed. Static review does not prove runtime safety or compatibility.

## 2026-10-08 — Daily fixed-source review

- Beijing Thursday; no weekly reconciliation due. Original dirty worktree and
  untracked m40 artifacts remain untouched. Isolated branch
  `codex/review-new-candidates-20261008` starts from current origin/main and
  fast-forwards prior audit `b03b0a5fecffb07a57f1012edf7c414442269394`.
  Audit PR #28 is the update target; PR #2 is only the source queue and
  independent author PR #32 remains read-only.
- Freeze PR #2 at `1b1e2518d169bec00acced575776cb095bc03615`:
  5,876 candidates = 1,660 already-listed + 4,194 ready + 22 discovery-held.
  Process 124 changed identities: 79 new keys and 45 new source commits;
  retain 4,070 exact key/commit decisions and their original dates.
  All fresh manifest/declared patch pairs match the immutable discovery source.
- Fresh dispositions: 6 catalog-reviewed, 27 catalog-held, 24 source-conflict,
  41 duplicate/superseded, 25 example/fixture/archive and 1 non-plugin-package.
  No new unavailable, structural-rejected or excluded catalog record. Pending 0.
- Ready ledger: 4,194 = 202 catalog-reviewed + 911 catalog-held + 3
  catalog-excluded + 1,401 duplicate/superseded + 1,034 source-conflict + 372
  example/fixture/archive + 199 non-plugin-package + 70 unavailable + 2
  structural-rejected. These counts describe the current ready queue, not the
  entire retained catalog. Catalog: 3,090 = 1,294 reviewed + 1,792 held + 4
  excluded. All prior 3,057 catalog records remain unchanged; duplicate decisions
  do not re-certify their retained source snapshots.
- Reviewed additions: Voice PTT, dsh-m, Agent Clean, Reverse Toolkit, Session
  EVA Status and yoggu Token Cost. Checked native fixed manifest/patch,
  repository/package licensing, npm gitHead or documented Git identity,
  versioned DSH declarations and relevant source. dsh-m has a prepare build;
  Reverse Toolkit has pack/publish checks. Microphone/audio transfer, package
  management/restart, separate destructive CLI, generated hook text, DOM coupling
  and installed-owner module loading are explicit capability signals.
- Dafeiyu/Liangzi configuration routes only compare Origin to supplied Host and
  accept missing Origin; Space Optimizer's custom-header cleanup guard and
  wojiao42 Token Cost's session read route do not establish full authorization.
  They remain held, not labeled proven runtime exploits. ACRYL Desktop is a
  host distribution, explicitly non-plugin rather than an ordinary duplicate.
- GitHub numeric ID confirms the Yan-Zero/dsh-std to T-Auto/dsh-std rename.
  Missing exact npm gitHead and nested artifacts still hold the adapter; the
  rename itself is not a conflict. Secret's fixed LICENSE-MIT and LICENSE-APACHE
  resolve dual licensing, but installation/build mapping remains held. Simple
  Pet's code MIT and separately restricted artwork scopes are kept distinct;
  native PowerShell and optional billed warm-up are unexecuted capabilities.
- Bounded inert archives matched all six reviewed manifest/patch pairs.
  ZeroWall and Simple Pet archive retrieval timed out. Research Graph and Jot
  archive retries resolved manifest/patch and TypeScript entry sources, but did
  not establish built exports/release mapping. Missing captured members are not
  proof of remote absence. See [daily evidence](../reports/review/2026-10-08.json).
- Discovery run 37674037418 failed partially: 5 queries, 60 repositories,
  68 bundle manifests; bojieli/OpenTallas exceeded the 5,000,000-byte response
  limit and yieldchaser/Shipping returned HTTP 500. Latest attempt:
  2026-10-07T19:23:07.320Z; successful watermark:
  2026-10-07T07:18:28.391Z. Valid results were retained; discovery is not exhaustive.
- Cloudflare's 20,000-file limit remains a separate release gate. This audit
  does not change the exporter, delete evidence, change plans or bypass checks.
  Exact-head CI and preview must be checked independently of existing production.
- Local gates pass on Node 22.23.1: focused tests 55/55, full `npm run check`
  (74 tests), complete-ledger validation, `git diff --check`, and the production
  build with `NEXT_PUBLIC_SITE_URL=https://dshplugin.net`. The build generated
  6,192 static pages and 30,966 export files (454,021,460 bytes), exceeding the
  Cloudflare file-count limit. Candidate JSON remains semantically identical to
  the pinned source. See [local gate evidence](../reports/review/2026-10-08-gates.json).
- No candidate package, lifecycle hook, test, installer, binary, browser/server,
  Python environment, MCP server or native helper was executed. Static review
  does not prove runtime safety or compatibility.

## 2026-10-07 — Daily fixed-source review

- Beijing Wednesday; no weekly reconciliation due. Original dirty files and
  untracked m40 artifacts remain untouched. Isolated branch
  `codex/review-new-candidates-20261007` starts from latest origin/main and
  fast-forwards prior audit `1aa961ac37780ed698dda7cdeda0f52da24e706e`.
  Audit PR #28 is the sole update target; source queue PR #2 and independent
  author PR #32 are not automatic merge targets.
- Freeze PR #2 at `be901ae18795997f94180bca8795d258252123d0`:
  5,797 candidates = 1,660 already-listed + 4,115 ready + 22 discovery-held.
  Process 137 identities (62 new keys, 75 changed commits), retaining 3,978
  exact key/commit decisions and their original dates. All 137 fixed manifests
  and same-commit declared patches were retrieved and matched to discovery.
- Fresh dispositions: 5 catalog-reviewed, 36 catalog-held, 41 source-conflict,
  30 duplicate/superseded, 19 example/fixture/archive and 6 non-plugin-package.
  No new unavailable, structural-rejected or catalog-excluded record. Pending 0.
- Ready ledger: 4,115 = 197 catalog-reviewed + 889 catalog-held + 3
  catalog-excluded + 1,367 duplicate/superseded + 1,017 source-conflict + 371
  example/fixture/archive + 199 non-plugin-package + 70 unavailable + 2
  structural-rejected. The 22 discovery-held records are not unreviewed ready
  entries. Catalog: 3,057 = 1,288 reviewed + 1,765 held + 4 excluded; all prior
  3,016 catalog records remain unchanged. Duplicate snapshots are not recertified.
- Reviewed additions: Fullscreen Input, Open Session, Abyssal skin, PRTS skin
  and Thinking Language. Fixed native patch, licenses, npm or Git installation,
  committed entries, versioned DSH statements and absence of lifecycle hooks
  were checked. Session creation may start billed turns; language-prompt intent
  is not a guarantee of model behavior; theme/composer behavior was not run.
- Agy indicator (manifest `home-plugin/agy-indicator/package.json`) explicitly
  declares itself an internal component of agy-first-bridge, not an independent
  install target. KnowLP root only mounts the official MCP adapter; its native
  nested package is the held representative, with conflicting subpath-install
  documentation and unresolved current compatibility/Python companion mapping.
- Blue Bean/Landou is held for raw HTTP authorization evidence: inspected routes
  expose workspace-file preview and account/session operations without an entry
  authentication or Host/Origin guard; absent CORS headers alone are insufficient.
  Outer-host protection is unverified, not a demonstrated runtime exploit.
  Native Hooks, macOS Notify and Landou do have explicit DSH version statements.
  Mixed MIT/noncommercial skill scopes and AGPL/commercial options are recorded
  without inventing license contradictions.
- Archive evidence is bounded inert text only. RefractRouter and Claude-Mem
  timed out; Prime Memory and iLife exceeded compressed limits; the research
  bundle exceeded the retained-text budget before its entries were captured.
  Missing captured members are not proof of remote absence. Database Explorer's
  patch differs only by a retained initial UTF-8 BOM versus HTTP text decoding;
  it remains held for other evidence gaps. All five reviewed archive pairs match.
  Seven differing repository identities have distinct GitHub numeric IDs; no
  rename alias was accepted. See [daily evidence](../reports/review/2026-10-07.json).
- Discovery run 37544620696 is failed/partial: 5 queries, 60 repositories,
  44 bundle manifests and one 5,000,000-byte response-limit error for
  adambkovacs/candidate-experience-benchmark. Latest attempt:
  2026-10-06T23:06:16.837Z; successful watermark 2026-10-06T07:38:02.732Z.
  Valid results were retained; discovery is not exhaustive.
- Cloudflare's 20,000-file deployment limit remains an independent blocker.
  This audit does not delete evidence, alter the exporter, change plans or bypass
  gates. Remote preview must be checked for this exact head independently of
  the unchanged existing production deployment.
- No candidate code, lifecycle hook, test, installer, binary, browser/server,
  Python environment, MCP server or native helper was executed. Static review
  does not prove runtime safety or compatibility.
- Local Node 22.23.1 gates pass: `npm run check` (72 tests), complete ledger,
  diff check and production-origin build (6,126 static pages). Three stale
  snapshot assertions were corrected after focused red tests; focused tests
  then passed 53/53. Formatted candidate data is semantically identical to the
  frozen PR source. Export: 30,636 files / 449,087,227 bytes, largest file
  4,276,124 bytes. This exceeds the 20,000-file deployment ceiling despite the
  successful build. See [local gate evidence](../reports/review/2026-10-07-gates.json).

## 2026-10-06 — Daily fixed-source review

- Beijing Tuesday; no Monday reconciliation due. Preserve the original dirty
  checkout and both untracked m40 files. The isolated dated branch
  `codex/review-new-candidates-20261006` starts from latest origin/main and
  fast-forwards prior audit `f106b692d5798d7d46014442deecb62afe60cbc1`.
  Existing audit PR #28 is the only update target; PR #2 is the discovery queue,
  and independent author PR #32 is not an automatic merge target.
- Freeze source PR #2 at `7c5b3bab1503894cc24b05a0f6f9ed61ddc7d765`:
  5,734 candidates = 1,659 already-listed + 4,053 ready + 22 discovery-held.
  Process 126 changed identities: 66 new keys and 60 changed source SHAs;
  preserve 3,927 exact key/commit decisions with their original review dates.
- Fresh dispositions: 1 catalog-reviewed, 47 catalog-held, 28 source-conflict,
  21 duplicate/superseded, 23 example/fixture/archive, 4 non-plugin-package
  and 2 unavailable. No fresh structural rejection or catalog exclusion.
  The two unavailable fixed manifests returned HTTP 404; no mutable replacement
  source was substituted. The other 124 manifest/patch pairs matched.
- Ready ledger: 4,053 = 193 catalog-reviewed + 860 catalog-held + 3
  catalog-excluded + 1,350 duplicate/superseded + 1,012 source-conflict + 369
  example/fixture/archive + 194 non-plugin-package + 70 unavailable + 2
  structural-rejected. Pending 0. Discovery-held records are outside this ledger.
- Catalog: 3,016 = 1,283 reviewed + 1,729 held + 4 excluded. Add 48 repository
  representatives while preserving all previous 2,968 catalog records exactly.
  A newer-source duplicate does not re-certify or replace its retained snapshot.
- Reviewed: Draft Keeper. MIT Git-source identity, native fixed patch, versioned
  DSH declaration and full no-op host/client entries were checked. No lifecycle
  hooks or runtime dependencies are declared. Browser IndexedDB image retention
  remains a privacy caveat; restoration and compatibility were not runtime-tested.
- Holds preserve public install and npm-to-source mapping gaps, generated/native
  companion closure, missing DSH targets, and separate artwork licensing. AgentRQ
  explicitly scopes AGPL root and Apache plugin licensing; this is not invented
  license conflict. Prompt Seed and DSH Prompt do declare DSH version requirements.
- Link listens on all interfaces and skips token checks when its default token is
  empty. Picflow's inspected raw routes use a Host allowlist and can materialize
  workspace images during listing; authenticated admission is not established.
  Desktop Background permits absent Origin outside the host API fence. These
  are static boundary holds, not demonstrated runtime exploitation. Plugin Share
  does call connection.requestRejection before body parsing and requires import
  confirmation; it is not mislabeled as lacking authentication.
- All 48 selected representative archive manifest/patch pairs match. Archives
  were read only as bounded regular text: 25-MB compressed / 100-MB uncompressed,
  18-MB retained text and 300-KB per member. Missing retained members are not
  proof of remote absence. GitHub numeric IDs confirmed the five inspected
  differing repository identities are distinct, with no alias accepted today.
  See [daily evidence](../reports/review/2026-10-06.json).
- Latest discovery run 37396155337 is failed/partial: 5 queries, 60 repositories,
  39 bundle manifests, one response-size error for bojieli/OpenTallas. Attempt
  2026-10-06T00:51:34.284Z; successful watermark 2026-10-05T16:08:48.173Z.
  Valid results are retained; this is not exhaustive discovery.
- Cloudflare's 20,000-file limit remains a separate release blocker. Do not
  delete evidence, alter the site exporter, upgrade a plan or bypass checks in
  this audit. Remote preview and existing production are checked independently.
- No candidate code, lifecycle hook, test, installer, binary, browser/server,
  Python environment, native helper or MCP server was executed. Static review
  does not prove runtime safety or compatibility.
- Local Node 22.23.1 checks passed: full `npm run check` (70 tests), complete
  ledger, diff check and production-origin build (6,044 static pages). Counts,
  signal formatting and queue formatting were corrected after red checks;
  formatted candidate values exactly match the frozen PR source.
  Export: 30,226 files / 443,108,986 bytes; largest file 4,257,773 bytes.
  A successful local build does not clear the 20,000-file deployment ceiling.
  See [local gate evidence](../reports/review/2026-10-06-gates.json).

## 2026-10-05 — Daily fixed-source review and Monday reconciliation

- Beijing Monday. Original dirty checkout and untracked m40 files are preserved;
  reuse the isolated worktree on `codex/review-new-candidates-20261005`, based on
  latest origin/main with the prior audit `e2df7c474ae2d4e3c7ed1d6a6f6e00aa9d6d23b2`
  fast-forwarded. Existing audit PR #28 is the sole update target; PR #2 is a queue.
- Freeze PR #2 at `ffe38f5acc7b83fe31afe8fabbd8f0733aea9f2b`: 5,668 candidates =
  1,659 already-listed + 3,987 ready + 22 discovery-held. Process 210 identities:
  104 new keys and 106 changed source commits; preserve 3,777 exact key/commit
  decisions and their dates. All 210 fixed manifests and same-SHA patches match.
- Fresh dispositions: 3 catalog-reviewed, 60 catalog-held, 39 source-conflict,
  78 duplicate/superseded, 21 example/fixture/archive and 9 non-plugin-package.
  No fresh unavailable, structural rejection or catalog exclusion. Pending 0.
- Current ready ledger: 3,987 = 192 catalog-reviewed + 818 catalog-held + 3
  catalog-excluded + 1,339 duplicate/superseded + 1,002 source-conflict + 369
  example/fixture/archive + 194 non-plugin-package + 68 unavailable + 2
  structural-rejected. Discovery-held records are outside the ready ledger.
- Catalog: 2,968 = 1,282 reviewed + 1,682 held + 4 excluded. Add 63 repository
  entries while preserving all previous 2,905 records exactly. Newer-source
  duplicate decisions do not re-certify or replace older catalog snapshots.
- Reviewed: UI Quote, Selection Quote and Recent sidebar. Fixed manifest/patch,
  licenses, Git-source installation, versioned DSH declarations and full host /
  client entry artifacts were read. Selection Quote's prepublishOnly hook was
  recorded, not run; the other two have no lifecycle hook. Shared reference
  names and host DOM selectors remain runtime compatibility caveats.
- GitHub numeric IDs confirm two renames: dsh-propmt to dsh-prompt is held for
  version compatibility, not a source conflict; reactive-resume's moved owner
  maps to the existing catalog ID and adds no duplicate. Tack base/run/web are
  application profiles; dsh-plugin-kit has an empty patch and library exports.
- Holds explicitly preserve unresolved public install paths, version targets,
  root/asset licenses, generated exports, Python/MCP/native companion closure,
  destructive or autonomous execution policy, and paid-model raw HTTP admission.
  Session cascade deletion contains a connection authentication fence; it is not
  mislabeled as missing authentication. Liquid Glass's modification notice says
  it preserves MIT grants; its hold is compatibility/artifact evidence, not an
  invented license conflict.
- Bounded source archives: 63 of 66 selected representative manifest/patch pairs
  match; two archive requests timed out and one exceeded the compressed ceiling.
  Raw fixed-source identity still matches for all 210. A missing retained member
  is not proof that a remote file does not exist; no generated artifact is inferred
  from npm metadata alone. See [daily evidence](../reports/review/2026-10-05.json).
- Latest discovery run 37239694105 is partial/failed: 5 queries, 60 repositories,
  47 manifests, 3 response-size errors (bojieli/OpenTallas, yieldchaser/Shipping,
  stablyai/orca). Attempt 2026-10-04T22:21:32.926Z; successful watermark remains
  2026-10-04T13:16:38.528Z. Valid results are retained, not called complete.
- Monday comparison includes main, source PR #2, prior/current PR #28 and PR #32
  across candidates, snapshot, ledger, catalog and both READMEs. PR #32's Archive
  Management evidence changes are read-only and not an auto-merge target.
  Details and current gate evidence: [weekly reconciliation](../reports/review/2026-10-05-weekly.md).
- Cloudflare's 20,000-file limit remains an independent release blocker. Do not
  delete audit evidence, redesign the exporter, buy an upgrade or bypass checks
  within this audit. Existing production is checked separately from preview.
- No candidate code, hooks, tests, installers, binaries, browser/server, Python
  environment, native helper or MCP server was executed. Static review is not
  runtime safety or compatibility proof.
- Local Node 22.23.1 gates passed: `npm run check` (68 tests), complete-ledger
  validation, diff check and production-origin build (5,948 static pages).
  Export contains 29,746 files / 436,121,815 bytes; largest file 4,253,774 bytes.
  This exceeds the confirmed Pages file ceiling, despite successful local build.

## 2026-10-04 — Daily fixed-source review

- Beijing Sunday; no Monday reconciliation due. Original dirty checkout and
  both untracked m40 files preserved. Isolated dated branch
  `codex/review-new-candidates-20261004` starts from latest origin/main and
  fast-forwards prior audit `95cfc83f412aa0f8ac1ae3179269cb7447c8a652`.
- PR #2 frozen at `e331314467fa86de2dd1afb972ed423545b195d1`.
  Queue 5,564 = 1,659 already-listed + 3,883 ready + 22 discovery-held.
  Processed 220 changes: 129 new keys and 91 changed source commits;
  reused 3,663 exact key/commit decisions with original review dates.
- All 220 fixed manifests and same-commit patches returned 200 and match
  the frozen bundle identity. Every candidate commit is 40 hexadecimal
  characters. No mutable source was substituted.
- Fresh dispositions: 7 catalog-reviewed, 50 catalog-held, 41 source-conflict,
  90 duplicate/superseded, 31 example/fixture/archive, 1 unavailable; zero
  non-plugin, structural rejection or catalog exclusion. Pending: 0.
- Ready ledger: 3,883 = 195 catalog-reviewed + 772 catalog-held + 3
  catalog-excluded + 1,306 duplicate/superseded + 987 source-conflict + 359
  fixture/archive + 191 non-plugin + 68 unavailable + 2 structural rejections.
  The 22 discovery-held records remain outside the ready ledger.
- Catalog: 2,905 = 1,279 reviewed + 1,622 held + 4 excluded; 57 new
  repository-level entries. All previous 2,848 catalog entries remain exactly
  unchanged. Newer-source duplicates do not re-certify retained catalog code.
- Reviewed additions: team quorum controls, Hermes cost dashboard,
  session insight, two distinct Russian locale packages, turn-status text
  and live pricing. Fixed manifest/patch, repository/package license,
  documented Git-source installation, versioned DSH targets and inspected
  entry modules are recorded. Live Pricing has a prepublishOnly check hook;
  the other six declare no lifecycle hooks. None were run. Private source
  installation is not npm publication; displayed prices are not certified.
- Holds preserve raw HTTP authorization gaps for message/session deletion,
  process launching and paid prompt optimization; Feishu's shared default
  password/empty-token deployment policy; Novel Forge's postinstall mutation
  of dependency package manifests; and unlicensed audio/video/wallpaper
  assets. Loopback/Host/optional Origin checks are not silently called absent,
  nor treated as authenticated host-session admission.
- The prompt-slim package is unavailable because its fixed manifest/README
  explicitly says broken and abandoned, not because we executed it. The
  vendored DSHM mobile package has conflicting upstream install identity.
  MCP OAuth Gateway remains held as a configuration bundle with unresolved
  version/companion mapping, not mislabeled a non-plugin solely for lacking
  its own host code.
- Source archives were inspected only as bounded regular text. Of 59
  repository representatives, 54 archive manifest/patch pairs matched;
  three exceeded the compressed limit and two timed out, all held.
  Source-only exports, truncated entries and incomplete companion modules
  remain explicitly unresolved. See [daily evidence report](../reports/review/2026-10-04.json)
  for fixed manifests, licenses, npm identity, hashes and limitations.
- Discovery [37157520875](https://github.com/coolbat/awesome-dsh-plugins/actions/runs/37157520875)
  completed 5 bounded incremental queries, observing 60 repositories and
  31 bundle manifests with no reported errors. Successful watermark:
  `2026-10-03T22:10:34.402Z`. This does not establish exhaustive discovery.
- PR #2 remains a source queue, not a merge target. At intake it was
  UNSTABLE: Cloudflare preview succeeded, but Actions 37157610298 was
  action_required. PR #28 must pass its own exact-head gates. The prior
  audit preview failed Cloudflare's 20,000-file limit; no exporter redesign,
  evidence deletion, paid upgrade or gate bypass is part of this audit.
- No candidate code, hooks, tests, installers, binaries, browser/server,
  Python environment, native helper or MCP server was executed. Static
  review is not runtime safety or compatibility proof. Local, CI, preview,
  merge and production checks remain independent acceptance stages.
- Local validation passed on Node 22.23.1: `npm run check` (66 tests),
  `validate-review-ledger --require-complete`, `git diff --check`, and the
  production-origin build (5,822 routes). Export: 29,116 files, 426,948,191
  bytes, largest file 4,242,460 bytes; still over the known 20,000-file ceiling.

## 2026-10-03 — Daily fixed-source review

- Beijing Saturday; no Monday reconciliation due. Original dirty checkout and
  both untracked m40 files preserved. Isolated dated branch
  `codex/review-new-candidates-20261003` starts from latest origin/main and
  fast-forwards the prior audit `cc905936317982ec21fafa4626f57b2f8486712b`.
- PR #2 frozen at `f66696e7b2adb0e601cb7f669b5ac851cfbab490`.
  Queue 5,435 = 1,659 already-listed + 3,754 ready + 22 discovery-held.
  Processed 140 changes: 76 new keys and 64 changed source commits;
  reused 3,614 exact key/commit decisions and original review dates.
- 139 fixed manifests and same-commit patches match frozen identity. The
  remaining ALBUSHU/dsh-open-animation fixed manifest returned 404 on two
  read-only requests and is unavailable; no mutable source was substituted.
  All candidate source commits are 40 hexadecimal characters.
- Fresh dispositions: 4 catalog-reviewed, 44 catalog-held, 56 source-conflict,
  31 duplicate/superseded, 4 example/fixture/archive, 1 unavailable; zero
  non-plugin, structural rejection or catalog exclusion. Pending: 0.
- Ready ledger: 3,754 = 189 catalog-reviewed + 730 catalog-held + 3
  catalog-excluded + 1,264 duplicate/superseded + 959 source-conflict + 349
  fixture/archive + 191 non-plugin + 67 unavailable + 2 structural rejections.
  The 22 discovery-held records remain outside the ready ledger.
- Catalog: 2,848 = 1,272 reviewed + 1,572 held + 4 excluded; 48 new
  repository-level entries. All 2,800 previous catalog entries remain exactly
  unchanged. Newer-source duplicates do not re-certify retained catalog code.
- Reviewed additions: page refresh (documented repository subdirectory and
  DSH 0.2.0-rc.2), session list (documented Git-source install and DSH 0.1.5+),
  auto paste (matching npm gitHead, host Typert RPC and scoped file writes),
  sidebar balance (Git-source private package, host remote.account API and
  DSH 0.1.7-rc.2 peer). All four have no package lifecycle hooks.
- Holds include VPS mutable-main privileged shell payloads, WeChat sender
  trust policy, raw Tavily probe and Agent Ping approval routes without
  demonstrated session authentication, and Herta upstream animation/artwork
  licensing. Puzzle Mode does call requestRejection; its hold concerns file
  containment/mutation policy, not missing HTTP authentication. PolyForm
  Noncommercial license text was recovered for PBFuzz and is preserved.
- Source inspection used fixed-SHA archives as text, never executing them.
  45 of 48 selected archive manifest/patch pairs matched raw fixed evidence;
  three bounded archive requests timed out and remain held. Samples are
  capped and incomplete module/companion closure is explicitly held.
  See [daily evidence report](../reports/review/2026-10-03.json) for fixed
  manifests, licenses, npm identity, archive/file hashes and limitations.
- Discovery [37075568007](https://github.com/coolbat/awesome-dsh-plugins/actions/runs/37075568007)
  is partial: 5 bounded incremental queries, 60 repositories, 48 bundle
  manifests; stablyai/orca and gmh5225/awesome-game-security exceeded the
  5,000,000-byte response limit. Valid results retained; last successful
  watermark is `2026-10-02T07:03:57.127Z`. Discovery is not exhaustive.
- PR #2 is a source queue, not a merge target. At intake it was UNSTABLE:
  Cloudflare preview succeeded but Actions 37075701317 was action_required.
  PR #28 must pass its own exact-head gates. The prior audit preview failed
  Cloudflare's 20,000-file limit; no exporter redesign, evidence deletion,
  paid upgrade or gate bypass is part of this audit.
- No candidate code, hooks, tests, installers, binaries, browser/server,
  Python environment, native helper or MCP server was executed. Static
  review is not runtime safety or compatibility proof. Local, CI, preview,
  merge and production checks are independent acceptance stages.
- Local validation passed on Node 22.23.1: `npm run check` (64 tests),
  `validate-review-ledger --require-complete`, `git diff --check`, and the
  production-origin build (5,708 routes). Export: 28,546 files, 418,583,716
  bytes, largest file 4,216,901 bytes; still over the known 20,000-file ceiling.

## 2026-10-02 — Daily fixed-source review

- Beijing Friday; no Monday reconciliation due. Preserved the original dirty
  checkout and both untracked m40 files. Dated isolated branch
  `codex/review-new-candidates-20261002` starts from origin/main and
  fast-forwards the previous audit `1d319d01d3f73acd38f84b7d66af2f6652585d06`.
- PR #2 frozen at `2997bd81dfcc0aebb53bf716646602be7335327e`.
  Queue 5,359 = 1,659 already-listed + 3,678 ready + 22 discovery-held.
  Processed 146 changes: 73 new keys and 73 changed source commits;
  reused 3,532 exact key/commit decisions with historical dates unchanged.
- Fixed manifest/patch identity: 144 matching 200 responses, plus 2 fixed
  manifests returning 404, classified unavailable (cloudyun888/dsh-roadmap
  and YGHHT/dsh-flow-effort). Every source commit is 40 hexadecimal characters.
- Fresh dispositions: 3 catalog-reviewed, 37 catalog-held, 24 source-conflict,
  51 duplicate/superseded, 28 example/fixture/archive, 1 non-plugin-package,
  2 unavailable; 0 structural-rejected or catalog-excluded. Pending: 0.
  ACRYL Desktop is explicitly classified as the Electron host/application,
  not admitted as a plugin merely because it has bundle metadata.
- Complete ready ledger: 3,678 = 187 catalog-reviewed + 691 catalog-held + 3
  catalog-excluded + 1,253 duplicate/superseded + 938 source-conflict + 347
  fixture/archive + 191 non-plugin + 66 unavailable + 2 structural rejections.
  Discovery-held 22 remains outside that ledger, not silently approved.
- Catalog 2,800 = 1,268 reviewed + 1,528 held + 4 excluded. Added 40 unique
  repository entries; all previous 2,760 catalog records remain unchanged.
  Newer-source duplicate decisions do not re-certify historical catalog code.
- Reviewed additions: MiMo TTS (explicit requestRejection route fence and
  indexed recording identities), sidebar pins (settings/DOM migration),
  and MiMo skin (visual settings and included MIT dependency notices).
  Source install is distinguished from npm publication. Credentials,
  voice-sample disclosure, paid usage, local persistence, UI compatibility
  and build hooks remain stated risks, not runtime acceptance.
- Holds include missing version/installation/artifact evidence, unconfirmed
  artwork rights, and raw HTTP routes without demonstrated authenticated
  admission (including the Bill HTTP fallback and MC Art dispatch).
  Media Studio reads tool-supplied paths and detaches work if its controller
  refuses; EverOS defaults to a shared plain-HTTP memory scope; Legion's
  unbounded defaults and prompt-based approval require policy acceptance.
  No vulnerability exploitation or complete dependency audit is claimed.
- Discovery [36939713145](https://github.com/coolbat/awesome-dsh-plugins/actions/runs/36939713145)
  is partial: 5 bounded incremental queries, 60 repositories, 69 bundle
  manifests; ArmourPiercer1/dsh-agent-team exceeded the 5,000,000-byte GitHub
  response limit. Valid results retained; last successful watermark remains
  `2026-10-01T14:34:30.765Z`. This is not exhaustive discovery.
- PR #2 is the source queue, not the merge target. At intake it was UNSTABLE:
  its Cloudflare preview succeeded, but Actions 36939912182 was action_required
  with no completed quality job. Neither status clears PR #28's own gates.
- Evidence: [daily source report](../reports/review/2026-10-02.json), including
  fixed manifests, patch hashes, licenses, installation metadata, bounded
  source sample hashes and supplemental source hashes. No candidate package,
  code, hooks, tests, installer, binary, browser, server, Python environment,
  native helper or MCP server was executed. Static review is not runtime
  safety or compatibility proof.
- Local checks, exact-head CI/preview, merge and production remain independent
  gates. The prior audit preview hit Cloudflare's 20,000-file ceiling.
  No export redesign, evidence deletion, plan purchase or bypass is authorized.
- Final local validation passed on Node 22.23.1: `npm run check` (62 tests),
  complete-ledger validation, `git diff --check`, and production-origin build
  (5,612 routes). Export: 28,066 files, 411,589,858 bytes, largest 4,202,338
  bytes, still above the observed Cloudflare file limit.

## 2026-10-01 — Daily fixed-source review

- Beijing Thursday; no Monday reconciliation due. The original dirty checkout
  and both untracked m40 files are preserved. A dated branch starts from
  origin/main and fast-forwards the prior audit in the isolated checkout.
- PR #2 frozen at `cb5d738a24169347994f6976bd6b1bf8a7584c09`;
  previous audit `742a50ebb011e5be32afff0cd8b31e1464a40ad4`.
  Queue 5,285 = 1,658 already-listed + 3,605 ready + 22 discovery-held.
- Processed 123 changes: 64 new keys and 59 changed source commits. Reused
  3,482 exact key/commit decisions and historical dates. All 123 fixed
  manifests and same-commit patches returned 200 and matched frozen identity.
- Fresh dispositions: 5 catalog-reviewed, 38 catalog-held, 35 source-conflict,
  29 duplicate/superseded and 16 example/fixture/archive. Zero unavailable,
  non-plugin, structural-rejected or catalog-excluded additions. Pending: 0.
- Complete ready ledger: 3,605 = 186 catalog-reviewed + 662 catalog-held + 3
  catalog-excluded + 1,223 duplicate/superseded + 934 source-conflict + 340
  fixture/archive + 191 non-plugin + 64 unavailable + 2 structural rejections.
  Discovery-held 22 remains outside this ledger, not silently approved.
- Catalog 2,760 = 1,265 reviewed + 1,491 held + 4 excluded. Added 43 unique
  repository entries and retained all previous 2,717 records unchanged.
  Newer-source duplicate dispositions do not re-certify old catalog code.
- Reviewed additions: theme studio, Dracula theme, Keenable search adapter,
  Emacs bridge and instruction-rule loader. Fixed manifests, patches,
  repository/package licenses, declared DSH targets, source/installation
  mappings, lifecycle hooks and important capabilities were inspected.
  Emacs bearer tokens, localStorage and SSE query transport retain local-origin
  and log-exposure risks. Prompt rules remain untrusted input. Neither these
  interfaces nor package builds were executed.
- Holds distinguish missing evidence from policy decisions: permissive raw
  HTTP admission, missing version targets, unresolved public/workspace
  artifacts, native binary/model provenance and artwork license scope.
  Browser actions and commit/push tools need explicit runtime policy
  acceptance. A root skill entry resolves ../assets outside its own package.
  Loulan's explicit hello test plugin is a fixture; its actual MCP package is
  the held repository representative, with the rules package a duplicate.
- Preserve actual license headings: DSH VCS has custom noncommercial terms;
  Role Model has modified BUSL-1.1 twenty-year change terms. Neither is
  automatically relabeled MIT or currently AGPL. Their unresolved artifact
  mappings are held separately from the recorded license text.
- Discovery [36789030119](https://github.com/coolbat/awesome-dsh-plugins/actions/runs/36789030119)
  is partial: 5 bounded incremental queries, 60 repositories, 31 bundle
  manifests and 2 oversized GitHub responses (stablyai/orca and
  adambkovacs/candidate-experience-benchmark). Valid results were retained;
  successful watermark remains `2026-09-30T06:49:12.685Z`. Not exhaustive.
- Evidence: [daily source report](../reports/review/2026-10-01.json), with
  fixed source metadata, bounded sample hashes and supplemental source hashes.
  Samples do not prove npm tarball equivalence. No candidate code, hooks,
  tests, installer, binary, browser, server, Python environment, native helper
  or MCP server was executed. Static review is not runtime safety or
  compatibility proof.
- Local validation, exact-head quality/preview, merge and production are
  independent gates. PR #2 preview success does not approve PR #28. The
  existing audit preview fails Cloudflare's observed 20,000-file ceiling;
  this does not authorize export redesign, evidence deletion, paid-plan
  changes, bypass or repeat production publication.
- Final local validation passed on Node 22.23.1: `npm run check` (60 tests),
  complete-ledger validation, `git diff --check`, and production-origin build
  (5,532 routes). Export: 27,666 files, 405,694,100 bytes, largest 4,190,782
  bytes. This still exceeds the observed Cloudflare 20,000-file ceiling.

## 2026-09-30 — Daily fixed-source review

- Beijing Wednesday; no Monday reconciliation due. Original dirty checkout
  and both untracked m40 files preserved. Reused a clean isolated checkout;
  dated branch starts at origin/main and fast-forwards the previous audit.
- PR #2 frozen at `2470f4ea576d8553aa6579006ecda7e1c49dda46`;
  previous audit `0257659222b82bbfba2d453ba5ca1691c94f897a`.
  Queue 5,221 = 1,658 already-listed + 3,541 ready + 22 discovery-held.
- Reviewed 59 increments: 42 new keys and 17 changed source commits; reused
  3,482 exact key/commit decisions with their original review dates. All 59
  manifests and same-commit patches returned 200 and matched frozen identity.
- Fresh dispositions: 6 catalog-reviewed, 23 catalog-held, 13 duplicate or
  superseded, 8 source-conflict, 9 example/fixture/archive; zero non-plugin,
  unavailable, structural-rejected or catalog-excluded additions. Pending: 0.
- Complete ready ledger: 3,541 = 184 catalog-reviewed + 632 catalog-held + 3
  catalog-excluded + 1,211 duplicate/superseded + 919 source-conflict + 335
  fixture/archive + 191 non-plugin + 64 unavailable + 2 structural rejections.
  Discovery-held 22 is outside this ready ledger, not silently approved.
- Catalog: 2,717 = 1,260 reviewed + 1,453 held + 4 excluded. Added 29 unique
  repository entries; all previous 2,688 catalog records remain unchanged.
  Newer-source duplicate decisions do not re-certify retained catalog code.
- Reviewed additions: balance monitor, timezone date context, workspace prompt,
  MCP server settings, Telegram integration, Windows Everything search. Their
  licenses, manifests, patches, installation identities, declared version
  targets, lifecycle fields and important capability boundaries were inspected.
  MCP mounting, external messaging and subprocess search remain capabilities
  with runtime risks; no candidate was installed or invoked.
- Held evidence gaps include missing lib/dist exports, unmapped public
  artifacts, absent version targets, unresolved license scopes, and raw HTTP
  routes whose same-origin checks do not prove user authentication. Session
  deletion has UI confirmation but a model-facing path without that argument;
  Ollama delegation can remove all deny-list filters. These policy gaps remain
  explicit holds, not silently accepted. RefractRouter's benchmark-validation
  adapter and a pnpm temporary store copy are explicit fixture/archive records.
- Discovery [36642835947](https://github.com/coolbat/awesome-dsh-plugins/actions/runs/36642835947)
  is partial: 5 bounded incremental queries, 60 repositories, 32 bundle
  manifests, 2 oversized responses (ultrametricai/ultrametric and
  damianvtran/local-operator-ui). Valid results retained; last-success watermark
  remains `2026-09-29T14:08:02.276Z`. This is not exhaustive discovery.
- Evidence: [daily source report](../reports/review/2026-09-30.json).
  Source samples are bounded; their hashes do not establish npm tarball
  equivalence. No candidate code, hooks, tests, installer, browser, server,
  Python environment, native helper, binary or MCP server was executed.
  Static review is not runtime safety or compatibility proof.
- Local gates, exact-head CI/preview, merge and production remain separate.
  Prior preview hit Cloudflare's observed 20,000-file ceiling; this does not
  authorize export redesign, evidence deletion, paid-plan changes or bypass.

- Final local validation passed with Node 22.23.1: `npm run check` (58 tests),
  complete-ledger validation, `git diff --check`, and the production-origin
  build (5,446 generated routes). Export measured 27,236 files, 399,277,540
  bytes total, largest file 4,170,368 bytes. Formatting and a nullable test
  assertion were corrected before final green checks. The export file count
  still exceeds the previously observed Cloudflare 20,000-file limit.

## 2026-09-29 — Daily fixed-source review

- Beijing Tuesday; no Monday reconciliation is due. The original dirty
  checkout was preserved, including both untracked m40 review files. The
  dated isolated branch began at origin/main and fast-forwarded the previous
  audit checkpoint. PR #28 is updated in place, not merged speculatively.
- Frozen PR #2: `8a2066e08c9273684d85ff3372fde9914ea784fe`.
  Previous audit: `b657278324a1d1a3b2f1c242b7c5adee469dfa73`.
  Queue: 5,178 = 1,657 already-listed + 3,499 ready + 22 discovery-held.
- Processed 201 changes: 77 new keys and 124 changed source commits. Reused
  3,298 exact key/commit decisions and their historical review dates. All
  source commits have 40 characters. 200 manifests and same-commit patches
  returned HTTP 200 and matched the queue; LielingAi/dsh-zhishi-tools has a
  fixed-manifest 404 and is explicitly unavailable, not silently skipped.
- Fresh dispositions: 2 catalog-reviewed, 22 catalog-held, 92
  duplicate-or-superseded, 48 source-conflict, 30 example/fixture/archive,
  6 non-plugin-package, 1 unavailable; zero structural-rejected and
  catalog-excluded additions. Ready ledger pending: 0.
- Complete ledger: 3,499 = 181 catalog-reviewed + 610 catalog-held + 3
  catalog-excluded + 1,205 duplicate/superseded + 916 source-conflict + 327
  example/fixture/archive + 191 non-plugin + 64 unavailable + 2 structural
  rejections. Discovery-held 22 remains outside this ready-review ledger.
- Catalog: 2,688 = 1,254 reviewed + 1,430 held + 4 excluded. Added 24 unique
  repository entries and preserved all 2,664 previous catalog records exactly.
  GitHub repository IDs prove the desktop and Reactive Resume owner/name
  changes are aliases; no duplicate catalog entries or invented source
  conflicts were added. Duplicate/newer snapshots do not re-certify old code.
- Reviewed additions are Linghun persistent memory (explicit legacy DSH range,
  below 0.2.0) and the warm theme overlay (explicit Git-source installation).
  npm 404 does not invalidate a documented source-installed local-scope package.
  Their fixed patches, manifests, licenses, exported modules, version targets,
  lifecycle declarations and important capabilities were inspected.
- Holds distinguish evidence gaps: Grok's update overrides minimumReleaseAge;
  Caveman rewrites shell commands at the execution boundary; several raw
  configuration routes lack demonstrated connection authentication; artworks
  are not covered by code MIT notices. Blueprint's root SATA-2.1 and nested
  MIT licenses are separate scopes, while its toolbar needs an external host
  patch. Mattermost has an actual MIT LICENSE despite stale README text, but
  lacks a versioned DSH target. Private core product composition is non-plugin;
  its independent native model adapter is separately held for installation,
  licensing and workspace artifact closure.
- Discovery [36500072115](https://github.com/coolbat/awesome-dsh-plugins/actions/runs/36500072115)
  is partial: 5 incremental queries, 60 repositories, 79 bundle manifests,
  one oversized GitHub response for HaroldZ32/My-Power-Dsh. Valid results were
  retained; success watermark stayed `2026-09-28T15:35:46.834Z`. This is not
  exhaustive discovery and the failed run is not reported as success.
- Evidence: [daily source report](../reports/review/2026-09-29.json).
  Source inspection and large-file samples are bounded; captured hashes do
  not claim npm tarball equivalence. No candidate code, lifecycle hook, test,
  installer, binary, browser, server, Python environment, MCP server or native
  helper was executed. Static review is not runtime safety or compatibility proof.
- Local validation, exact-head remote quality/preview, merge and production
  are independent gates. The prior Cloudflare preview failed at the observed
  20,000-file ceiling. A file-limit failure does not authorize a redesign,
  paid-plan change, bypass or repeated production release.
- Final local gates passed under Node 22.23.1: `npm run check` (56 tests),
  complete-ledger validation (3,499 records, 0 pending), generated bilingual
  README checks, types/format, `git diff --check`, and the production-origin
  build (5,388 generated routes; 26,946 files; largest 4,148,938 bytes).
  Newly added catalog capability signals were manually refined so README
  keyword hits are not misreported as proven runtime behavior. Fresh exact-head
  remote gates remain mandatory; local build success is not deployment success.

## 2026-09-28 — Daily fixed-source review and Monday reconciliation

- Beijing Monday. The original dirty checkout was preserved; a dated branch
  began at origin/main and fast-forwarded the previous audit checkpoint in the
  clean isolated checkout. PR #28 is updated in place.
- Source PR #2: `e7b56e9d591e50bc3edea698231932bebdfa5d2f`.
  Previous audit: `b8347f6bcbaa1ecd3247d2ad73251447d3c2cdbd`.
  Queue: 5,100 = 1,657 already-listed + 3,422 ready + 21 discovery-held.
- Processed 241 fixed-source changes: 95 new keys and 146 changed commits;
  reused 3,181 exact key-and-commit dispositions and historical review dates.
  All 241 manifests and same-commit patches returned HTTP 200 and matched the
  frozen identities; all commits are 40 characters.
- Increment: 4 catalog-reviewed + 52 catalog-held + 74 duplicate/superseded
  + 54 source-conflict + 48 example/fixture/archive + 9 non-plugin-package.
  No new unavailable, structural-rejected or catalog-excluded decisions.
  Tack host compositions and the Acryl desktop host are not standalone plugins;
  the deprecated bridge is classified separately as an archive.
- Complete ledger: 3,422 = 179 catalog-reviewed + 598 catalog-held
  + 3 catalog-excluded + 1,169 duplicate/superseded + 896 source-conflict
  + 326 example/fixture/archive + 186 non-plugin-package + 63 unavailable
  + 2 structural-rejected. Pending: 0. The 21 discovery-held records are outside
  this ready ledger, not silently completed plugin reviews.
- Catalog: 2,664 = 1,252 reviewed + 1,408 held + 4 excluded. All previous 2,608
  catalog entries are unchanged; 56 unique repository entries were added.
  A duplicate/newer-source decision does not re-certify a retained old snapshot.
- Reviewed additions cover Cline Pass routing, Sage memory, TokenLab routes
  and opt-in cache warming. Static evidence covers fixed patches, licensing,
  npm or documented Git installation, lifecycle scripts, versioned DSH targets,
  source/build mapping and capabilities. Credentials, model costs, permanent
  memory deletion, a dependency MCP server and process-wide fetch interception
  remain risks rather than runtime endorsements.
- Holds preserve specific evidence: raw session-deletion routes lack host
  authentication; optional admission can fail open; a prepare hook requires a
  sibling host checkout; a browser runs with no sandbox; a code-server launch
  disables authentication and workspace trust; game artwork is outside a code
  MIT license; a preset upgrade can replace an existing unmarked directory.
- Latest discovery [36354770229](https://github.com/coolbat/awesome-dsh-plugins/actions/runs/36354770229)
  completed five bounded incremental queries: 60 repositories, 81 bundle
  manifests and zero errors. Success watermark: `2026-09-27T22:17:50.201Z`.
  The preceding failed run retained valid partial results without advancing
  its success watermark. This is not exhaustive internet discovery.
- Evidence: [daily report](../reports/review/2026-09-28.json),
  [Monday reconciliation](../reports/review/2026-09-28-weekly.md) and
  [machine-readable reconciliation](../reports/review/2026-09-28-weekly.json).
  Bounded-source hashes cover captured text only. No candidate code, hook,
  test, installer, binary, browser, server, Python environment, MCP server or
  native helper was executed; only existing local project dependencies run.
- Audit, exact-head quality/preview, merge and production are separate gates.
  A Pages file-limit failure does not authorize export redesign, paid-plan
  changes, bypass or production retry. Static review is not runtime safety
  or compatibility proof.

- Local gates passed under Node 22.23.1: `npm run check` (54 tests), complete
  ledger validation (3,422 records, 0 pending), bilingual README checks,
  `git diff --check` and production-origin build (5,340 static pages).
  Output: 26,706 files; largest 4,140,929 bytes. The known Cloudflare
  20,000-file ceiling remains exceeded; successful local build is not deployment.
- Monday reconciliation found no duplicate candidate/ledger keys, catalog
  ids/repositories/fixed sources, non-fixed commits, missing own-snapshot ledger
  entries or invalid catalog mappings. PR #2 has 2,286 current ready identities
  absent from its old ledger; this audit covers all of them. Current ready queue
  equals the frozen snapshot and PR #2 semantically. Main and both audit README
  generations were checked; PR #2's README/catalog still match main.
- Production remains successful main `6dee785987fb983e4d585afd95abc155d112e3ab`:
  1,020 reviewed, 688 held, 1 excluded. The three canonical paths return 200;
  `/en/` returns 301 to `/`. Public and evidence URL sets match main exactly.
  This is an existing production deployment, not publication of today's audit.

## 2026-09-27 — Daily fixed-source review

- Beijing Sunday; no Monday reconciliation was due. The original dirty checkout
  was preserved. This dated isolated branch began at origin/main and fast-forwarded
  the preceding audit checkpoint; PR #28 is updated in place.
- Source PR #2: `a948a17727a438d1ebc2f459a51d1d05e204a4fc`.
  Previous audit: `c743290133c9d155beab2f85f7bb094b21ece0c1`.
  Queue: 5,005 = 1,657 already-listed + 3,327 ready + 21 discovery-held.
- Processed 203 fixed-source changes: 80 new keys and 123 changed commits.
  Reused 3,124 exact key-and-commit dispositions; historical review dates were
  retained. All frozen identities use 40-character commits. 201 manifests and
  same-commit patches matched; the two honghufox bio presets returned manifest
  HTTP 404 and are unavailable at their fixed identities.
- Increment: 5 catalog-reviewed + 38 catalog-held + 76 duplicate/superseded
  + 37 source-conflict + 44 example/fixture/archive + 1 non-plugin-package
  + 2 unavailable. Zero new structural-rejected or catalog-excluded decisions.
  The acryl desktop host is not an independent plugin; the private experimental
  Human Harness composition is not a published catalog entry.
- Complete ready ledger: 3,327 = 177 catalog-reviewed + 553 catalog-held
  + 3 catalog-excluded + 1,155 duplicate/superseded + 873 source-conflict
  + 318 example/fixture/archive + 183 non-plugin-package + 63 unavailable
  + 2 structural-rejected. Pending: 0. The 21 discovery-held records are outside
  the ready ledger and are not silently treated as completed plugin reviews.
- Catalog: 2,608 = 1,248 reviewed + 1,356 held + 4 excluded. All previous 2,565
  catalog records remain unchanged; 43 unique repository entries were added.
  A duplicate/newer-source disposition does not re-certify the historical snapshot.
- Reviewed additions cover compaction rescue, associative memory, a federated
  registry, database tools and ACP transcript replay. Fixed patches, licenses,
  npm/Git identity, source-build mappings, lifecycle metadata, versioned host
  declarations and capability boundaries were inspected. Database mutations,
  model-bound conversation data, native canvas dependencies, MCP configuration
  and third-party plugin installation remain risks, not runtime endorsements.
- Holds include raw HTTP authorization gaps, missing public install mappings,
  host-version contracts, license scope and companion/native artifacts. In
  particular: Comate's random-bearer shim does not authenticate separate raw
  status/action routes; sidebar file writes accept a missing Origin; recall's
  caller-lineage lookup explicitly fails open; a HarmonyOS fork's root package
  name differs from the module selected by its patch. These are not promoted.
- Discovery [36274749276](https://github.com/coolbat/awesome-dsh-plugins/actions/runs/36274749276)
  was partial: 60 repositories, 66 bundle manifests, five incremental queries,
  one oversized response (HaroldZ32/My-Power-Dsh). Valid results were retained;
  last successful watermark: `2026-09-26T17:15:20.345Z`. No exhaustive claim.
- Evidence: [September 27 fixed-source report](../reports/review/2026-09-27.json).
  Hashes of bounded samples cover captured text only. No candidate code, lifecycle
  hook, test, installer, binary, browser, server, Python environment, MCP server
  or native helper was executed. Existing local project dependencies were reused.
- Audit, exact-head CI/preview, merge and production are separate gates. The
  existing Cloudflare file-limit failure does not authorize export redesign,
  a paid plan, bypass or production retry. Static review is not runtime safety
  or compatibility proof.

- Local gates passed under Node 22.23.1: `npm run check` (52 tests), complete
  ledger validation (3,327 records, 0 pending), bilingual README checks,
  `git diff --check` and production-origin build (5,228 static pages).
  Candidate data equals fixed PR #2 semantically; all old catalog entries remain
  unchanged, with no duplicate keys, catalog ids/repositories or non-fixed SHAs.
  Output: 26,146 files; largest 4,125,415 bytes. This exceeds the previously
  confirmed Cloudflare 20,000-file limit; local build success is not deployment.

## 2026-09-26 — Daily fixed-source review

- Beijing Saturday; no Monday reconciliation was due. The original dirty
  checkout was preserved; this dated isolated worktree began at origin/main
  and fast-forwarded the previous audit checkpoint. PR #28 is updated in place.
- Source PR #2: `31b95d3d6c3146beb19aef173054a547056f203e`.
  Previous audit: `77a387a5dbe083b6d0e0949d5663eaa88fdd6889`.
  Queue: 4,925 = 1,657 already-listed + 3,247 ready + 21 discovery-held.
- Processed 191 fixed-source changes: 80 new keys and 111 changed commits;
  reused 3,056 exact key-and-commit dispositions. All identities use full
  40-character commits. 190 manifests and same-commit patches returned HTTP 200
  and matched the frozen queue. The older Kaede0614 history-fictionologists
  repository identity returned 404; the recreated repository has a different
  discovery key and was assessed at its own available commit.
- Increment: 11 catalog-reviewed + 37 catalog-held + 55 duplicate/superseded
  + 48 source-conflict + 35 example/fixture/archive + 4 non-plugin-package
  + 1 unavailable. Zero new structural-rejected or catalog-excluded decisions.
  Duplicates/newer source snapshots do not re-certify or replace retained
  historical catalog snapshots.
- Complete ready-queue ledger: 3,247 = 177 catalog-reviewed + 519 catalog-held
  + 3 catalog-excluded + 1,129 duplicate/superseded + 859 source-conflict
  + 315 example/fixture/archive + 182 non-plugin-package + 61 unavailable
  + 2 structural-rejected. Pending: 0. The 21 discovery-held records are not
  additional pending records in this ready-queue ledger.
- Catalog: 2,565 = 1,243 reviewed + 1,318 held + 4 excluded. All 2,517 previous
  catalog records remain unchanged; 48 repository-level entries were added.
  Only reviewed entries enter the public plugin directory.
- Reviewed additions cover auto-memory, Chinese-language reminders, Git
  worktrees, adaptive context, an adversarial-review preset, token statistics,
  a developer persona, stream folding, desktop injection bridging, turn retries
  and repetition guards. Exact npm or documented Git identity, licenses,
  fixed manifests/patches, lifecycle metadata and versioned host declarations
  were inspected. Reviewed does not mean harmless: curl's credential-bearing
  argv, irreversible Git actions, cross-session memory, prompt overrides and
  a persistent global monkey-patch are recorded explicitly.
- Holds identify installation/build/companion gaps, missing host-version
  contracts, license scope, direct shell policy and raw HTTP authorization.
  A confirmation string is not authentication for permanent session deletion.
  A status-only KDocs panel remains held because its companion core has a
  different npm source commit. Game/model assets are not assumed to inherit
  the code license. The private desktop app and Tack startup composition are
  non-plugin packages; patch-only presets are not rejected for guessed JS 404s.
- Discovery [36196812476](https://github.com/coolbat/awesome-dsh-plugins/actions/runs/36196812476)
  is partial: 60 repositories, 82 bundle manifests, five incremental queries,
  one oversized GitHub response (ashfordeOU/aero-agent-skills). Valid results
  were retained; last successful watermark: `2026-09-25T12:49:07.775Z`.
  No exhaustive-discovery claim is made.
- Evidence: [September 26 fixed-source report](../reports/review/2026-09-26.json),
  fixed source/patch/license/registry metadata, bounded source hashes and manual
  dispositions. Truncated hashes describe captured samples only. No candidate
  package, lifecycle hook, test, installer, binary, browser, server, Python
  environment, MCP server or native helper was executed.
- Local verification, exact-head quality/preview, merge and production remain
  separate gates. The existing Cloudflare preview file-limit failure does not
  authorize export redesign, a hosting-plan change, bypass or production retry.
  Static review does not establish runtime safety or compatibility.

- Local gates passed under Node 22.23.1: `npm run check` (50 tests), complete
  ledger validation (3,247 records, 0 pending), bilingual README checks,
  `git diff --check` and production-origin build (5,142 static pages).
  The candidate JSON equals fixed PR #2 data semantically; catalog ids and
  repository identities are unique. Output: 25,716 files, largest 4,105,909
  bytes. The output exceeds the previously confirmed 20,000-file Cloudflare
  limit; a local build is not a preview or production deployment success.

## 2026-09-25 — Daily fixed-source review

- Beijing Friday; no Monday reconciliation was due. The original dirty
  checkout was preserved. A dated isolated worktree began at origin/main
  and fast-forwarded the previous audit checkpoint; PR #28 is updated in place.
- Source PR #2: `e20a2a9d2a89d99a3b02fab4d4e8bf81616588aa`.
  Previous audit: `fd1efaa227c4f57666aad28abd01a2815d67986a`.
  Queue: 4,844 = 1,656 already-listed + 3,167 ready + 21 discovery-held.
- Processed 241 fixed-source changes: 115 new keys and 126 changed commits;
  reused 2,926 exact key-and-commit dispositions. All source identities are
  full 40-character commits. 240 manifests and same-SHA patches returned
  HTTP 200 and matched the frozen identity. The yzbenyu-wq/dsh-pentest-maintained
  manifest returned 404 and is recorded as unavailable.
- Increment: 7 catalog-reviewed + 38 catalog-held + 139 duplicate/superseded
  + 24 source-conflict + 32 example/fixture/archive + 1 unavailable.
  Zero new non-plugin, structural-rejected or catalog-excluded decisions.
  A duplicate/newer-source decision does not re-certify a retained historical
  catalog snapshot or count multiple workspace manifests as separate repositories.
- Complete ready-queue ledger: 3,167 = 170 catalog-reviewed + 488 catalog-held
  + 3 catalog-excluded + 1,116 duplicate/superseded + 835 source-conflict
  + 314 example/fixture/archive + 179 non-plugin-package + 60 unavailable
  + 2 structural-rejected. Pending: 0. The 21 discovery-held candidates are
  outside this ready-queue ledger, not an additional pending review count.
- Catalog: 2,517 = 1,232 reviewed + 1,281 held + 4 excluded. All previous
  2,472 catalog snapshots remain unchanged; 45 unique repositories were added.
  Only reviewed records enter the public directory.
- Reviewed additions: midtalk, Git panels, reasoning-level settings, prompt
  switcher, Catppuccin themes, schedule tab and token usage ledger. Source/build
  mappings, hook metadata, host contracts, licenses and installation identity
  were inspected. Git installs do not imply npm artifact equivalence. The usage
  ledger's actual backfill-worker and shared protocol files are present; a
  guessed worker.js 404 is not evidence that the real worker is absent.
- Holds name concrete unresolved evidence: publication/companion mappings,
  versioned host contracts, license scope, raw HTTP authorization and expanded
  runtime policy. A PRTS theme excludes third-party image assets from MIT.
  The editor root LICENSE is custom SATA 2.1, not plain MIT. A hub's postinstall
  can install DSH/pnpm globally and invoke PowerShell, while prepare writes
  Git hooks. Header-only same-origin checks do not establish authenticated
  remote access. Loopback checks are described precisely, not certified.
- Discovery [36067640779](https://github.com/coolbat/awesome-dsh-plugins/actions/runs/36067640779)
  is partial: 60 repositories, 74 bundle manifests, five incremental queries,
  one oversized GitHub response (ultrametricai/productarena). Valid results
  were retained; last successful watermark: `2026-09-24T06:13:55.501Z`.
  No claim of exhaustive discovery is made.
- Evidence: [September 25 fixed-source report](../reports/review/2026-09-25.json),
  immutable source/patch/license/registry metadata, bounded source hashes and
  per-record manual decisions. No candidate package, hook, test, installer,
  binary, browser, server, Python environment, MCP server or native helper ran.
- Local validation, exact-head quality/preview, merge and production are
  separate gates. The existing Cloudflare preview file-limit failure does not
  authorize a plan change, export redesign, bypass or production retry. Static
  review does not establish runtime safety or compatibility.

- Local gates passed under Node 22.23.1: `npm run check` (48 tests), complete
  ledger validation (3,167 records, 0 pending), generated bilingual README
  checks, `git diff --check` and production-origin build (5,046 static pages).
  Candidate JSON equals the exact PR #2 source semantically; catalog ids and
  repository identities are unique. The output has 25,236 files; largest file
  is 4,062,460 bytes. This exceeds the previously confirmed Cloudflare limit
  of 20,000 files and is not evidence of a successful preview or deployment.

## 2026-09-24 — Daily fixed-source review

- Beijing Thursday; no Monday reconciliation was due. The original dirty
  checkout was preserved. This dated isolated worktree began at origin/main
  and fast-forwarded the previous audit checkpoint.
- Source PR #2: `886f14f714220f36696ccf0bfdd2e1aa5381d367`.
  Previous audit: `7c4f26ddc80252f11443676bf71c7e20afebc1db`.
  Queue: 4,729 = 1,657 already-listed + 3,052 ready + 20 discovery-held.
- Processed 220 fixed-source changes: 89 new keys and 131 changed commits;
  reused 2,832 exact key-and-commit dispositions. All 220 fixed manifests
  and same-SHA patch files returned HTTP 200 and matched the frozen identity.
- Increment: 7 catalog-reviewed + 37 catalog-held + 106 duplicate/superseded
  + 39 source-conflict + 25 example/fixture/archive + 6 non-plugin-package.
  Zero new unavailable, structural-rejected or catalog-excluded decisions.
  Updated sources classified as duplicates do not re-certify retained
  historical catalog snapshots.
- Complete ready-queue ledger: 3,052 = 166 catalog-reviewed + 461 catalog-held
  + 3 catalog-excluded + 1,049 duplicate/superseded + 821 source-conflict
  + 311 example/fixture/archive + 180 non-plugin-package + 59 unavailable
  + 2 structural-rejected. Pending: 0. Discovery-held candidates are outside
  this ready-queue ledger.
- Catalog: 2,472 = 1,225 reviewed + 1,243 held + 4 excluded. All previous
  2,428 catalog snapshots remain unchanged; 44 unique repositories added.
  Only reviewed records enter the public directory.
- Reviewed additions: process guard, web search, session colors, OpenCode
  Go pool, PTC/Cordis preset, prompt stash and token tracker. Documented Git
  build/install mappings can establish source identity when npm is absent;
  they do not prove npm artifact equivalence. Host connection/Typert usage,
  lifecycle scripts, credentials and filesystem capabilities were inspected.
- Held records identify concrete missing evidence: unversioned host contracts,
  unresolved public installation, missing or unpinned companion outputs,
  license scope, and HTTP authorization boundaries. SpecWave's patch module
  name differs from package.name; a CLI alias is not a loader alias. DeepBlend's
  companions use unpinned Git path dependencies. A2A explicitly configures
  noAuthentication and defaults to disabled/loopback; that is not verified
  authorization for an externally exposed deployment. Origin headers and local
  key encryption do not establish authenticated access to sensitive routes.
- Discovery [35927858178](https://github.com/coolbat/awesome-dsh-plugins/actions/runs/35927858178)
  retained valid results but is partial: 60 repositories, 76 bundle manifests,
  five incremental queries, two oversized GitHub responses (awesome-game-security
  and ExploitHunter.app). Last successful watermark:
  `2026-09-23T06:04:15.434Z`. No complete-internet-discovery claim is made.
- Evidence: [September 24 fixed-source report](../reports/review/2026-09-24.json),
  immutable manifest/patch/license/registry data, bounded source hashes and
  per-record manual decisions. No candidate package, hook, test, installer,
  binary, browser, server, Python environment, MCP server or native helper ran.
- Audit, local gates, exact-head quality/preview, merge and production are
  separate stages. PR #28 is updated in place. The previous Cloudflare preview
  hit its 20,000-file limit; this audit does not authorize bypassing it,
  changing hosting plans or redesigning the export. Static review does not
  establish runtime safety or compatibility.

- Local gates passed under Node 22.23.1: `npm run check` (46 tests), complete
  ledger validation (3,052 records, 0 pending), generated bilingual README
  checks, `git diff --check` and the production-origin build (4,956 static
  pages). Frozen candidate JSON equals the exact PR #2 source semantically.
  The output contains 24,786 files; largest is 4,033,950 bytes. This exceeds
  the previously confirmed Cloudflare 20,000-file limit; a successful local
  build is not a successful provider preview or production deployment.

## 2026-09-23 — Daily fixed-source review

- Beijing Wednesday; no full Monday reconciliation was due. The original
  dirty September 10 checkout was preserved. A dated isolated worktree
  began at origin/main and fast-forwarded the prior audit checkpoint.
- PR #2 source: `0d9a81f10c06b098012f53040d3fe53f4c2a2e6f`.
  Prior audit: `5acec9288a91c1e136f21d3cb86ec9d222aa64c9`.
  Queue: 4,642 = 1,659 already-listed + 2,963 ready + 20 discovery-held.
- Reviewed 209 fixed-source changes: 100 new keys and 109 changed commits;
  reused 2,754 exact key-and-commit dispositions. All source identities are
  full 40-character commits. 207 manifests and same-SHA patch files were
  retrieved; two fixed manifests returned 404 and were marked unavailable.
- Increment dispositions: 6 catalog-reviewed, 43 catalog-held, 64
  duplicate-or-superseded, 62 source-conflict, 32 example/fixture/archive
  and 2 unavailable. No new non-plugin, structural-rejected or
  catalog-excluded dispositions. Eight Web Relay release copies are archives,
  not independent plugins. New source versions of retained catalog entries
  classified as duplicates do not re-certify those historical snapshots.
- Full ledger: 2,963 = 161 catalog-reviewed + 433 catalog-held + 3
  catalog-excluded + 1,009 duplicate/superseded + 807 source-conflict +
  309 example/fixture/archive + 180 non-plugin + 59 unavailable + 2
  structural-rejected. Pending: 0. The ready-queue ledger is not the
  historical directory; discovery-held records are outside this ready queue.
- Catalog: 2,428 = 1,218 reviewed + 1,206 held + 4 excluded. All 2,379
  previous directory snapshots remain unchanged; 49 unique repositories
  were added. Only reviewed entries enter the public plugin directory.
- Reviewed additions: reparse escape guard, model proxy, remote explorer,
  system monitor, MCP panel and context trim. Their source/build mappings,
  versioned host declarations, licenses and installation identity were
  inspected. The system monitor uses a direct socket-loopback fence;
  Remote Explorer uses connection.fetch. Neither is a runtime security proof.
- Holds explicitly include raw HTTP/RPC authorization boundaries, missing
  exported or companion artifacts, absent/publication-mismatched install
  identities, missing license scope and unversioned compatibility. Python
  CodeAct documents shell-equivalent, non-sandboxed model execution and is
  held for operator risk acceptance; its UI-only profile patch does not
  itself enable the separate CodeAct preset. Test Account is a real bundle,
  not a fixture by repository name, and requests unrestricted file access.
- Stepwise Distill has an actual postinstall hook which extracts installed
  DSH host modules from app.asar; it was inspected, not executed. Path and
  README edge cases were handled manually: TaskFlow/gh-watch main entries
  without a leading dot exist; WX Preview has explicit multiline Git release
  and checkout installation instructions. Sampled large bundles remain
  bounded evidence, not full-code coverage.
- Discovery run
  [35791468625](https://github.com/coolbat/awesome-dsh-plugins/actions/runs/35791468625)
  retained valid results but was partial: 60 repositories observed, 58
  bundle manifests and two oversized GitHub responses for ExploitHunter.app
  and Deepseek-Harness-Desktop. Last-success watermark remains
  `2026-09-22T17:39:36.046Z`; this is not complete internet discovery.
- Evidence: [September 23 fixed-source report](../reports/review/2026-09-23.json),
  manifest/patch/license/registry records, source sample hashes and manual
  decisions. No candidate package, code, hook, test, installer, binary,
  browser, server, Python environment, MCP server or native helper ran.
- Audit, local validation, exact-head remote quality/preview, merge and
  production deployment are separate gates. PR #28 is updated in place.
  The prior preview failed at the provider's 20,000-file limit; there is
  no permission to bypass checks, change the hosting plan or redesign the
  export in this static-review change. No empty or duplicate PR is created.
  Static review does not establish runtime safety or compatibility.
- Local gates passed under Node 22.23.1: `npm run check` including all 44
  tests, complete-ledger validation (2,963 records, 0 pending), generated
  bilingual README checks, `git diff --check` and the production-origin
  build (4,868 static pages). The frozen candidate JSON is semantically
  identical to the exact PR #2 source. Output has 24,346 files; largest
  file is 4,004,820 bytes. This still exceeds the prior confirmed provider
  file-count limit; local build success is not preview or production success.

## 2026-09-20 — Daily fixed-source review

- Beijing Sunday; no full weekly reconciliation was due. Original user changes
  in the September 10 checkout were preserved. A clean dated worktree started
  from origin/main and fast-forwarded the prior verified review checkpoint.
- Source PR #2: `7c7ef584f9da0e18099763a56ad323d7acad7a5f`; prior audit:
  `aaf36f0cccb3d441dc53524cf61f21fc44a5db08`. Queue: 4,324 records =
  1,661 already-listed + 2,644 ready-for-review + 19 discovery-held.
- Reviewed 205 fixed-source changes: 103 new keys and 102 changed commits.
  Reused 2,439 exact key-and-commit decisions. Every source uses a full
  40-character SHA; candidate code and hooks were not executed.
- Increment dispositions: 15 catalog-reviewed, 38 catalog-held, 70
  duplicate-or-superseded, 42 source-conflict and 40 example/fixture/archive;
  zero new non-plugin, unavailable, structural-rejected or catalog-excluded.
- Full ledger: 2,644 = 149 catalog-reviewed + 348 catalog-held + 3
  catalog-excluded + 910 duplicate-or-superseded + 763 source-conflict +
  241 example/fixture/archive + 174 non-plugin + 54 unavailable + 2
  structural-rejected. Pending: 0.
- Catalog: 2,292 = 1,191 reviewed + 1,097 held + 4 excluded. The prior
  2,239 catalog snapshots are unchanged; 53 repository-unique records added.
- Manual evidence checks supersede heuristic suggestions: wildcard-only
  peers are not versioned compatibility; explicit fixed README/manifest
  host declarations can supplement missing peers. The full Team Link README
  supplies Git-source installation beyond the initial excerpt.
- Held findings include HTTP authorization boundaries for ZCode Import,
  Viewtune, Interviewer and Skill Links; Viewtune's small host entry spawns
  OS file-reveal processes and is not display-only. Jev's exact npm endpoint
  returned 404 despite publication claims and its source uses a workspace
  companion. Aggregate bundles do not prove all component source mappings.
- MUV Table and CentricMem preserve actual noncommercial license headings;
  CentricMem's adapter-only MIT license does not relicense its skill content.
  Project Navigation reserves original-code rights; Purge's MIT file and
  additional README termination terms remain an unresolved license conflict.
  The auto-update bundle retains its actual `install: bash install.sh` hook.
- Discovery run
  [35470530885](https://github.com/coolbat/awesome-dsh-plugins/actions/runs/35470530885)
  was partial: 60 repositories observed, 57 bundle manifests, one oversized
  GitHub response for `gmh5225/awesome-game-security`. Valid results were
  retained; success watermark remains `2026-09-19T16:32:33.054Z`.
  Discovery completeness is not claimed.
- Evidence: [September 20 report](../reports/review/2026-09-20.json),
  fixed manifests/patch hashes, registry identity, lifecycle declarations,
  source entrypoint hashes and supplemental license/source hashes.
- Required release gates remain full local checks/build, zero pending,
  unchanged source/head identities, GitHub quality SUCCESS and Cloudflare
  preview SUCCESS. Preview is not production. No merge is permitted while
  any required check is missing, failed or drifting.
- Local gates passed: `npm run check` (44 tests), complete-ledger validation
  (2,644 records, zero pending), generated README checks, diff whitespace
  checks and a production-origin build (4,596 static routes). Formatting
  preserves semantic equality to the frozen PR #2 queue.
- Build output contains 22,986 files (largest 3,902,446 bytes). This exceeds
  the documented [Pages Free plan file limit](https://developers.cloudflare.com/pages/platform/limits/#files)
  of 20,000, but project plan and detailed provider logs are not confirmed;
  this is a deployment-failure lead, not a proven cause or permission to
  change hosting plans. The prior review head's preview had failed.
- No candidate package, lifecycle hook, test, installer, binary, browser,
  server, Python environment, MCP server, helper or candidate process ran.
  Static review does not prove runtime safety or compatibility.

## 2026-09-19 — Daily fixed-source review

- Beijing Saturday; no Monday full reconciliation is due.
- PR #2 source: `f98ce488e3b1eda35835d40c5eefad19005aca81`.
  Queue: 4,222 = 1,662 already listed + 2,541 ready + 19 discovery-held.
- Relative to the last completed review at
  `52540ce951ccb3f9bdfa91df04ea752b340a6116`, 111 keys are new and 104
  have changed source revisions. All 215 received a static disposition:
  14 reviewed, 31 held, 64 duplicate/superseded, 56 source-conflict,
  29 example/fixture/archive, 20 non-plugin and 1 unavailable.
  No new catalog-excluded or structural-rejected records were added.
- Ledger: 2,541 records, **0 pending**. Dispositions: 139 catalog-reviewed,
  318 catalog-held, 3 catalog-excluded, 878 duplicate/superseded,
  740 source-conflict, 233 example/fixture/archive, 174 non-plugin,
  54 unavailable and 2 structural-rejected. This is the current ready-queue
  ledger, not the complete historical catalog.
- Catalog: **2,239 = 1,176 reviewed + 1,059 held + 4 excluded**.
  Added 45 repository-level entries; all 2,194 prior catalog entries remain
  unchanged. Only reviewed records enter the public directory and sitemap.
- Notable decisions: empty DSH APP component patches and the Balbes host
  deployment bundle are non-plugin records. The raw terminal and archive
  handlers lack an established request-authorization boundary in inspected
  code and remain held. Voice/character asset restrictions, monorepo-root
  install drift, unpublished versions, local-only distribution and missing
  host-version declarations are recorded as explicit holds.
- The secretary integration declares an actual `scripts.install` hook.
  Its hook and installer were read as source only; their fixture writes,
  profile-stat reads and module/profile mutations were not executed.
  The lifecycle validator now accepts the literal `install` value so the
  catalog does not mislabel this package as lifecycle `none`; a regression
  assertion preserves that evidence. No existing lifecycle values changed.
- Latest discovery run `35398194992` succeeded. Report observed
  `2026-09-18T21:43:56.161Z`: 60 repositories, 50 bundle manifests,
  0 query errors, `partial=false`. Earlier failed runs still exist; this
  bounded incremental query pass is not complete internet coverage.
- Evidence: [September 19 review](../reports/review/2026-09-19.json),
  fixed manifests/patch hashes, license and npm metadata, source snippets,
  explicit manual decisions and supplementary source-file hashes.
- Work is isolated on `codex/review-new-candidates-20260919`; the original
  dirty checkout is preserved. PR #28's previous Cloudflare preview failed.
  Current-head local checks, remote quality/preview, merge and production
  acceptance are separate gates and are not asserted by this review log.
- No candidate code, package, lifecycle hook, test, installer, native helper,
  browser, server, Python environment or MCP server was executed. Static
  review does not establish runtime safety or compatibility.

## 2026-09-18 — Daily review and September 16–17 backlog completion

- Beijing Friday; no Monday full reconciliation was scheduled.
- Source: PR #2 at `1bd39b98a7ac573ba3beb1f6f8192766e302865b`.
  Queue: 4,111 records = 1,662 already listed + 2,430 ready + 19 discovery-held.
- Since September 17: 96 new keys and 72 changed source revisions, 168
  fixed-source decisions: 18 catalog-reviewed, 38 catalog-held, 59 duplicate or
  superseded, 36 source-conflict, 15 example/fixture/archive, 2 non-plugin.
  No new catalog-excluded, unavailable or structural-rejected records today.
- The September 17 source backlog was finalized today: 174 decisions and 55
  catalog additions (14 reviewed, 41 held). The September 16 backlog had been
  completed in checkpoint `30ea9aeba65ed41056910058dff270d1442d02f4`:
  493 decisions with 52 reviewed, 106 held and 1 excluded catalog addition.
  Wave decision totals are not unique plugins: a key may have different SHAs
  across daily snapshots. Unchanged historical catalog records are preserved.
- Complete current ledger: 128 catalog-reviewed, 294 catalog-held,
  3 catalog-excluded, 850 duplicate/superseded, 718 source-conflict,
  225 example/fixture/archive, 157 non-plugin, 53 unavailable,
  2 structural-rejected; **0 pending**. The ledger covers the ready queue,
  not all historical catalog entries.
- Catalog: **2,194 = 1,162 reviewed + 1,028 held + 4 excluded**.
  Only reviewed records are published in the plugin directory.
- Latest discovery run `35281005105` succeeded; state-branch report observed
  `2026-09-17T22:14:43.341Z`, 60 repositories, 62 bundle manifests, 0 errors,
  `partial=false`. This is a bounded incremental pass, not complete coverage
  of the internet. Earlier failed runs are not erased by this recovery.
- Evidence: [September 17 backlog](../reports/review/2026-09-17.json) and
  [September 18 review](../reports/review/2026-09-18.json), including fixed
  manifests, patch hashes, licenses, installation identities, lifecycle
  declarations, capability notes and explicit dispositions. Supplemental
  source-file hashes are readings, not execution or whole-package audits.
- Notable holds include Apache/MIT declaration conflicts, additional
  noncommercial/artwork restrictions, unresolved native binary distribution,
  floating nested package mappings and absent host version declarations.
  Reviewed entries with approval-bypass, remote SSH, subprocess, personal-data
  or health/genome capabilities retain explicit risk notes, not safety claims.
- Original uncommitted September 10 and September 17 worktrees were preserved;
  changes are isolated in `codex/review-new-candidates-20260918` based on latest
  main with prior review-only checkpoints fast-forwarded.
- Local/remote validation, merge and production deployment are independent
  gates. This log records the review; it does not claim those later gates passed.
- Static review does **not** establish runtime safety or compatibility. No
  candidate code, lifecycle hook, test, installer, browser, server, Python
  environment, MCP server, native helper or third-party subprocess was executed.

## 2026-08-15 — Initial evidence set

- Discovery inputs:
  - GitHub `dsh-plugin` topic.
  - `awesome-dsh-plugin/awesome-dsh-plugin` at
    `058f81cd29923e5e00fd60c02dedc834d5c1bbb4`.
- DSH publishing contract:
  - `deepseek-ai/deepseek-harness` at
    `47f943859bef60e4160492346772ded9b24f765a`.
- Reviewed candidates: 34.
- Decisions: 28 reviewed, 5 held, 1 excluded.
- Execution boundary: read-only repository metadata and fixed-source files;
  no candidate package, hook, plugin, setup command, helper, browser, server,
  Python code, or test suite executed.

The initial set combines two focused samples: a topic-led capability sample and
a follow-up sample drawn from the broad Awesome DSH list. Stars were observed
during discovery but deliberately omitted from this catalog because they are
volatile and do not establish trust, compatibility, or installability.

## 2026-08-16 — Automated queue review batch 1

- Input: the fixed-source candidate queue maintained on
  `bot/catalog-discovery` and surfaced by PR #2.
- Scope: ten high-signal root-level bundles, selected after separating repeated
  archive/example/test manifests from distinct repositories.
- Decisions: 9 reviewed, 1 held.
- Held: `zuorn/Tydora` because the root package is a desktop application, the
  bundle loads local TypeScript source, `postinstall` runs `patch-package`, the
  package license is undeclared, and a separate install identity was not
  confirmed.
- Execution boundary: GitHub metadata and fixed-commit manifests, patches,
  repository trees, and source text only; no package, lifecycle hook, plugin,
  helper, browser, server, native dependency, or test suite was executed.

## 2026-08-16 — Automated queue review batch 2

- Input: PR #2 at candidate head
  `bfb31d901feabc4e79033ed2973e2096899f0825`.
- Scope: twenty distinct current bundles selected after separating archive
  versions, examples, fixtures, core mirrors, and duplicate manifests.
- Decisions: 19 reviewed, 1 held.
- Held: `abab996/dsh-autonomy` because its documented unscoped npm name
  resolves to another public repository even though local source installation
  is separately documented.
- Identity notes: Git-source evidence, rather than colliding npm names, is
  recorded for `2160039878-cyber/dsh-plugin-market` and
  `Aisland-SJL/dsh-usage`.
- Unpublished blocker: `apbigking-cell/dsh-plugin-square` became unavailable
  after discovery and could not be reproduced, so it was not added to the
  catalog or counted in the twenty fixed-source decisions.
- Execution boundary: fixed-commit manifests, patches, licenses, documentation,
  source text, repository metadata, and registry metadata only; no package,
  lifecycle hook, plugin, installer, remote binary, browser, server,
  subprocess, native helper, or test suite was executed.

## 2026-08-16 — Automated queue review batch 3

- Input: PR #2 at candidate head
  `0ebcdc0a64534b6a1ef66b30a00f50329afc567e`.
- Scope: twenty distinct current bundles selected after separating archive,
  example, test, and duplicate manifests from installable plugin candidates.
- Decisions: 16 reviewed, 4 held.
- Held: `DimitriLIAN/dsh-habits` because its README uses a placeholder owner
  in the installation target and the npm identity does not resolve.
- Held: `dkjsiogu/dsh-path-browser` because the fixed source has no README or
  author-documented public installation identity and the npm name does not
  resolve.
- Held: `DosterBool/dsh-shutup` because no public installation documentation
  or resolvable package target was found at the fixed commit.
- Held: `dshplugin-me/dsh-precedent` because its author states that the
  documented `v0.1.0` Git target is not tagged and will not currently resolve.
- Execution boundary: fixed-commit manifests, patches, licenses, documentation,
  source text, repository metadata, and registry metadata only; no package,
  lifecycle hook, plugin, installer, remote binary, browser, server,
  subprocess, native helper, file operation, model request, or test suite was
  executed.

## 2026-08-20 — Daily fixed-source review

- Input: PR #2 candidate head
  `cd1778b0fd84f911c35990c57b35134306f73848`, generated at
  `2026-08-19T19:43:44.594Z`.
- Queue: 800 structural leads: 239 already listed, 5 discovery-held, and 556
  ready for review. Every ready record used a full 40-character commit.
- Increment: 189 records required new evidence: 168 new keys and 21 keys whose
  fixed commit changed. The other 367 records reused only exact key-and-commit
  history.
- Decisions for the 189-record increment: 51 catalog-reviewed, 37
  catalog-held, 50 duplicate or superseded, 17 example/fixture/template, 32
  source conflicts, and 2 unavailable. No records remain pending.
- Catalog after review: 518 repository-unique records: 401 reviewed, 116 held,
  and 1 excluded.
- Evidence boundary: fixed manifests, same-commit patches, license and README
  files, repository metadata, npm version metadata, lifecycle declarations,
  DSH peer ranges, and capability/risk signals were read statically. No
  candidate package, hook, plugin, candidate test, installer, binary, browser,
  server, Python environment, MCP server, native helper, or candidate process
  was installed or executed.
- Verification: `npm run check`, completion-mode ledger validation, generated
  bilingual README checks, and
  `NEXT_PUBLIC_SITE_URL=https://dshplugin.net npm run build` passed; 37 tests
  and 1,048 static pages completed.
- Limitation: static review does not prove runtime safety, runtime compatibility,
  or complete discovery coverage.

## 2026-08-21 — Daily fixed-source review

- Input: PR #2 candidate head
  `84c847ffc43128a269ea6b51c4ef6a55bb41e253`, generated at
  `2026-08-20T19:49:11.941Z`.
- Queue: 928 structural leads: 489 already listed, 5 discovery-held, and 434
  ready for review. Every ready record used a full 40-character commit.
- Increment: 164 records required new evidence: 128 new keys and 36 keys whose
  fixed commit changed. The other 270 records reused only exact key-and-commit
  history.
- Decisions for the 164-record increment: 50 catalog-reviewed, 38
  catalog-held, 39 duplicate or superseded, 9 example/fixture/template, 4
  non-plugin packages, 22 source conflicts, and 2 unavailable. No records
  remain pending.
- Catalog after review: 606 repository-unique records: 451 reviewed, 154 held,
  and 1 excluded.
- Discovery health: the latest run was partial with 60 repositories observed,
  33 bundle manifests found, and two oversized GitHub responses; valid results
  were retained, but discovery completeness is not claimed and the success
  watermark remains `2026-08-20T14:03:04.378Z`.
- Evidence boundary: fixed manifests, same-commit patches, license and README
  files, repository metadata, npm version metadata, lifecycle declarations,
  DSH peer ranges, and capability/risk signals were read statically. No
  candidate package, hook, plugin, candidate test, installer, binary, browser,
  server, Python environment, MCP server, native helper, or candidate process
  was installed or executed.
- Verification: `npm run check`, completion-mode ledger validation, generated
  bilingual README checks, and
  `NEXT_PUBLIC_SITE_URL=https://dshplugin.net npm run build` passed; 37 tests
  and 1,224 static pages completed.
- Limitation: static review does not prove runtime safety, runtime compatibility,
  or complete discovery coverage.

## 2026-08-22 — Daily fixed-source review

- Input: PR #2 candidate head
  `2538885f6665b3e43f29d28984b83c955f44f091`, generated at
  `2026-08-21T19:41:30.037Z`.
- Queue: 1,057 structural leads: 576 already listed, 5 discovery-held, and 476
  ready for review. Every ready record used a full 40-character commit.
- Increment: 141 records required new evidence: 129 new keys and 12 keys whose
  fixed commit changed. The other 335 records reused only exact key-and-commit
  history.
- Decisions for the 141-record increment: 49 catalog-reviewed, 33
  catalog-held, 12 duplicate or superseded, 8 example/fixture/template, 7
  non-plugin packages, and 32 source conflicts. No records remain pending.
- Catalog after review: 688 repository-unique records: 500 reviewed, 187 held,
  and 1 excluded.
- Discovery health: the discovery state records a successful run at
  `2026-08-21T19:41:30.037Z`; the queue contains 1,057 retained structural
  leads. This timestamp does not prove that every relevant GitHub result was
  returned.
- Evidence boundary: fixed manifests, same-commit patches, license and README
  files, repository metadata, exact npm version metadata, lifecycle
  declarations, DSH peer ranges, and capability/risk signals were read
  statically. No candidate package, hook, plugin, candidate test, installer,
  binary, browser, server, Python environment, MCP server, native helper, or
  candidate process was installed or executed.
- Verification: `npm run check`, completion-mode ledger validation, generated
  bilingual README checks, `git diff --check`, and
  `NEXT_PUBLIC_SITE_URL=https://dshplugin.net npm run build` passed; 37 tests
  and 1,388 static pages completed.
- Limitation: static review does not prove runtime safety, runtime compatibility,
  or complete discovery coverage.

## 2026-08-24 — Daily fixed-source review

- Input: PR #2 candidate head
  `256b86dbd50c892ce5c26c3216fb80d36ededfb8`, generated at
  `2026-08-23T19:40:13.388Z`.
- Queue: 1,307 structural leads: 657 already listed, 6 discovery-held, and 644
  ready for review. Every ready record used a full 40-character commit.
- Increment: 301 records required new evidence: 249 new keys and 52 keys whose
  fixed commit changed. The other 343 records matched exact key-and-commit
  history.
- Decisions for the 301-record increment: 81 catalog-reviewed, 66
  catalog-held, 51 duplicate or superseded, 20 example/fixture/reference or
  archive records, 13 non-plugin packages, 59 source conflicts, and 11
  unavailable records. No records remain pending.
- Catalog after review: 835 repository-unique records: 581 reviewed, 253 held,
  and 1 excluded.
- Discovery health: the latest scheduled run succeeded with 60 repositories
  observed, 55 bundle manifests found, 0 query errors, and `partial=false`.
  The queue contains 1,307 retained structural leads; neither the run result
  nor the watermark proves complete GitHub discovery coverage.
- Evidence boundary: fixed manifests, same-commit patches, repository and
  package licenses, exact npm version metadata or documented Git installation
  identity, lifecycle declarations, DSH peer ranges, and capability/risk
  signals were read statically. Eleven missing manifests were confirmed with a
  second GitHub Contents API read at the frozen commit. No candidate package,
  hook, plugin, candidate test, installer, binary, browser, server, Python
  environment, MCP server, native helper, or candidate process was installed
  or executed.
- Verification: `npm run check`, completion-mode ledger validation, generated
  bilingual README checks, `git diff --check`, and
  `NEXT_PUBLIC_SITE_URL=https://dshplugin.net npm run build` passed; 37 tests
  and 1,682 static pages completed.
- Limitation: static review does not prove runtime safety, runtime compatibility,
  or complete discovery coverage.

### Weekly reconciliation

- Candidate state reconciles to 1,307 records: 644 ready for review, 657
  already listed, and 6 discovery-held. The frozen review snapshot and ledger
  both contain the same 644 keys from PR #2 head `256b86d`.
- Ledger dispositions reconcile to 644 records: 81 catalog-reviewed, 66
  catalog-held, 214 duplicate or superseded, 66 example/fixture/reference or
  archive, 48 non-plugin packages, 149 source conflicts, and 20 unavailable.
- Catalog state reconciles to 835 unique IDs and repositories: 581 reviewed,
  253 held, and 1 excluded. No duplicate candidate keys, duplicate catalog
  IDs or repositories, missing ledger rows, catalog mappings, or non-40-byte
  source commits remain.
- `README.md` and `README.zh-CN.md` were regenerated from the catalog and have
  no generation drift. At reconciliation start, the only open remote PR was
  candidate queue PR #2; its head matched the frozen source commit and its
  Cloudflare branch preview was successful.
- Discovery's latest scheduled run succeeded, but earlier scheduled attempts
  included intermittent failures followed by successful refreshes. Valid
  retained results were preserved; discovery completeness is not claimed.
- The incomplete local Sunday evidence draft was superseded by Monday's newer
  PR #2 snapshot before any commit or PR was published. No repository repair
  or manual method decision remained after the static dispositions above.

## 2026-08-25 — Daily fixed-source review

- Input: PR #2 candidate head
  `43989a53f12f274c4e03f8a496c5e2f4b051131e`, generated at
  `2026-08-24T19:48:06.501Z`.
- Queue: 1,457 structural leads: 803 already listed, 8 discovery-held, and 646
  ready for review. Every ready record used a full 40-character commit.
- Increment: 154 records required new evidence: 149 new keys and 5 keys whose
  fixed commit changed. The other 492 records matched exact key-and-commit
  history.
- Decisions for the 154-record increment: 49 catalog-reviewed, 32
  catalog-held, 26 duplicate or superseded, 3 example/fixture records, 1
  non-plugin package, 42 source conflicts, and 1 unavailable record. No
  records remain pending.
- Catalog after review: 916 repository-unique records: 630 reviewed, 285 held,
  and 1 excluded.
- Discovery health: the latest scheduled run was partial with 60 repositories
  observed, 29 bundle manifests found, and 2 oversized GitHub repository
  responses. Valid queue updates were retained, but the success watermark
  remains `2026-08-24T14:05:47.151Z` and discovery completeness is not claimed.
- Evidence boundary: fixed manifests, same-commit patches, repository and
  package licenses, exact npm version metadata or documented Git installation
  identity, lifecycle declarations, DSH peer ranges, and capability/risk
  signals were read statically. The unavailable commit was independently
  confirmed as absent through the GitHub Contents API. No candidate package,
  hook, plugin, candidate test, installer, binary, browser, server, Python
  environment, MCP server, native helper, or candidate process was installed
  or executed.
- Verification: `npm run check`, completion-mode ledger validation, generated
  bilingual README checks, `git diff --check`, and
  `NEXT_PUBLIC_SITE_URL=https://dshplugin.net npm run build` passed; 43 tests
  and 1,844 static pages completed.
- Limitation: static review does not prove runtime safety, runtime compatibility,
  or complete discovery coverage.

## 2026-08-26 — Daily fixed-source review

- Input: PR #2 candidate head
  `bc4b0b7ff350ca60ce8febad2bfd1da87829b277`, generated at
  `2026-08-25T19:48:52.578Z`.
- Queue: 1,583 structural leads: 883 already listed, 8 discovery-held, and 692
  ready for review. Every ready record used a full 40-character commit.
- Increment: 156 records required new evidence: 127 new keys and 29 keys whose
  fixed commit changed. The other 536 records matched exact key-and-commit
  history.
- Decisions for the 156-record increment: 30 catalog-reviewed, 36
  catalog-held, 22 duplicate or superseded, 16 example/fixture/template or
  experimental records, 50 source conflicts, and 2 unavailable records. No
  records remain pending.
- Catalog after review: 982 repository-unique records: 660 reviewed, 321 held,
  and 1 excluded.
- Discovery health: the latest scheduled run completed with 60 repositories
  observed, 65 bundle manifests found, no query errors, and no partial-result
  watermark. Discovery coverage still is not claimed to be exhaustive.
- Evidence boundary: fixed manifests, same-commit patches, repository and
  package licenses, exact npm version metadata or documented Git installation
  identity, lifecycle declarations, DSH peer ranges, and capability/risk
  signals were read statically. Both unavailable manifests were independently
  confirmed absent through the GitHub Contents API. No candidate package,
  hook, plugin, candidate test, installer, binary, browser, server, Python
  environment, MCP server, native helper, or candidate process was installed
  or executed.
- Verification: `npm run check`, completion-mode ledger validation, generated
  bilingual README checks, `git diff --check`, and
  `NEXT_PUBLIC_SITE_URL=https://dshplugin.net npm run build` passed; 43 tests
  and 1,976 static pages completed.
- Limitation: static review does not prove runtime safety, runtime compatibility,
  or complete discovery coverage.

## 2026-08-27 — Daily fixed-source review

- Input: PR #2 candidate head
  `dc1496bb964014550b4196bf5a63df2a020e324e`, generated at
  `2026-08-26T22:17:49.667Z`.
- Queue: 1,735 structural leads: 949 already listed, 8 discovery-held, and 778
  ready for review. Every ready record used a full 40-character commit.
- Increment: 195 records required new evidence: 152 new keys and 43 keys whose
  fixed commit changed. The other 583 records matched exact key-and-commit
  history.
- Decisions for the 195-record increment: 35 catalog-reviewed, 32
  catalog-held, 47 duplicate or superseded, 9 example/fixture/template
  records, 4 non-plugin host packages, 37 source conflicts, and 31 unavailable
  records. No records remain pending.
- Catalog after review: 1,049 repository-unique records: 695 reviewed, 353
  held, and 1 excluded.
- Discovery health: the latest scheduled run completed with 60 repositories
  observed, 32 bundle manifests found, no query errors, and no partial-result
  watermark. Two earlier runs were partial with one query error each and did
  not advance the success watermark. Discovery coverage is not claimed to be
  exhaustive.
- Evidence boundary: fixed manifests, same-commit patches, repository and
  package licenses, exact npm version metadata or documented Git installation
  identity, lifecycle declarations, DSH peer ranges, and capability/risk
  signals were read statically. All 31 unavailable manifests were independently
  confirmed absent through the GitHub Contents API. No candidate package,
  hook, plugin, candidate test, installer, binary, browser, server, Python
  environment, MCP server, native helper, or candidate process was installed
  or executed.
- Verification: `npm run check`, completion-mode ledger validation, generated
  bilingual README checks, `git diff --check`, and
  `NEXT_PUBLIC_SITE_URL=https://dshplugin.net npm run build` passed; 43 tests
  and 2,110 static pages completed.
- Limitation: static review does not prove runtime safety, runtime compatibility,
  or complete discovery coverage.

## 2026-08-28 — Daily fixed-source review

- Input: PR #2 candidate head
  `e06e29cbeae6d1a5f5ba2944256f5a2a65180e6e`, generated at
  `2026-08-27T22:59:06.605Z`.
- Queue: 1,807 structural leads: 1,017 already listed, 8 discovery-held, and
  782 ready for review. Every ready record used a full 40-character commit.
- Increment: 92 records required new evidence: 72 new keys and 20 keys whose
  fixed commit changed. The other 690 records matched exact key-and-commit
  history.
- Decisions for the 92-record increment: 14 catalog-reviewed, 16
  catalog-held, 38 duplicate or superseded, 2 example/fixture records, 1
  non-plugin package, and 21 source conflicts. No records remain pending.
- Catalog after review: 1,079 repository-unique records: 709 reviewed, 369
  held, and 1 excluded.
- Discovery health: the latest scheduled run was partial with 60 repositories
  observed, 28 bundle manifests found, and one oversized GitHub repository
  response. Valid queue updates were retained, but the success watermark
  remains `2026-08-26T22:17:49.667Z` and discovery completeness is not claimed.
- Evidence boundary: fixed manifests, same-commit patches, repository and
  package licenses, exact npm version metadata or documented Git installation
  identity, lifecycle declarations, DSH peer ranges, and capability/risk
  signals were read statically. No candidate package, hook, plugin, candidate
  test, installer, binary, browser, server, Python environment, MCP server,
  native helper, or candidate process was installed or executed.
- Verification: `npm run check`, completion-mode ledger validation, generated
  bilingual README checks, `git diff --check`, and
  `NEXT_PUBLIC_SITE_URL=https://dshplugin.net npm run build` passed; 43 tests
  and 2,170 static pages completed.
- Limitation: static review does not prove runtime safety, runtime compatibility,
  or complete discovery coverage.

## 2026-08-29 — Daily fixed-source review

- Input: PR #2 candidate head
  `4179a3569b270bcc84f85a0016bc278cc0b4bcd4`, generated at
  `2026-08-28T23:04:43.462Z`.
- Queue: 1,884 structural leads: 1,047 already listed, 8 discovery-held, and
  829 ready for review. Every ready record used a full 40-character commit.
- Increment: 78 records required new evidence: 77 new keys and 1 key whose
  fixed commit changed. The other 751 records matched exact key-and-commit
  history.
- Decisions for the 78-record increment: 16 catalog-reviewed, 14
  catalog-held, 28 duplicate or superseded, 5 example/fixture/template
  records, and 15 source conflicts. No records remain pending.
- Catalog after review: 1,109 repository-unique records: 725 reviewed, 383
  held, and 1 excluded.
- Discovery health: the latest scheduled run completed with 60 repositories
  observed, 59 bundle manifests found, no query errors, and no partial-result
  watermark. Discovery coverage still is not claimed to be exhaustive.
- Evidence boundary: fixed manifests, same-commit patches, repository and
  package licenses, exact npm version metadata or documented Git installation
  identity, lifecycle declarations, DSH peer ranges, and capability/risk
  signals were read statically. No candidate package, hook, plugin, candidate
  test, installer, binary, browser, server, Python environment, MCP server,
  native helper, or candidate process was installed or executed.
- Verification: `npm run check`, completion-mode ledger validation, generated
  bilingual README checks, `git diff --check`, and
  `NEXT_PUBLIC_SITE_URL=https://dshplugin.net npm run build` passed; 43 tests
  and 2,230 static pages completed.
- Limitation: static review does not prove runtime safety, runtime compatibility,
  or complete discovery coverage.

## 2026-08-30 — Daily fixed-source review

- Input: PR #2 candidate head
  `740696c53d95899910240917c7b58514392cb429`, generated at
  `2026-08-29T21:47:58.267Z`.
- Queue: 1,976 structural leads: 1,078 already listed, 8 discovery-held, and
  890 ready for review. Every ready record used a full 40-character commit.
- Increment: 113 records required new evidence: 91 new keys and 22 keys whose
  fixed commit changed. The other 777 records matched exact key-and-commit
  history.
- Decisions for the 113-record increment: 20 catalog-reviewed, 30
  catalog-held, 19 duplicate or superseded, 8 example/fixture/template
  records, 6 non-plugin packages, and 30 source conflicts. No records remain
  pending.
- Catalog after review: 1,159 repository-unique records: 745 reviewed, 413
  held, and 1 excluded.
- Discovery health: the latest scheduled run completed with 60 repositories
  observed, 55 bundle manifests found, no query errors, and no partial-result
  watermark. Discovery coverage still is not claimed to be exhaustive.
- Evidence boundary: fixed manifests, same-commit patches, repository and
  package licenses, exact npm version metadata or documented Git installation
  identity, lifecycle declarations, DSH peer ranges, and capability/risk
  signals were read statically. No candidate package, hook, plugin, candidate
  test, installer, binary, browser, server, Python environment, MCP server,
  native helper, or candidate process was installed or executed.
- Verification: `npm run check`, completion-mode ledger validation, generated
  bilingual README checks, `git diff --check`, and
  `NEXT_PUBLIC_SITE_URL=https://dshplugin.net npm run build` passed; 43 tests
  and 2,330 static pages completed.
- Limitation: static review does not prove runtime safety, runtime compatibility,
  or complete discovery coverage.

## 2026-08-31 — Daily fixed-source review and weekly reconciliation

- Input: PR #2 candidate head
  `256bbff0079bbee1acb1ac0c1d35ad8c63646255`, generated at
  `2026-08-30T21:55:06.289Z`.
- Queue: 2,145 structural leads: 1,126 already listed, 8 discovery-held, and
  1,011 ready for review. Every ready record used a full 40-character commit.
- Increment: 243 records required new evidence: 121 new keys and 122 keys whose
  fixed commit changed. The other 768 records matched exact key-and-commit
  history.
- Decisions for the 243-record increment: 40 catalog-reviewed, 48
  catalog-held, 73 duplicate or superseded, 41 example/fixture/template
  records, 10 non-plugin packages, and 31 source conflicts. No records remain
  pending.
- Catalog after review: 1,247 repository-unique records: 785 reviewed, 461
  held, and 1 excluded.
- Discovery health: the latest scheduled run observed 60 repositories and 32
  bundle manifests but retained a partial-result watermark after one GitHub
  response exceeded the 5 MB limit. Valid results were retained; discovery is
  not claimed to be complete.
- Weekly reconciliation: PR #2, the frozen snapshot, ledger, catalog, generated
  bilingual READMEs, and the sole open pull request were compared. Candidate,
  disposition, and catalog totals reconcile; duplicate keys, duplicate catalog
  ids or repositories, missing ledger records, catalog mapping failures,
  non-40-character commits, and generated README drift were all absent.
- Evidence boundary: fixed manifests, same-commit patches, repository and
  package licenses, exact npm version metadata or documented Git installation
  identity, lifecycle declarations, DSH peer ranges, and capability/risk
  signals were read statically. No candidate package, hook, plugin, candidate
  test, installer, binary, browser, server, Python environment, MCP server,
  native helper, or candidate process was installed or executed.
- Verification: `npm run check`, completion-mode ledger validation, generated
  bilingual README checks, `git diff --check`, and
  `NEXT_PUBLIC_SITE_URL=https://dshplugin.net npm run build` passed; 43 tests
  and 2,506 static pages completed.
- Limitation: static review does not prove runtime safety, runtime compatibility,
  or complete discovery coverage.

## 2026-09-01 — Daily fixed-source review

- Input: PR #2 candidate head
  `8b3ab26daab0cb37e37661cd07c1fe5ae85306ba`, generated at
  `2026-08-31T23:14:18.101Z`.
- Queue: 2,233 structural leads: 1,214 already listed, 8 discovery-held, and
  1,011 ready for review. Every ready record used a full 40-character commit.
- Increment: 136 records required new evidence: 88 new keys and 48 keys whose
  fixed commit changed. The other 875 records matched exact key-and-commit
  history.
- Decisions for the 136-record increment: 24 catalog-reviewed, 19
  catalog-held, 41 duplicate or superseded, 3 example/fixture/template
  records, 3 non-plugin packages, and 46 source conflicts. No records remain
  pending.
- Catalog after review: 1,290 repository-unique records: 809 reviewed, 480
  held, and 1 excluded.
- Discovery health: the latest scheduled run observed 60 repositories and 46
  bundle manifests but retained a partial-result watermark after one GitHub
  response exceeded the 5 MB limit. Valid results were retained; discovery is
  not claimed to be complete.
- Evidence boundary: fixed manifests, same-commit patches, repository and
  package licenses, exact npm version metadata or documented Git installation
  identity, lifecycle declarations, DSH peer ranges, and capability/risk
  signals were read statically. No candidate package, hook, plugin, candidate
  test, installer, binary, browser, server, Python environment, MCP server,
  native helper, or candidate process was installed or executed.
- Verification: `npm run check`, completion-mode ledger validation, generated
  bilingual README checks, `git diff --check`, and
  `NEXT_PUBLIC_SITE_URL=https://dshplugin.net npm run build` passed; 43 tests
  and 2,592 static pages completed.
- Limitation: static review does not prove runtime safety, runtime compatibility,
  or complete discovery coverage.

## 2026-09-03 — Daily fixed-source review

- Input: PR #2 candidate head
  `ae0a166ea5612af3b74fac46c3f244dfaa00c093`, generated at
  `2026-09-02T21:52:26.512Z`.
- Queue: 2,517 structural leads: 1,256 already listed, 13 discovery-held, and
  1,248 ready for review. Every ready record used a full 40-character commit.
- Increment: 341 records required new evidence: 280 new keys and 61 keys whose
  fixed commit changed. The other 907 records matched exact key-and-commit
  history.
- Decisions for the 341-record increment: 56 catalog-reviewed, 50
  catalog-held, 72 duplicate or superseded, 43 example/fixture/template or
  benchmark records, 15 non-plugin packages, 104 source conflicts, and 1
  unavailable record. No records remain pending.
- Catalog after review: 1,396 repository-unique records: 865 reviewed, 530
  held, and 1 excluded.
- Discovery health: the latest scheduled run observed 60 repositories and 40
  bundle manifests but retained a partial-result watermark after one fetch
  failed. Valid results were retained; discovery is not claimed to be complete.
- Evidence boundary: fixed manifests, same-commit patches, repository and
  package licenses, exact npm version metadata or documented Git installation
  identity, lifecycle declarations, DSH peer ranges, and capability/risk
  signals were read statically. No candidate package, hook, plugin, candidate
  test, installer, binary, browser, server, Python environment, MCP server,
  native helper, or candidate process was installed or executed.
- Verification: `npm run check`, completion-mode ledger validation, generated
  bilingual README checks, `git diff --check`, and
  `NEXT_PUBLIC_SITE_URL=https://dshplugin.net npm run build` passed; 43 tests
  and 2,804 static pages completed.
- Limitation: static review does not prove runtime safety, runtime compatibility,
  or complete discovery coverage.

## 2026-09-04 — Daily fixed-source review

- Input: PR #2 candidate head
  `166ad7bedfe662ee94c5e1769eabd8cd54ef86ae`, generated at
  `2026-09-03T21:44:40.372Z`.
- Queue: 2,633 structural leads: 1,362 already listed, 13 discovery-held, and
  1,258 ready for review. Every ready record used a full 40-character commit.
- Increment: 167 records required new evidence: 116 new keys and 51 keys whose
  fixed commit changed. The other 1,091 records matched exact key-and-commit
  history.
- Decisions for the 167-record increment: 34 catalog-reviewed, 24
  catalog-held, 51 duplicate or superseded, 11 example/fixture/template,
  experiment, or rollback records, 10 non-plugin packages, and 37 source
  conflicts. No records remain pending.
- Catalog after review: 1,454 repository-unique records: 899 reviewed, 554
  held, and 1 excluded.
- Discovery health: the latest incremental run observed 60 repositories and 56
  bundle manifests with zero query errors and no partial-result watermark.
- Evidence boundary: fixed manifests, same-commit patches, repository and
  package licenses, exact npm version metadata or documented Git installation
  identity, lifecycle declarations, DSH peer ranges, and capability/risk
  signals were read statically. No candidate package, hook, plugin, candidate
  test, installer, binary, browser, server, Python environment, MCP server,
  native helper, or candidate process was installed or executed.
- Verification: `npm run check`, completion-mode ledger validation, generated
  bilingual README checks, `git diff --check`, and
  `NEXT_PUBLIC_SITE_URL=https://dshplugin.net npm run build` passed; 43 tests
  and 2,920 static pages completed.
- Limitation: static review does not prove runtime safety, runtime compatibility,
  or complete discovery coverage.

## 2026-09-05 — Daily fixed-source review

- Input: PR #2 candidate head
  `354a73b300a29c0a9ec1c8097e9392ced6ae16a9`, generated at
  `2026-09-04T21:33:18.095Z`.
- Queue: 2,773 structural leads: 1,418 already listed, 14 discovery-held, and
  1,341 ready for review. Every ready record used a full 40-character commit.
- Increment: 221 records required new evidence: 141 new keys and 80 keys whose
  fixed commit changed. The other 1,120 records matched exact key-and-commit
  history.
- Decisions for the 221-record increment: 31 catalog-reviewed, 30
  catalog-held, 86 duplicate or superseded, 11 example/fixture/template
  records, 21 non-plugin packages, and 42 source conflicts. No records remain
  pending.
- Catalog after review: 1,515 repository-unique records: 930 reviewed, 584
  held, and 1 excluded.
- Discovery health: the latest incremental run observed 60 repositories and 48
  bundle manifests with zero query errors and no partial-result watermark.
- Evidence boundary: fixed manifests, same-commit patches, repository and
  package licenses, exact npm version metadata or documented Git installation
  identity, lifecycle declarations, DSH peer ranges, and capability/risk
  signals were read statically. No candidate package, hook, plugin, candidate
  test, installer, binary, browser, server, Python environment, MCP server,
  native helper, or candidate process was installed or executed.
- Verification: `npm run check`, completion-mode ledger validation, generated
  bilingual README checks, `git diff --check`, and
  `NEXT_PUBLIC_SITE_URL=https://dshplugin.net npm run build` passed; 43 tests
  and 3,042 static pages completed.
- Limitation: static review does not prove runtime safety, runtime compatibility,
  or complete discovery coverage.

## 2026-09-06 — Daily fixed-source review

- Input: PR #2 candidate head
  `8a282835c20d452a1b755a78381346539f667c60`, generated at
  `2026-09-05T21:19:41.102Z`.
- Queue: 2,882 structural leads: 1,477 already listed, 16 discovery-held, and
  1,389 ready for review. Every ready record used a full 40-character commit.
- Increment: 146 records required new evidence: 109 new keys and 37 keys whose
  fixed commit changed. The other 1,243 records matched exact key-and-commit
  history.
- Decisions for the 146-record increment: 25 catalog-reviewed, 25
  catalog-held, 30 duplicate or superseded, 20 example/fixture/template,
  scaffold, experiment, or benchmark records, and 46 source conflicts. No
  records remain pending.
- Catalog after review: 1,565 repository-unique records: 955 reviewed, 609
  held, and 1 excluded.
- Discovery health: the latest incremental run observed 60 repositories and 51
  bundle manifests with zero query errors and no partial-result watermark.
- Evidence boundary: fixed manifests, same-commit patches, repository and
  package licenses, exact npm version metadata or documented Git installation
  identity, lifecycle declarations, DSH peer ranges, and capability/risk
  signals were read statically. No candidate package, hook, plugin, candidate
  test, installer, binary, browser, server, Python environment, MCP server,
  native helper, or candidate process was installed or executed.
- Verification: `npm run check`, completion-mode ledger validation, generated
  bilingual README checks, `git diff --check`, and
  `NEXT_PUBLIC_SITE_URL=https://dshplugin.net npm run build` passed; 43 tests
  and 3,142 static pages completed.
- Limitation: static review does not prove runtime safety, runtime compatibility,
  or complete discovery coverage.

## 2026-09-07 — Daily fixed-source review and weekly reconciliation

- Input: PR #2 candidate head
  `b4a95883b333b8a83f6d8f0824a025d5c66acf44`, generated at
  `2026-09-06T21:25:40.063Z`.
- Queue: 3,007 structural leads: 1,525 already listed, 16 discovery-held, and
  1,466 ready for review. Every ready record used a full 40-character commit.
- Increment: 243 records required new evidence: 126 new keys and 117 keys whose
  fixed commit changed. The other 1,223 records matched exact key-and-commit
  history.
- Decisions for the 243-record increment: 25 catalog-reviewed, 31
  catalog-held, 76 duplicate or superseded, 22 example/fixture/template,
  test-plugin, or benchmark records, 17 non-plugin packages, 71 source
  conflicts, and 1 unavailable record. No records remain pending.
- Catalog after review: 1,621 repository-unique records: 980 reviewed, 640
  held, and 1 excluded.
- Discovery health: the latest incremental attempt observed 60 repositories
  and 64 bundle manifests but retained a partial-result watermark after one
  oversized response from `gmh5225/awesome-game-security`. The last complete
  success was `2026-09-06T16:19:51.866Z`; valid queue results were retained,
  but discovery is not claimed to be complete.
- Weekly reconciliation: `origin/main`, PR #2, the frozen snapshot, ledger,
  catalog, generated bilingual READMEs, and all open pull requests were
  compared. Candidate, disposition, and catalog totals reconcile; duplicate
  keys, duplicate catalog ids or repositories, missing ledger records, catalog
  mapping failures, non-40-character commits, and generated README drift were
  absent after classifying a `deploy/testplugin` package as a test fixture. PR
  #20 is an unrelated dirty external proposal and was left untouched.
- Evidence boundary: fixed manifests, same-commit patches, repository and
  package licenses, exact npm version metadata or documented Git installation
  identity, lifecycle declarations, DSH peer ranges, and capability/risk
  signals were read statically. No candidate package, hook, plugin, candidate
  test, installer, binary, browser, server, Python environment, MCP server,
  native helper, or candidate process was installed or executed.
- Verification: `npm run check`, completion-mode ledger validation, generated
  bilingual README checks, `git diff --check`, and
  `NEXT_PUBLIC_SITE_URL=https://dshplugin.net npm run build` passed; 43 tests
  and 3,254 static pages completed.
- Limitation: static review does not prove runtime safety, runtime compatibility,
  or complete discovery coverage.

## 2026-09-08 — Daily fixed-source review

- Input: PR #2 candidate head
  `5fa973997b42d4f0fb81d18a895549d667c8b281`, generated at
  `2026-09-07T22:04:46.718Z`.
- Queue: 3,080 structural leads: 1,580 already listed, 17 discovery-held, and
  1,483 ready for review. Every ready record used a full 40-character commit.
- Increment: 116 records required new evidence: 73 new keys and 43 keys whose
  fixed commit changed. The other 1,367 records matched exact key-and-commit
  history.
- Decisions for the 116-record increment: 20 catalog-reviewed, 20
  catalog-held, 24 duplicate or superseded, 20 example/fixture/template,
  archive, or test-plugin records, 2 non-plugin packages, and 30 source
  conflicts. No records remain pending.
- Catalog after review: 1,661 repository-unique records: 1,000 reviewed, 660
  held, and 1 excluded.
- Discovery health: the latest incremental run observed 60 repositories and 52
  bundle manifests with zero query errors and no partial-result watermark. This
  complete run recovered from the previous partial attempt.
- Evidence boundary: fixed manifests, same-commit patches, repository and
  package licenses, exact npm version metadata or documented Git installation
  identity, lifecycle declarations, DSH peer ranges, and capability/risk
  signals were read statically. No candidate package, hook, plugin, candidate
  test, installer, binary, browser, server, Python environment, MCP server,
  native helper, or candidate process was installed or executed.
- Verification: `npm run check`, completion-mode ledger validation, generated
  bilingual README checks, `git diff --check`, and
  `NEXT_PUBLIC_SITE_URL=https://dshplugin.net npm run build` passed; 43 tests
  and 3,334 static pages completed.
- Limitation: static review does not prove runtime safety, runtime compatibility,
  or complete discovery coverage.

## 2026-09-09 — Daily fixed-source review

- Input: PR #2 candidate head
  `f7a33ae53d8b5a05051edc95a25c0689a3977b39`, generated at
  `2026-09-08T21:54:51.677Z`.
- Queue: 3,152 structural leads: 1,618 already listed, 17 discovery-held, and
  1,517 ready for review. Every ready record used a full 40-character commit.
- Increment: 140 records required new evidence: 74 new keys and 66 keys whose
  fixed commit changed. The other 1,377 records matched exact key-and-commit
  history.
- Decisions for the 140-record increment: 20 catalog-reviewed, 28
  catalog-held, 37 duplicate or superseded, 8 example/fixture/template or test
  records, 4 non-plugin packages, and 43 source conflicts. No records remain
  pending.
- Catalog after review: 1,709 repository-unique records: 1,020 reviewed, 688
  held, and 1 excluded.
- Discovery health: the latest incremental attempt observed 60 repositories
  and 37 bundle manifests but retained a partial-result watermark after one
  oversized response from `Arnon-hs/open-source`. The last complete success was
  `2026-09-08T17:17:10.992Z`; valid queue results were retained, but discovery
  is not claimed to be complete.
- Evidence boundary: fixed manifests, same-commit patches, repository and
  package licenses, exact npm version metadata or documented Git installation
  identity, lifecycle declarations, DSH peer ranges, and capability/risk
  signals were read statically. No candidate package, hook, plugin, candidate
  test, installer, binary, browser, server, Python environment, MCP server,
  native helper, or candidate process was installed or executed.
- Verification: `npm run check`, completion-mode ledger validation, generated
  bilingual README checks, `git diff --check`, and
  `NEXT_PUBLIC_SITE_URL=https://dshplugin.net npm run build` passed; 43 tests
  and 3,430 static pages completed.
- Limitation: static review does not prove runtime safety, runtime compatibility,
  or complete discovery coverage.

## 2026-09-11 — Daily fixed-source review, including unpublished September 10 leads

- Input: PR #2 head `4989a5dae0a28a2109f489a0a26236b2494ad54f`, generated
  at `2026-09-10T21:40:59.689Z`, against main
  `6dee785987fb983e4d585afd95abc155d112e3ab`.
- Workspace isolation: the unfinished September 10 draft was preserved without
  modification. This wave uses a separate worktree based on current origin/main;
  no unvalidated draft decision was reused as completed history.
- Queue: 3,387 leads = 1,665 already listed + 1,704 ready + 18 discovery-held.
  All ready records have full 40-character source commits and unique keys.
- Increment: 372 records across 165 repositories required evidence: 234 new
  keys and 138 changed source commits. The other 1,332 dispositions match exact
  historical key-and-commit identities.
- Increment decisions: 30 catalog-reviewed, 65 catalog-held, 135 duplicate or
  superseded, 35 example/fixture/archive, 19 non-plugin packages, and 88 source
  conflicts. No increment records are unavailable or structurally rejected.
- Complete ledger: 1,704 records = 30 catalog-reviewed + 65 catalog-held + 615
  duplicate/superseded + 195 fixture/example/archive + 138 non-plugin + 610
  source-conflict + 51 historical unavailable; 0 pending.
- Catalog: 1,804 repository-unique historical snapshots = 1,050 reviewed + 753
  held + 1 excluded. Existing catalog source commits and decisions are retained.
- Evidence: every increment manifest and its referenced fixed-commit patch
  returned HTTP 200. Repository/package licenses, exact-version npm metadata,
  documented Git distribution, lifecycle declarations, DSH peers/engines or
  versioned compatibility claims and capability signals were checked. The
  per-record evidence index is [the September 11 report](../reports/review/2026-09-11.json).
  Entry-point source sampling is bounded and explicitly records truncation;
  it is not a whole-code security audit or tarball byte-integrity verification.
- Notable holds: explicit Git-install limitations in Model Advisor and the
  Obsidian monorepo bridge; floating release identity for XingTu skills;
  wildcard/workspace compatibility declarations; undeclared TUI composition
  packages; a prerelease engine-range mismatch in File Explorer Kit; and
  unestablished artwork/lyric rights in the email and VAE theme packages.
  The `Minglink/dsh-infinite-gen-4` manifest's `dsh.repo` points to gen-3 and is
  therefore a source conflict rather than a new catalog entry.
- Risk disclosure: loopback authentication bypass, permission-preset replacement,
  robot motion, browser/daemon control, Python/MCP processes, configuration
  exports and filesystem rollback remain visible capabilities, not safety claims.
- Discovery remains partial: the last attempt observed 60 repositories and 61
  bundle manifests with one oversized response from `Arnon-hs/open-source`.
  Last complete success: `2026-09-10T17:01:42.952Z`. Valid queue results were
  retained; no complete discovery coverage is claimed.
- Execution boundary: no candidate package, hook, plugin, test, installer,
  binary, browser, server, Python environment, MCP server, native helper or
  candidate subprocess was installed or executed.
- Local verification passed: `npm run check` (43 tests), complete-ledger
  validation (1,704 records, 0 pending), generated bilingual README verification,
  `git diff --check`, and `NEXT_PUBLIC_SITE_URL=https://dshplugin.net npm run build`
  (3,620 static pages).
- Publication gates: exact PR heads, GitHub quality and Cloudflare preview must
  pass before squash merge. The main production deployment and public snapshot
  are checked separately after merge.
- Static review does not establish runtime safety or runtime compatibility.

## 2026-09-12 — Daily review, refreshing the unpublished September 11 PR

- Frozen PR #2 head: `ae6e3add5f051699162a1620ba2a5860f94746fd`;
  queue generated at `2026-09-11T21:46:00.169Z`.
- Base main remains `6dee785987fb983e4d585afd95abc155d112e3ab`.
  Continue PR #28 from `273608f09bb38e5345e4a0d4b868e562444bb2fd` in its
  clean isolated worktree. The original September 10 draft remains untouched.
  The prior PR was not merged; its completed fixed-source records are reused
  only for exact candidate key and commit matches.
- Queue: 3,508 leads = 1,665 already listed + 1,825 ready + 18 discovery-held.
  Every ready candidate has a unique key and a complete 40-character commit.
- Daily increment: 229 records across 105 repositories, comprising 121 new
  keys and 108 changed commits. Reuse 1,596 exact historical dispositions.
  Relative to main, 550 current candidates differ; earlier and daily source
  reports retain separate provenance rather than treating them as one batch.
- Daily outcomes: 13 catalog-reviewed, 48 catalog-held, 1 catalog-excluded,
  97 duplicate/superseded, 9 example/fixture/archive, 2 non-plugin packages,
  58 source conflicts and 1 structural rejection; 0 unavailable and 0 pending.
- Full ledger: 1,825 records = 41 catalog-reviewed + 110 catalog-held + 1
  catalog-excluded + 654 duplicate/superseded + 197 example/fixture/archive +
  140 non-plugin + 630 source-conflict + 51 historical unavailable + 1
  structural-rejected. Catalog: 1,866 = 1,063 reviewed + 801 held + 2 excluded.
  All previous 1,804 catalog snapshots remain unchanged.
- Evidence: all 229 fixed manifests and same-commit patches returned HTTP 200;
  exact npm metadata returned 109 HTTP 200 and 120 HTTP 404 responses.
  Repository/package licenses, distribution identities, DSH declarations,
  lifecycle scripts and capability signals were checked separately. See
  [the September 12 evidence report](../reports/review/2026-09-12.json).
- Manual corrections: the DeepDeck build smoke fixture is not a product
  plugin; select its private Bun Builder as a held desktop-coupled record.
  The VAE canary scaffold is an example. Balance Chart intentionally provides
  an empty patch and requires external profile edits, so it is structurally
  rejected. Pasumao Workbench is excluded following the author's September 11
  discontinuation and removal recommendation, not a claim that old releases
  cannot run. Brave's source SPDX and README establish GPL-3.0-or-later despite
  the generic GPL-3.0 license detector output.
- Unresolved installation/build artifacts, repository licenses, wildcard-only
  compatibility claims and desktop-native distribution remain held. QQ's open
  access defaults, session-wide shell consent, OAuth publishing/message scopes,
  native process control, context replacement and dynamic strategy code are
  capability warnings; none was enabled or executed.
- Discovery: the latest bounded incremental run succeeded with 60 repositories,
  51 bundle manifests and 0 query errors. Attempt and success watermarks are
  both `2026-09-11T21:46:00.169Z`; this is not exhaustive internet coverage.
- Publication requires fresh local checks and production build, exact head
  identity, GitHub quality and Cloudflare preview SUCCESS before squash merge;
  production deployment and live snapshot acceptance are separate gates.
- Local gates passed: `npm run check` (43 tests), complete-ledger validation
  (1,825 records, 0 pending), `git diff --check`, and the production-origin
  build (3,744 static pages). README generation and type checks passed.
- No candidate package, hook, plugin, test, installer, binary, browser, server,
  Python environment, MCP server, native helper or candidate subprocess ran.
  Source sampling is bounded and records truncation. Static review is not
  proof of runtime safety, runtime compatibility or tarball byte equivalence.

## 2026-09-13 — Daily review, updating the unpublished September 11–12 PR

- Frozen PR #2 head: `b59a6356d5b74ff63a3faa354cc6caf21e3da81b`;
  queue generated at `2026-09-12T21:28:55.930Z`.
- Main remains `6dee785987fb983e4d585afd95abc155d112e3ab`. Update PR #28
  from its validated `e7715e6c1adde307004955e123545008e36a7cbc` head in the
  isolated worktree. The original September 10 draft is preserved untouched.
- Queue: 3,598 = 1,665 already listed + 1,915 ready + 18 discovery-held.
  Ready keys are unique and all commits are full 40-character identities.
- Daily increment: 175 records across 100 repositories, comprising 90 new
  keys and 85 changed commits. Reuse 1,740 exact key/commit dispositions.
- Daily outcomes: 15 catalog-reviewed, 42 catalog-held, 1 catalog-excluded,
  43 duplicate/superseded, 12 example/fixture/archive, 7 non-plugin and 55
  source-conflict; no new unavailable/structural-rejected and 0 pending.
- Full ledger: 1,915 = 56 catalog-reviewed + 147 catalog-held + 2
  catalog-excluded + 674 duplicate/superseded + 198 example/fixture/archive +
  143 non-plugin + 643 source-conflict + 51 historical unavailable + 1
  historical structural-rejected. Catalog: 1,924 = 1,078 reviewed + 843 held
  + 3 excluded. All 1,866 previous catalog snapshots remain unchanged.
- All 175 fixed manifests and same-commit patches returned HTTP 200. License,
  installation identity, DSH compatibility, lifecycle hooks and capability
  evidence are recorded separately in
  [the September 13 report](../reports/review/2026-09-13.json).
- The private CodeBuddy indicator patch names its parent package, whose exact
  npm source commit conflicts with discovery; the child cannot bypass that
  conflict. DSH File Edit is excluded following the author's explicit
  discontinuation/migration statement, not a claim that old code cannot run.
- Explicit README host versions supplement missing peer declarations for IM
  Companion, Session Manager, Usage Monitor, Step Clock and Clipboard Menu.
  IM Companion and Goal lack npm gitHead, so source/tarball byte equivalence
  is not established. Build-only packages were inspected at original source
  entrypoints where available; no build hook from a candidate was executed.
- Held records retain unresolved licenses, standalone installation/build
  evidence, versioned compatibility or asset/corpus licensing scope. Warnings
  include session deletion, file restoration, autonomous follow-ups, external
  credentials, real billed probes, sandbox overrides and native process use.
- Discovery run 34720061036 was partial: 60 repositories, 37 bundle manifests,
  1 error (`99apps-id/termigo`, GitHub response exceeded 5,000,000 bytes).
  Valid results were retained. The last-success watermark remains
  `2026-09-12T16:21:54.179Z`; do not claim exhaustive discovery.
- Required release gates: `npm run check`, complete-ledger validation,
  `git diff --check`, production-origin build, exact PR head identity and
  explicit GitHub quality/Cloudflare preview SUCCESS. Squash merge and the
  matching main production deployment require independent verification.
- Local validation passed: 43 tests, complete ledger with 1,915 records and
  0 pending, generated bilingual README checks, type/format checks and a
  production-origin build containing 3,860 static pages.
- No candidate package, hook, plugin, test, installer, binary, browser, server,
  Python environment, MCP server, native helper or candidate subprocess ran.
  Static review does not prove runtime safety or runtime compatibility.

## 2026-09-22 — Daily fixed-source review

- Frozen PR #2: `9d4e8939d285c2501c895e2275caf7096eeaee32`; previous
  review: `f19fc4114944d69ffaf8a759281047a285f2e670`. Main remains
  `6dee785987fb983e4d585afd95abc155d112e3ab`. The original dirty checkout
  is preserved; work proceeds in an isolated dated branch to update PR #28.
- Queue: 4,542 = 1,659 already listed + 2,863 ready + 20 discovery-held.
  Processed 213 records (84 new keys, 129 changed source commits); reused
  2,650 exact key/commit outcomes. Every fresh manifest and same-commit patch
  returned HTTP 200 and matched its discovery identity.
- Fresh dispositions: 7 catalog-reviewed, 29 catalog-held, 76 duplicate or
  superseded, 55 example/fixture/archive, 45 source-conflict, 1 non-plugin,
  0 unavailable, 0 structural-rejected and 0 catalog-excluded; 0 pending.
- Full ledger: 2,863 = 163 catalog-reviewed + 398 catalog-held + 3
  catalog-excluded + 977 duplicate/superseded + 302 fixtures/archives + 180
  non-plugin + 781 source-conflict + 57 unavailable + 2 structural-rejected.
  Catalog: 2,379 = 1,212 reviewed + 1,163 held + 4 excluded. The previous
  2,343 catalog snapshots remain unchanged, including their pinned commits.
  Newer duplicate snapshots do not re-certify the retained older catalog code.
- Actual GPL-3.0 license headings resolve two heuristic false positives that
  matched an AGPL compatibility paragraph. These packages remain held for
  install/artifact closure, not a fabricated license conflict. Eight committed
  web-relay release copies are archives; the full Acryl desktop/CLI host is
  non-plugin. Native adapters are not rejected merely for using Python or MCP.
- Held HTTP boundaries include conditional/fail-open connection checks,
  unprotected LAN defaults, same-origin-only destructive worktree routes,
  unauthenticated shell configuration and Host-only backup settings. Missing
  licensing, public install identity, artifact closure and versioned host
  contracts remain held. Static permission checks do not prove safety.
- Discovery run [35663589746](https://github.com/coolbat/awesome-dsh-plugins/actions/runs/35663589746)
  succeeded: 60 repositories, 57 bundle manifests, 5 incremental queries and
  0 reported errors. Success watermark: `2026-09-21T22:37:16.255Z`.
  This is bounded incremental coverage, not exhaustive internet discovery.
- See [daily fixed-source evidence](../reports/review/2026-09-22.json).
- Local gates passed with Node 22.23.1: `npm run check` (44 tests),
  complete-ledger validation, README generation, types/format and
  `git diff --check`. The production-origin build generated 4,770 static
  pages and 23,856 files, still above the observed Cloudflare 20,000-file
  preview limit. Fresh-head quality and preview SUCCESS remain mandatory;
  local build success is not a successful deployment.
- Read-only production checks: root/plugins/review return HTTP 200 and
  `/en/` returns 301 to `/`. The 1,020 public directory URLs match main
  exactly; this is the old production snapshot, not today's 2,379 entries.
  No candidate package, hook, plugin, test, installer, binary, browser, server,
  Python environment, MCP server, native helper or candidate subprocess ran.
  Bounded/truncated source samples and npm metadata do not establish complete
  tarball equivalence. Static review does not prove runtime safety or compatibility.

## 2026-09-21 — Daily fixed-source review and Monday reconciliation

- Source PR #2: `b3a6c3430fb6acd0e28b3c75c14187db89ac85b0`; previous
  review checkpoint: `e5131f6aa5d7d024822d76c3068b1fc17642cf5c`.
- Processed 269 fresh records (135 new keys, 134 changed commits), retaining
  2,510 exact key/commit decisions. New dispositions: 14 catalog-reviewed,
  37 catalog-held, 104 duplicate/superseded, 47 source-conflict, 58 fixtures,
  6 non-plugin and 3 unavailable. Full ledger: 2,779 records, 0 pending.
- Queue: 4,458 = 1,659 already listed + 2,779 ready + 20 discovery-held.
  Catalog: 2,343 = 1,205 reviewed + 1,134 held + 4 excluded. All previous
  2,292 catalog records are unchanged; the 51 new records cite fixed sources.
- Licenses, public install identity, same-commit bundle patches, compatibility,
  lifecycle scripts and risk signals were inspected without candidate execution.
  Unresolved licensing/asset scope, build artifacts, HTTP authorization and
  version compatibility remain held. A recreated repository name is tracked by
  separate repository ids and commits, preserving the unavailable older source.
- Weekly reconciliation covers main, PR #2, the existing PR #28 checkpoint and
  today's result. No duplicate keys/catalog ids/repositories, invalid commit
  lengths, missing own-snapshot ledger or catalog mapping errors were found.
  PR #2 retains main's historical ledger; the fresh audit, not that old ledger,
  proves zero pending for the current ready queue.
- Local validation: `npm run check` (44 tests), complete ledger, README checks,
  `git diff --check`, and the production-origin build pass. Output: 4,698 static
  pages and 23,496 files. The previously verified Cloudflare preview failure
  enforces a 20,000-file limit; fresh remote gates must pass before any merge.
- Current production is still main `6dee785987fb983e4d585afd95abc155d112e3ab`:
  root/plugins/review HTTP 200, legacy `/en/` HTTP 301, and all 1,020 public
  directory URLs match main. No production release is claimed for this audit.
- Discovery is partial (60 repositories, 64 manifests, 2 oversized responses);
  valid results were retained and the last-success watermark was not advanced.
- See [daily evidence](../reports/review/2026-09-21.json) and
  [weekly reconciliation](../reports/review/2026-09-21-weekly.md).
  Static review does not prove runtime safety or runtime compatibility.

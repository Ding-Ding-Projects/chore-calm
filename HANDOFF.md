# Handoff

## Closeout state

The 2026-09-18 preservation and integration pass found one primary checkout on `main`, no linked
worktrees, no stashes, no submodules, no unresolved index entries, and no uncommitted files. The
checkout was fetched before inspection and `main` matches `origin/main` at
`15d1ce1d0ae494c8280cf0dc2910c126a1d63aa0`. No preservation commit was needed for local unfinished
work because the checkout was clean. No conflict resolution was needed because the index contained
no unmerged entries and the fetched histories were identical.

The only retained Git state is the active, load-bearing `main` checkout and its `origin/main` ref.
There were no safe redundant worktrees, branches, or stashes to remove. The required external
archive was created and verified after the final documentation refresh; its exact path, byte size,
entry count, and full integrity result are recorded in the task handoff report accompanying this
commit.

## Current integrated state

The `main` candidate integrates the public-safe documentation lane and the page implementation
lane. The page is a dependency-free static concept surface with local mascot art, a product-
specific social preview, build provenance, four marketing routes, page-level search suppression,
registered local Material Design 3 navigation, CTA, and form primitives, and a strict Pages
workflow.

Changed paths:

- `.gitignore`
- `AGENTS.md`
- `README.md`
- `ROADMAP.md`
- `HANDOFF.md`
- `robots.txt`
- `build-manifest.json`
- `build.bat`
- `build-installer.bat`
- `download-dependencies.bat`
- `docs/README.md`
- `docs/features/README.md`
- `docs/features/chore-coaching.md`
- `docs/features/crawler-directives.md`
- `docs/coverage/universal-feature-coverage.md`
- `scripts/count-lines.ps1`
- `scripts/validate-repository.ps1`
- `.github/workflows/pages.yml`

The implementation also adds `index.html`, `styles.css`, `script.js`, `content.js`, the four
marketing route files, `md3-components.js`, `marketing-page.js`, the `assets/` mascot files,
`design/README.md`, `social-preview.png`, and the provenance helpers.

## Verification boundary

The local validation script checks the required repository contract, page entry point, metadata,
local image inventory, documentation links, public wording boundaries, social preview dimensions,
search suppression metadata, registered marketing and form primitives, and build provenance. `cmd /c
.\\build.bat` and strict validation pass locally at the integrated candidate. Pages run
`34889665289` completed with green build and deploy jobs for commit
`60c3606363d37e099362a1111fc5894422943899`.

The published URL is `https://ding-ding-projects.github.io/chore-calm/`. The live response returned
HTTP 200, served the expected title, version surface, Open Graph metadata, mascot path, search
suppression metadata, and commit-bound provenance. The root social preview returned HTTP 200 with
265801 bytes. The desktop, settings, emulated-mobile, and four marketing captures are committed
under `evidence/headless/20260914/` and are bound to live revision
`60c3606363d37e099362a1111fc5894422943899`. The complete capture matrix, physical-touch review,
and a release remain open. The earlier red run is retained as the historical default-ref failure
on `chore-calm-docs`.

## Public tracking

- [Issue 1: Chore Calm concept build and public launch](https://github.com/Ding-Ding-Projects/chore-calm/issues/1)
- [Discussion 2: rolling General progress](https://github.com/Ding-Ding-Projects/chore-calm/discussions/2)

These links remain the public tracking records. The build milestone was posted after the verified
Pages deployment; the issue remains open because capture and complete-surface evidence are open.

## 廣東話交接

而家 `main` 已經合返公開安全文件、真正概念頁、本地角色圖、預覽圖、四個 marketing route、
搜尋抑制規則同 Material Design 3 導航。離線建置、嚴格驗證同 Pages 發布都核實咗，線上網址係
`https://ding-ding-projects.github.io/chore-calm/`。真實建置截圖、響應式檢查同完整功能證據仍然
要做；之前紅色執行係預設 ref 仲係 `chore-calm-docs`。

## Contract gaps for the next owner

- The page still needs built-artifact interaction evidence, real captures, and responsive review.
- The universal coverage inventory records static-page limitations and local equivalents, but most
  application-only controls are not literally implemented by this documentation scaffold.
- Additional built-artifact captures, complete responsive verification, and complete-surface evidence remain open.
- A static page has no installer, application update feed, operating-system credential vault,
  application-local Git history, or external editor process. The inventory documents browser-local
  equivalents where reasonable and says when no equivalent can be honest.

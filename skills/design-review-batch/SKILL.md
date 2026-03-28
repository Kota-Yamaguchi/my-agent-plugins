---
name: design-review-batch
description: "SmartHRデザインレビューを一括実行し、モジュールごとに並列でPRを作成、Playwright MCPでBefore/Afterスクリーンショットを撮影してPRに添付する。「デザインレビューを一括実行」「batch design review」「モジュールごとにデザインレビュー」「design review and fix all」「SmartHRレビューしてPR作って」「全体のデザインを直して」「アクセシビリティを一括修正」「デザイン修正をPRにして」と言ったとき、またはUIの品質問題を一括で修正してPR化したいときに使用する。単一コンポーネントの修正ではなく、プロジェクト全体を対象とした一括レビュー＆修正が必要な場面で積極的に使う。"
---

# Design Review Batch — モジュール分割＆並列PR作成

SmartHRデザインレビュー（`/smarthr-design-review`）の結果を元に、修正をモジュールごとに分割し、並列エージェントで一括実装→PR作成→Playwright MCPでスクリーンショット撮影まで自動化するスキル。

## なぜこのスキルが存在するか

デザインレビューで数十件の指摘が出ると、手動で一つずつ直すのは非現実的。このスキルは「レビュー→分類→並列修正→PR→スクショ」のパイプラインを自動化し、レビュアーがPR上でBefore/Afterを見て判断できる状態まで持っていく。

---

## Phase 1: デザインレビューの実行

`/smarthr-design-review` スキルを呼び出してレビューモードで実行する。

結果として得られる指摘リストを、**重要度（Critical > High > Medium > Low）** でフィルタリングする。ユーザーに確認:

- どの重要度まで対応するか（デフォルト: Critical + High）
- 対象外にしたいファイルやコンポーネントはあるか
- PR のベースブランチはどこか（デフォルト: 現在のブランチ）

## Phase 2: モジュール分割

指摘を **変更ファイルの近さ** でグループ化する。分割の原則:

1. **同じコンポーネントファイル** を触る指摘は同じユニットにまとめる
2. **CSS の同一セクション** を触る指摘も同じユニットにまとめる（例: app.css の 2280-2320行 と 2420-2450行 は別ユニット）
3. 各ユニットは **独立してマージ可能** であること
4. ユニット間の依存関係がある場合はユーザーに報告して判断を仰ぐ

分割結果をユーザーに提示し、承認を得てから Phase 3 へ進む。

### 分割の出力フォーマット

各ユニットを以下の形式でまとめる:

```
### Unit N: {ユニット名}
**Files**: {対象ファイル一覧}
**修正内容**:
- {修正1}
- {修正2}
```

## Phase 3: 並列エージェントによる修正＆PR作成

各ユニットを **独立したワーカーエージェント** に割り当て、**並列実行** する。

### ワーカーへの指示テンプレート

各ワーカーエージェントには以下の情報を渡す:

```
You are working on the {project-name} project.
Your task is Unit {N}: {unit-name}.

## Context
- {プロジェクトの技術スタック情報}
- Base branch: {base-branch}
- Create branch: fix/design-review-{unit-slug}

## Task
Modify these files: {file-list}

### Changes needed:
{各修正の詳細説明}

## Steps:
1. Read the target files to understand current structure
2. Implement the changes
3. Run type check: {type-check-command}
4. Run lint: {lint-command}
5. Fix any errors
6. Create branch, commit, push, and create PR to {base-branch}
```

### 重要な実装ディテール

**ワーカーの起動方法:**
- Agent ツールの `isolation: "worktree"` を使用して、各ワーカーが独立したリポジトリコピーで作業する
- 全ワーカーを **1つのメッセージで同時に** 起動する（順次ではなく並列）
- `run_in_background: true` で起動し、完了通知を待つ

**PR 本文のフォーマット（日本語）:**
```markdown
## 概要
{変更の要約}

## 変更内容
- {変更1}
- {変更2}

## Before / After
| Before | After |
|--------|-------|
| {変更前の状態} | {変更後の状態} |

## テスト計画
- [ ] {確認項目1}
- [ ] {確認項目2}
- [ ] `npx tsc --noEmit` パス
- [ ] `npm run check` パス

🤖 Generated with [Claude Code](https://claude.com/claude-code)
```

**PR 操作の注意点:**
- `gh pr edit` は Projects Classic 廃止エラーが出る場合がある
- 代わりに REST API を使う: `gh api repos/{owner}/{repo}/pulls/{number} --method PATCH -f body="$(cat /tmp/pr-body.md)"`
- PR body はファイルに書き出してから `--body-file` または `-f body=` で渡す

## Phase 4: Playwright MCP でスクリーンショット撮影

全ワーカーの完了後、Before/After スクリーンショットを撮影する。

### 前提条件
- Playwright MCP が利用可能であること（`mcp__plugin_playwright_playwright__browser_*` ツール群）
- Storybook が設定済みであること（route ページはスキップ）

### Screenshot ワークフロー

詳細な手順は `references/screenshot-workflow.md` を参照。概要:

#### Step 1: Before スクリーンショット（ベースブランチ）

1. ベースブランチで Storybook を起動
   ```bash
   STORYBOOK=true npx storybook dev -p 6006 --no-open
   ```
2. 各コンポーネントの iframe URL にアクセス
   ```
   http://localhost:6006/iframe.html?id={story-id}&viewMode=story
   ```
3. 必要に応じてインタラクション（メニューを開く、Tab でフォーカスする等）
4. `browser_take_screenshot` で撮影、`output/screenshots/before/` に保存

#### Step 2: After スクリーンショット（各PRブランチ）

1. Storybook を停止
2. `git checkout --detach origin/{pr-branch}` でブランチ切替
   - ワーカーのworktreeが残っている場合、通常の checkout はエラーになる
   - `--detach` で detached HEAD としてチェックアウトする
3. Storybook を再起動
4. 同じコンポーネントを撮影、`output/screenshots/after/` に保存
5. 各PRブランチに繰り返す

#### Step 3: スクリーンショットをPRに添付

1. 各PRブランチにスクリーンショットをコミット
   ```bash
   git checkout --detach origin/{branch}
   mkdir -p docs/screenshots
   cp {before-file} docs/screenshots/before.png
   cp {after-file} docs/screenshots/after.png
   git add docs/screenshots/
   git commit -m "Add before/after screenshots"
   git push origin HEAD:{branch} --force-with-lease
   ```

2. PR にコメント追加（画像URL形式）
   ```markdown
   ## Before / After スクリーンショット
   ### {コンポーネント名}
   | Before | After |
   |:-:|:-:|
   | ![Before](https://github.com/{owner}/{repo}/blob/{branch}/docs/screenshots/before.png?raw=true) | ![After](https://github.com/{owner}/{repo}/blob/{branch}/docs/screenshots/after.png?raw=true) |

   **変更点**: {具体的な変更の説明}
   ```

### スクショが撮れないケースの対応

以下の場合はスクリーンショットの代わりに **手動確認ガイド** をPRコメントに追加する:

- **Storybook にストーリーがないコンポーネント** （Sidebar 等）
- **ルートページ** （Home, Pricing, Settings 等 — Storybook 外）
- **視覚的変化がない変更** （aria-live, sr-only テキスト追加等）
- **Storybook でエラーが出るコンポーネント** （useRouteLoaderData 等のフック依存）

手動確認ガイドのフォーマット:
```markdown
## スクリーンショットについて
{理由}

**手動確認ポイント**:
1. {確認方法1}
2. {確認方法2}
3. {確認方法3}

`npm run dev` → {確認できるURL} で確認できます。
```

## Phase 5: 最終レポート

全PR作成・スクショ添付完了後、ユーザーに最終サマリーを報告:

```markdown
| Unit | PR | スクショ | 状態 |
|------|----|---------|------|
| {name} | #{number} | {画像あり/手動ガイド} | Done |
```

---

## トラブルシューティング

### よくある問題と対処法

| 問題 | 原因 | 対処 |
|------|------|------|
| `git checkout` がエラー | worktree が残っている | `git checkout --detach origin/{branch}` を使う |
| `gh pr edit` がエラー | Projects Classic 廃止 | `gh api` の REST API を使う |
| Storybook のストーリーが 404 | ストーリーID が違う | Storybook のサイドバーでクリックして正しいURLを確認 |
| スクショで画像が壊れる | プライベートリポジトリ | `raw.githubusercontent.com` ではなく blob URL + `?raw=true` を使う |
| Pagination 等が Storybook でエラー | useRouteLoaderData 等のフック依存 | 手動確認ガイドに切り替える |
| npm install 失敗 | React 19 peer dep 競合 | `--legacy-peer-deps` を付ける |

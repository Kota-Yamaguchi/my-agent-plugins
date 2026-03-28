# Screenshot Workflow — Playwright MCP 詳細手順

## 必要なツール

以下の Playwright MCP ツールを使用する:

- `mcp__plugin_playwright_playwright__browser_navigate` — URL にアクセス
- `mcp__plugin_playwright_playwright__browser_click` — 要素をクリック
- `mcp__plugin_playwright_playwright__browser_press_key` — キー入力（Tab, ArrowDown 等）
- `mcp__plugin_playwright_playwright__browser_take_screenshot` — スクリーンショット撮影
- `mcp__plugin_playwright_playwright__browser_snapshot` — アクセシビリティスナップショット

ツールが deferred の場合、まず `ToolSearch` で取得する:
```
ToolSearch: select:mcp__plugin_playwright_playwright__browser_take_screenshot,mcp__plugin_playwright_playwright__browser_navigate,mcp__plugin_playwright_playwright__browser_press_key
```

## Storybook の起動

```bash
# 環境変数 STORYBOOK=true が必須（Cloudflare + React Router プラグインをスキップするため）
STORYBOOK=true npx storybook dev -p 6006 --no-open &

# 起動を待機
for i in $(seq 1 30); do
  curl -s -o /dev/null -w "%{http_code}" http://localhost:6006 2>/dev/null && echo " Ready!" && break || sleep 2
done
```

## ストーリーIDの確認方法

Storybook のストーリーIDは予測しにくい場合がある。確実な方法:

1. `http://localhost:6006` にアクセスしてサイドバーを確認
2. 対象コンポーネントをクリック
3. URL から ID を取得（例: `?path=/story/design-system-menu--basic` → ID は `design-system-menu--basic`）

## iframe URL でのアクセス

クリーンなスクリーンショットを撮るには、Storybook の UI を除外して iframe 直アクセスする:

```
http://localhost:6006/iframe.html?id={story-id}&viewMode=story
```

例:
- `http://localhost:6006/iframe.html?id=design-system-menu--basic&viewMode=story`
- `http://localhost:6006/iframe.html?id=design-system-button--primary&viewMode=story`
- `http://localhost:6006/iframe.html?id=design-system-input--default&viewMode=story`
- `http://localhost:6006/iframe.html?id=design-system-badge--all-variants&viewMode=story`
- `http://localhost:6006/iframe.html?id=design-system-select--filter&viewMode=story`

## インタラクション付きスクリーンショット

### メニューを開いた状態

```
1. browser_navigate → iframe URL
2. browser_snapshot → ボタンの ref を確認
3. browser_click → ref でボタンをクリック
4. browser_take_screenshot → 撮影
```

### フォーカスリング（focus-visible）の撮影

focus-visible はキーボードフォーカスでのみ発火する。マウスクリックでは表示されない。

```
1. browser_navigate → iframe URL
2. browser_press_key → "Tab" キーを押す（要素にフォーカスが当たる）
3. browser_take_screenshot → 撮影
```

複数要素を順にフォーカスする場合は Tab を繰り返す。

### ホバー状態

```
1. browser_navigate → iframe URL
2. browser_snapshot → 要素の ref を確認
3. browser_hover → ref で要素にホバー
4. browser_take_screenshot → 撮影
```

## スクリーンショットの保存

```
browser_take_screenshot:
  type: png
  filename: output/screenshots/{before|after}/{component-name}.png
```

## ブランチ切替時の注意

ワーカーエージェントが worktree を使った場合、ローカルブランチが worktree に紐付いて checkout できないことがある。

```bash
# これはエラーになる
git checkout fix/unit1-menu-keyboard-nav
# → fatal: 'fix/unit1-menu-keyboard-nav' is already checked out at '.claude/worktrees/...'

# 代わりに detached HEAD でチェックアウト
git checkout --detach origin/fix/unit1-menu-keyboard-nav
```

## Storybook の停止

```bash
lsof -ti:6006 | xargs kill -9 2>/dev/null
```

## 画像のPRへの添付

### プライベートリポジトリでの画像URL

プライベートリポジトリでは `raw.githubusercontent.com` の URL が認証なしでアクセスできない。
GitHub の PR コメント内の画像も同様にロードに失敗する。

**解決策**: 画像を PR ブランチにコミットし、blob URL + `?raw=true` を使う。

```
https://github.com/{owner}/{repo}/blob/{branch}/docs/screenshots/before.png?raw=true
```

この URL は、リポジトリにアクセス権があるユーザーがログイン状態であれば表示される。

### 画像コミットの手順

```bash
# PR ブランチに切替（detached HEAD）
git checkout --detach origin/{branch}

# スクリーンショットを配置
mkdir -p docs/screenshots
cp /tmp/{before-file} docs/screenshots/before.png
cp /tmp/{after-file} docs/screenshots/after.png

# コミット＆プッシュ
git add docs/screenshots/
git commit -m "Add before/after screenshots"
git push origin HEAD:{branch} --force-with-lease
```

### PR コメントのフォーマット

```bash
BASE="https://github.com/{owner}/{repo}/blob/{branch}/docs/screenshots"

gh pr comment {pr-number} --body "## Before / After スクリーンショット

### {コンポーネント名}（{状態の説明}）
| Before (staging) | After |
|:-:|:-:|
| ![Before](${BASE}/before.png?raw=true) | ![After](${BASE}/after.png?raw=true) |

**変更点**: {具体的な変更の説明}"
```

## 撮影できないコンポーネントの判断基準

| パターン | 理由 | 対応 |
|---------|------|------|
| Storybook にストーリーがない | コンポーネントにストーリーファイルがない | 手動確認ガイド |
| ルートページ（home.tsx, pricing.tsx 等） | Storybook 外のページコンポーネント | 手動確認ガイド |
| useRouteLoaderData 等でエラー | React Router のデータルーター依存 | 手動確認ガイド |
| sr-only テキストの追加 | 視覚的変化なし | 手動確認ガイド |
| aria-live 属性の追加 | 視覚的変化なし | 手動確認ガイド |
| touch target サイズ変更 | 微妙な差でスクショでは伝わりにくい | 両方（スクショ + 確認ガイド） |

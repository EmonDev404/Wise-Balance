## 🌐 Live Projects

- Wise Balance: https://emon-bytes.github.io/Wise-Balance/

# Wise Balance

Wise Balance is a lightweight web app for splitting event expenses in JPY.

It helps you:
- create events
- manage members and categories
- add expenses with per-member share assignment
- track who owes whom
- record installment payments
- review category analytics and transaction history

## Tech Stack

- HTML
- CSS
- JavaScript (vanilla)
- localStorage (client-side persistence)

## Project Files

- `welcome.html`: landing page
- `events.html` + `events.js`: event management
- `index.html` + `app.js`: main dashboard (expenses, balances, history)
- `styles.css`: UI styles
- `workflow.md`: implementation workflow notes
- `testflow.md`: manual QA flow

## How to Run

1. Open the project folder in VS Code.
2. Open `welcome.html` in a browser.
3. Start by creating an event on the Events page.
4. Open the dashboard for that event.

No backend setup is required.

## Core Functional Flow

1. Create or open an event
2. Add members
3. Add categories (or use defaults)
4. Add expenses and assign shares
5. Verify balances and dues
6. Record installment payments
7. Check Expense Snapshot and Transaction History

## Data Persistence

Data is saved in browser localStorage.

Current primary keys:
- `wisebalance.v1.data`
- `wisebalance.selectedEventId`

Legacy fallback keys are still supported for migration:
- `warikan.v1.data`
- `warikan.selectedEventId`

## Notes

- JPY only (whole numbers)
- V1 is client-side only (no authentication, no cloud sync)

-----------------------------------------------------------

# Wise Balance (ワイズ・バランス)

Wise Balanceは、イベントや旅行での割り勘（費用精算）を日本円（JPY）で簡単に行える,、軽量なクライアントサイドWebアプリケーションです。

## 主な機能

- **イベント作成・管理**: 複数のイベントを個別に管理
- **メンバー＆カテゴリ管理**: 参加メンバーや出費カテゴリの自由なカスタマイズ
- **柔軟な割り勘設定**: メンバーごとの負担割合（シェア）を指定して出費を記録
- **精算（支払いルート）の最適化**: 「誰が誰にいくら支払うべきか」を自動計算
- **精算記録（分割払い対応）**: 部分的な支払いや一括精算の記録
- **アナリティクス＆履歴**: カテゴリ別の支出分析（スナップショット）と取引履歴の確認

## 技術スタック

- **HTML5**
- **CSS3**
- **JavaScript** (バニラJS / フレームワーク不使用)
- **localStorage** (ブラウザ内でのデータ永続化)

## プロジェクト構成

- `welcome.html` : ランディングページ（初期画面）
- `events.html` / `events.js` : イベント管理画面・ロジック
- `index.html` / `app.js` : メインダッシュボード（出費入力、残高、履歴、分析）
- `styles.css` : UIスタイリングファイル
- `workflow.md` : 実装ワークフロー・開発メモ
- `testflow.md` : 手動QA（テスト）フロー

## 使い方（ローカル実行方法）

1. 本プロジェクトのフォルダを VS Code 等のエディタで開きます。
2. ブラウザで `welcome.html` を開きます（Live Serverなどの拡張機能の使用を推奨）。
3. 「Events」画面で新しいイベントを作成します。
4. 作成したイベントのダッシュボードを開き、利用を開始します。

※ サーバーやデータベースのセットアップは一切不要です。

## 基本的な操作フロー

1. **イベントの作成・選択**: 旅やイベントの枠を作ります。
2. **メンバーの追加**: 参加者を登録します。
3. **カテゴリの設定**: 出費の分類を設定します（デフォルト値あり）。
4. **出費の記録**: 支払者と、メンバーごとの負担シェアを入力します。
5. **残高・精算の確認**: 自動計算された貸し借り（誰が誰に支払うか）を確認します。
6. **精算の記録**: 実際に現金のやり取りや送金を行ったら、支払いを記録します。
7. **履歴と分析の確認**: 支出スナップショットや取引履歴を振り返ります。

## データ永続化（ストレージ）について

データはすべてブラウザの `localStorage` に保存されます。

**現在のプライマリキー:**
- `wisebalance.v1.data`
- `wisebalance.selectedEventId`

**移行用レガシー（旧バージョン）キー:**
*過去のデータ移行に対応するため、以下の旧キーもサポートしています。*
- `warikan.v1.data`
- `warikan.selectedEventId`

## 注意事項

- **日本円（JPY）専用**: 計算はすべて整数（四捨五入/切り捨て等の処理）で行われます。
- **完全クライアントサイド（V1）**: ユーザー認証やクラウド同期機能はありません。データは操作しているブラウザ内でのみ保持されます。

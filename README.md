# Todoカレンダー

カレンダー中心の自分専用Todoアプリ（PWA）。

- 大きな月間カレンダー（日本の祝日・振替休日・国民の休日を自前計算で表示）
- 日付タップで「ルーティン（毎日）・やること・メモ」を編集
- やることは赤/黄/青の3段階優先度 + スライダーで時間指定、タップで後から変更可
- ルーティンの「○固定化する」で毎日のタスクに昇格
- 文字サイズ3段階切り替え（あ ボタン）
- データは端末内に二重保存（localStorage + IndexedDB）、外部送信なし
- 端末間の引っ越しは「共有 / バックアップ」の共有コードで
- Service Worker によりオフラインでも動作

## 構成

| ファイル | 役割 |
| --- | --- |
| `index.html` | アプリ本体（単一ファイル、依存なし） |
| `manifest.webmanifest` | PWA マニフェスト |
| `sw.js` | Service Worker（ネットワーク優先 + オフラインフォールバック） |
| `icon-192.png` / `icon-512.png` / `apple-touch-icon.png` | アイコン |

## 更新のしかた

`index.html` を編集して push するだけ。GitHub Pages が自動で配信し直します。

🤖 Generated with [Claude Code](https://claude.com/claude-code)

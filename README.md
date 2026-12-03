# Taut Wire

WebView を使用しない純 Rust ネイティブ製の軽量 Slack クライアントです。  
Slack Web API（HTTP/2）および Socket Mode に直接接続して動作します。

## 起動時間・軽量化（公式 Electron 版比）

| OS | キャッシュ復元込み起動 | 短縮率の目安 | 備考 |
| :--- | :--- | :--- | :--- |
| Windows (x64) | 約 0.45 秒（実測） | 約 75〜85% 短縮 | 本体 6 MB・WebView なし |
| macOS (Universal2) | 約 0.3〜0.4 秒（目安） | 約 75〜85% 短縮 | ネイティブ起動＋即復元 |

※ 公式 Electron 版（起動 3〜5 秒前後）との比較。2 回目以降はローカルキャッシュから即時復元します。

## 機能

- `xoxc-` + `d` Cookie / `xoxp-` / `xoxb-` 接続対応（資格情報は OS 資格情報マネージャー / Keychain に保存）
- チャンネル・DM・未読セクション・ピン留め・スレッド・カスタムスタンプ・ファイル添付・画像ライトボックス
- ローカルディスクキャッシュ（ユーザー・チャンネル・スタンプ・画像）による高速起動
- UI スケール調整・キャッシュ削除・自動アップデート（GitHub Releases）

## ダウンロード

[Releases](https://github.com/tomohir0m/taut-wire/releases) から Windows（`taut-wire.exe`）または macOS Universal2（`taut-wire-macos.zip`）を取得してください。

## ショートカット

| キー | 動作 |
| :--- | :--- |
| `Ctrl/Cmd + K` | チャンネル・DM 検索 |
| `Ctrl/Cmd + 1〜9` | ワークスペース切替 |
| `Ctrl/Cmd + Shift + B` | チャンネル一覧開閉 |
| `Ctrl/Cmd + ,` | 設定 |
| `Ctrl/Cmd + R` | チャンネル再取得 |
| `Enter` / `Shift + Enter` | 送信 / 改行 |

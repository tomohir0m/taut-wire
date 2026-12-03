# Taut Wire

WebView を使用しない純 Rust ネイティブ製の軽量 Slack クライアントです。  
Slack Web API（HTTP/2）および Socket Mode に直接接続して動作します。

## 機能

- `xoxc-` + `d` Cookie / `xoxp-` / `xoxb-` 接続対応（資格情報は OS 資格情報マネージャー / Keychain に保存）
- チャンネル・DM・未読・ピン留め・スレッド・カスタムスタンプ・ファイル添付・画像ライトボックス
- ローカルディスクキャッシュ（ユーザー・チャンネル・スタンプ・画像）による高速起動
- UI スケール調整・キャッシュ削除・自動アップデート（GitHub Releases）

## ダウンロード

[Releases](https://github.com/tomohir0m/taut-wire/releases) から実行ファイルを取得してください。

## ショートカット

| キー | 動作 |
| :--- | :--- |
| `Ctrl/Cmd + K` | チャンネル・DM 検索 |
| `Ctrl/Cmd + 1〜9` | ワークスペース切替 |
| `Ctrl/Cmd + Shift + B` | サイドバー開閉 |
| `Ctrl/Cmd + ,` | 設定 |
| `Ctrl/Cmd + R` | チャンネル再取得 |
| `Enter` / `Shift + Enter` | 送信 / 改行 |

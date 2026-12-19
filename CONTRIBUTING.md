# Contributing

English · [日本語](#日本語)

Thanks for your interest in game-clock! Contributions are welcome.

## Bug reports

Please open an issue with:

- Your browser and device (e.g. Chrome on Android, Safari on iPhone)
- Steps to reproduce the problem
- What you expected, and what actually happened

## Feature requests

Please open an issue describing the use case. If it is about a time
control, tell us which game and rule set it is for (e.g. shogi, chess,
othello, and whether it uses byoyomi, Fischer increment, etc.).

## Code guidelines

- Keep everything in the single `index.html` file — no build step
- Do not add external libraries or CDN dependencies; the clock should
  work offline by opening the file
- Test your change in a browser before opening a pull request,
  ideally on both desktop and mobile widths

## Translations

The UI currently supports English and Japanese. To add a language:

1. Add your translations to the language strings in `index.html`
2. Add the language to the language selector
3. Check that longer words do not overflow the buttons
4. Open a pull request

Native-speaker review of game terms is especially appreciated.

## Pull requests

Fork the repository, make your change on a branch, and open a pull
request describing what changed and why.

---

## 日本語

game-clockへの関心をありがとうございます。協力は歓迎です。

### バグ報告

Issueに以下を書いてください。

- ブラウザと端末（例: AndroidのChrome、iPhoneのSafari）
- 再現手順
- 期待した動作と、実際に起きたこと

### 機能提案

用途をIssueに書いてください。持ち時間の方式に関する場合は、どのゲーム・ルール向けか（将棋、チェス、オセロ、秒読みやフィッシャー方式など）を教えてください。

### コードの約束

- すべて単一の `index.html` に収める（ビルド作業なし）
- 外部ライブラリやCDN依存は追加しない（ファイルを開くだけでオフラインでも動くこと）
- プルリクエストの前にブラウザで動作確認する（できればPCとスマホ両方の幅で）

### 翻訳

現在は英語と日本語に対応しています。言語を追加する場合は:

1. `index.html` の表示文字一覧に訳を追加する
2. 言語選択メニューにその言語を足す
3. 文字が長くなってボタンからはみ出さないか確認する
4. プルリクエストを送る

対局用語のネイティブ確認は特に歓迎です。

### プルリクエスト

リポジトリをフォークし、ブランチで変更して、何をなぜ変えたかを書いてプルリクエストを送ってください。

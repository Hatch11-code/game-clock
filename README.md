# game-clock

将棋・チェス・オセロなど、2人対局用の汎用対局時計です。
A two-player game clock for shogi, chess, othello, and other board games.

**Live version / 公開ページ:** https://hatch11-code.github.io/game-clock/

![game-clock screenshot](screenshot.png)

---

## 日本語

### 特徴

- タップで手番を交代するシンプルな操作
- プレイヤーごとに持ち時間を設定可能（秒読み、1手ごとの加算＝フィッシャー方式にも対応）
- 残り5秒から1秒に10回の連続音、時間切れでアラーム（「音 オン／オフ」で切り替え）
- 日本語 / English の表示切り替え
- インストール不要、ブラウザだけで動作

### 使い方

上の公開ページを開くか、`index.html` をダウンロードしてブラウザで開いてください。

1. 「時間設定」で各自の持ち時間・秒読み・加算を選ぶ（初期設定：各10分、秒読みなし）
2. 「対局開始」を押す
3. 自分の手を指したら、自分の側の画面をタップすると相手の時計に切り替わります

※ 加算は秒読みに入る前だけ付きます。秒読みは持ち時間が0になると始まり、1手ごとにリセットされます。

---

## English

### Features

- Simple tap-to-switch turns
- Separate time settings for each player, with optional byoyomi and Fischer increment per move
- Rapid beeps (10 per second) in the last 5 seconds and an alarm at time-up, with a sound on/off toggle
- Switchable Japanese / English UI
- No installation needed — runs entirely in your browser

### Usage

Open the live version above, or download `index.html` and open it in a browser.

1. Choose main time, byoyomi and increment for each player in "Time settings" (default: 10 minutes each, no byoyomi).
2. Press "Start game".
3. After making your move, tap your side of the screen to hand the turn — and the clock — to your opponent.

Note: the increment only applies before byoyomi. Byoyomi starts when main time runs out and resets after every move.

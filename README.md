# LoL HUD Overlay（配布用）

League of Legends の観戦（リプレイ含む）画面に、放送風の HUD を重ねる、無料の Windows アプリの配布場所です。ソースコードはここにはありません。

紹介・使い方・よくある質問: https://lolhud.penguinwokrs.app/hud/

LoL HUD Overlay is a free Windows app that, when you spectate a League of Legends custom game (replays included), overlays the state of all 10 players, team gold, and objective timers as a broadcast-style HUD. Website: https://lolhud.penguinwokrs.app/en/hud/

> **アルファ版**です。機能や見た目は今後変わります。各版の内容は [Releases](https://github.com/penguinwokrs/lol-hud-overlay-releases/releases) のノートを見てください。

## インストール

1. [Releases](https://github.com/penguinwokrs/lol-hud-overlay-releases/releases/latest) から `LoL-HUD-Overlay_*_x64-setup.exe` をダウンロードして実行する
   - コード署名がないため「Windows によって PC が保護されました」と出ることがあります。「詳細情報」→「実行」で進めてください
   - ユーザーごとのインストールです（管理者権限は不要）
2. 起動するとタスクトレイにアイコンが出ます。表示の切り替え・設定・終了はそこから

## 更新

起動時と 6 時間ごとに新しい版を確認し、観戦中でなければ自動で入れます（入れるときにアプリは一度終了します）。

## 使い方

- 観戦画面は**ボーダーレスウィンドウ**にしてください
- ショートカット（既定。ゲームが前面のとき）: Shift+H 表示 / 非表示、Shift+R 読み直し、Shift+O 設定画面（ショートカットは設定画面で変えられます）
- 自分がプレイしている間は何も表示しません（観戦専用）。試合が終わった後のリザルト（オーバーレイは設定でオン、OBS は /result/ を足す）だけは、自分の試合でも出せます

## 使える解像度 / Supported resolutions

- 観戦画面の解像度は **16:9** にしてください（21:9・16:10 では、数字やアイコンを正しく読めないことがあります）
- すべての機能を確かめているのは 1600×900・1920×1080・2560×1440・3840×2160 です
- その他の 16:9（1280×720 など）でも動きますが、エルダードラゴンの告知とオーンの強化は画面から読みません（エルダーの撃破は API のイベントだけで分かるので、リプレイでは出ないことがあります。オーンの強化の枠は出ません）
- Windows の表示スケールが 100% でないと、ゲームは「画面の大きさ ÷ スケール」までの大きさで描きます（1920×1080 の 125% なら高さ 864）。100% にするか、4K（3840×2160）の 150%（1440）・200%（1080）のように、上の高さになる組み合わせにしてください

- Use a **16:9** resolution for the spectator screen (with 21:9 or 16:10, numbers and icons may be misread)
- Every feature is verified at 1600×900, 1920×1080, 2560×1440 and 3840×2160
- Other 16:9 resolutions (such as 1280×720) also work, but the Elder Dragon announcement and Ornn's item upgrades aren't read from the screen (Elder kills then come only from API events, so they may not show in replays; the Ornn upgrade frame isn't shown)
- If Windows display scaling isn't 100%, the game draws no larger than "screen size ÷ scale" (1920×1080 at 125% draws at height 864). Use 100%, or a combination that lands on one of the heights above, such as 4K (3840×2160) at 150% (1440) or 200% (1080)

## 不具合・要望・質問 / Bug reports, requests, questions

[Issues](https://github.com/penguinwokrs/lol-hud-overlay-releases/issues/new/choose) から、テンプレートを選んで送ってください。何語で書いても大丈夫です。

Please open an [issue](https://github.com/penguinwokrs/lol-hud-overlay-releases/issues/new/choose) and pick a template. Any language is fine.

## 利用条件 / Terms of use

[利用条件](https://lolhud.penguinwokrs.app/terms/)（[English](https://lolhud.penguinwokrs.app/en/terms/)）の範囲で、個人・団体を問わず無料で使えます。配信・大会（参加費・賞金のある大会を含む）での利用に個別の許諾は要りません。再配布・改変・販売はできません。収益のある大会・配信で使うときは、概要欄・大会のページ・エンドクレジットのどれかに次のクレジットを入れてください（配信・動画・大会のページのどれも無い大会では、省略していただいてかまいません）。

    LoL HUD Overlay by KoMa (@koma_1o1) — https://lolhud.penguinwokrs.app/

これまでの表記（`HUD: LoL HUD Overlay — https://github.com/penguinwokrs/lol-hud-overlay-releases` など）も、そのまま使っていただいてかまいません。

---

LoL HUD Overlay was created under Riot Games' "Legal Jibber Jabber" policy using assets owned by Riot Games. Riot Games does not endorse or sponsor this project.

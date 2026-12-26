# Year（家族の1年）引き継ぎメモ（2026-12-25・バージョン 2026.12.25）

公開する場所：https://kasashirina.github.io/year/
新しいチャットでは、このメモと **year-site.zip** を一緒に添付してください。

## はじめの準備（1回だけ）
1. GitHubで新しいリポジトリ `year`（Public）を作り、year-site フォルダの**中身**を全部アップロード。
2. Settings → Pages → Branch を `main` / `(root)` にして Save。
3. Google Cloud（Daysと同じクライアントID）の「承認済みのリダイレクト URI」に `https://kasashirina.github.io/year/` を足す（最後の / も必要）。
4. iPhoneのSafariで開いて「ホーム画面に追加」。

## 共通のしくみ（Claude向け）
- index.html 1ファイル。AIなし。ログインは Days/Shop/Cook と共通（localStorage `dg-tok`、自分が誰かは `ck-me`：w＝R、m＝U）。
- 家族カレンダーに、2000-01-01 の「Days data」予定（shared `dk=1`、説明欄にJSON）として1件ずつ保存。`Eng` クラスが同期（syncToken、1分ごと）と送信待ちを受け持つ。
- `kind:'ev'` を put すると、Days と同じ形のふつうの予定になる（`evG`）。Days 側で直した内容は、こちらには戻らない。
- 写真：Googleカレンダー「家族の写真」（Letter・Trip・Care・Play・House 共通。家族カレンダーの `photocfg.cal`）に、base64を1000文字ずつ d0〜d27 に分けて入れる。はじめて写真を入れた時に作り、相手に共有する。公開リンクなし。**このカレンダーを消すと写真も消える。**
- Shop へは `sitem`（id＝`si_リスト_キー`）を書く。


## Year のしくみ
- 読むだけ：Grow（`growcfg.cal` のカレンダー）、`trip`、`place`（行った日）、Days の予定（くり返しと在宅は除く）。書くのは `ybook`（id＝`yb_年`：t, msg, off, on, cv）だけ。
- 足した写真は、この端末の IndexedDB にだけ置く（`m_*`、`mlist`）。ログアウトで消える。
- 予定は、`good()` に合うもの（数日の予定・旅行・誕生日・行事など）が、はじめからえらばれる。
- ページは canvas（A4たて）に描いて、JPEGにして PDF に入れる。自分の「元の写真」がドライブにあれば、それを使う。
- 見た目：マスキングテープのアルバム。

## 確認したこと・まだのこと
- 偽のGoogleを使い、Chromeで動きを確認ずみ（2人分）。
- **まだ**：本物のGoogle、iPhone実機。


## 2026-12-25 デザイン変更（中間）
- index.html だけを新しいデザインに変えました。記録の形・つなぎ方は前と同じです。
- 前の index.html と zip は「デザイン変更前_20261225」にあります。
- アイコンは変えていません。

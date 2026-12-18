# 麻雀点数計算フロー

スマホで上から順に「はい／いいえ」でたどって、リーチ麻雀の点数を出すためのページ。

- ページ本体: `public/index.html`（1ファイルで動く）
- 公開: Cloudflare Workers の静的アセット（`wrangler.jsonc`）。main にpushすると自動で反映される。

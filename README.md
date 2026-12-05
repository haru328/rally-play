# RALLY CHALLENGE 3D 遊び場

TYPE C と TYPE G の全版を並べて遊べるページ。公開先：https://haru328.github.io/rally-play/

## 新しい版を足すとき

1. 開発フォルダーから、名前の付いた完成版の HTML を写す（作業途中の WIP は入れない）。
   - TYPE C：`dev/rally-challenge-3d-type-c/dist/rally_challenge_3d_type_c_<版名>.html` → `c/vNN.html`
   - TYPE G：`dev/rally-challenge-3d-type-g/` の該当の HTML → `g/vNN.html`
   - NN は前の番号の次（2桁）。
2. `index.html` の該当の列で、一番下の `<li>` の後ろに1行足す。版名・日付・一言を書き、「最新」の印（`<span class="new">最新</span>`）を新しい行へ移す。
3. 外から読み込むものが無いことを確かめる：`grep -l -E '(src|href)\s*=\s*"https?://' */*.html` が何も出さないこと。
4. 保存して push する。1〜2分で公開先に出る。

開発フォルダーの中身は変えない。写すだけ。

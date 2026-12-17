# FXトレード対戦（GitHub Pages版）

実際の過去の為替1時間足で、最大4人がリンクだけで集まって売買を競うゲームです。ログイン不要。

## 置くファイル
- index.html … ゲーム本体
- data.txt … チャートのデータ（2008〜2022年から10期間の1時間足）
- peerjs.min.js … 端末どうしをつなぐライブラリ（PeerJS 1.5.5、MITライセンス：peerjs-LICENSE.txt）

3つ（＋README・ライセンス）を同じ場所に置いてください。

## GitHub Pagesでの公開（新しいリポジトリを作る場合）
1. GitHubで「New repository」→ 名前を `fx-taisen` などにして Public で作成
2. 「Add file」→「Upload files」で上のファイルをまとめてアップロード →「Commit changes」
3. 「Settings」→「Pages」→ Source を「Deploy from a branch」、Branch を `main` / `(root)` にして Save
4. 1〜2分後、`https://あなたのユーザー名.github.io/fx-taisen/` で開けます

## 遊び方
1. ホストがページを開き、名前を入れて「部屋を作る」
2. 出てきた招待リンクを「コピー」か「送る」で友達に送る
3. 全員が名前を入れて「準備OK」を押すとスタート
4. ホストは「ゲームを終了する」「同じメンバーでもう一度」が使えます

## 注意
- ホスト（部屋を作った人）がページを閉じると部屋はなくなります。再読み込みなら同じ部屋に戻れます。
- 接続にはPeerJSの無料サーバーを使っています。混雑時や一部の回線ではつながりにくいことがあります。その場合はWi-Fiに切り替えるか、「もう一度つなぐ」を押してください。
- データ出典：https://github.com/TheSnowGuru/Financial-Time-Series-Data-Features

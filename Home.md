# MultiCommentViewer for ミクチャ

## これは何？

[ミクチャ](https://mixch.tv/)のライブコメントを取得できるツールです。

[様々なサイトに対応している本家MultiCommentViewer](https://ryu-s.github.io/app/multicommentviewer)と異なり、ミクチャとYouTubeLiveのみ対応しています。

## ダウンロード

|version|更新内容|
--|--
|[v1.3.0](downloads/MultiCommentViewer_v1.3.0_stable.zip) (最新版)|ガチファン対応|
|[v1.2.0](downloads/MultiCommentViewer_v1.2.0_stable.zip)|YouTubeLiveのコメント取得に対応|
|[v1.1.0](downloads/MultiCommentViewer_v1.1.0_stable.zip)|アイテム名の自動取得に対応|
|[v1.0.3](downloads/MultiCommentViewer_v1.0.3_stable.zip)|アイテムリソースの更新|
|[v1.0.2](downloads/MultiCommentViewer_v1.0.2_stable.zip)|アイテムリソースを外部ファイルから読み込むように変更<br>`settings/mixch_item.txt` に追記することで新アイテム名を表示可能|
|[v1.0.1](downloads/MultiCommentViewer_v1.0.1_stable.zip)|ミクリンピック系アイテム名の追加|
|[v1.0.0](downloads/MultiCommentViewer_v1.0.0_stable.zip)|初期リリース|

## インストール

[本家の導入手順](https://github.com/CommentViewerCollection/MultiCommentViewer/wiki/%E5%B0%8E%E5%85%A5%E6%89%8B%E9%A0%86)を参照して下さい。

## ミクチャのライブコメントを取得する方法

![](resources/howto.png)

①接続を追加をクリックします

②項目が出てくるので「URL、放送ID等」のところに `https://mixch.tv/u/ユーザーID/live` という形式で入力します。

例えばユーザーIDが `15674101` であれば `https://mixch.tv/u/15674101/live` と入力します。

③「接続」ボタンを押すとコメントが表示されます。

## その他の機能

- [オプションでコメントの表示設定](https://github.com/CommentViewerCollection/MultiCommentViewer/wiki/%E6%A9%9F%E8%83%BD%E8%AA%AC%E6%98%8E)
- [棒読みちゃん連携](https://github.com/CommentViewerCollection/MultiCommentViewer/wiki/Mirrativ%E3%82%B3%E3%83%A1%E3%83%B3%E3%83%88%E3%82%92%E6%A3%92%E8%AA%AD%E3%81%BF%E3%81%A1%E3%82%83%E3%82%93%E3%81%AB%E8%AA%AD%E3%82%93%E3%81%A7%E3%82%82%E3%82%89%E3%81%86%EF%BC%88%E9%85%8D%E4%BF%A1%E8%80%85%E5%90%91%E3%81%91%EF%BC%89)

コメジェネ連携、コメント投稿は非対応です。

## よくあるかもしれない質問

|質問|回答|
|---|---|
|過去のコメントは取得できますか？|できません。|
|ぽいぽいの数がアプリの表示と違いませんか？|仕様です。総数は同じになるはずです。<br><br>アプリは一定時間内に貰ったぽいぽいをまとめて表示しているようです。<br>MultiCommentViewerでは指定時間内に来たものをまとめて表示します。<br>まとめる期間の違いにより表示個数にばらつきが出ます。|
|アイテム名が表示されません。|version 1.1.0以降であればアイテム名を自動取得します。<br>新規アイテムが追加されたときはコメントビュワーを再起動してください。<br>それでも表示されない場合は連絡をください。|
|スタンプの名称は正式ですか？|分からなかったので勝手に命名しました。|

## 問い合わせ

不具合報告、改善要望、質問などは [Twitter うちょちゃ](https://twitter.com/utyocha) までリプもしくはDMをお願いします。

分かる人は直接GitHubにissueを立てたり、Pull Requestを立ててもOKです。

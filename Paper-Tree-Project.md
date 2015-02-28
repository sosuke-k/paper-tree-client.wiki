## 概要
ビジュアライジング論文管理（＆共有）ツール

## 目的
### ビジュアライジングによる管理
論文管理ツールは[幾多](https://github.com/sosuke-k/paper-tree-client/wiki/Others)あるが、管理している論文およびデータベース上の論文をグラフで描画してくれるものはない。

### なぜビジュアライジング
https://github.com/sosuke-k/paper-tree-client/wiki/Why-Visualising

### ビジュアライジングによる共有
よく専門書の序章などで研究の歴史を振り返っているが、論文へのリンクと共にもっとぱっと教えて欲しい。
共有するインセンティブとしては今のところない汗

## インターフェース

![screen shot](https://raw.githubusercontent.com/wiki/sosuke-k/paper-tree-client/ss.png)
(2014/02/28)

### ツールバー
* プロジェクト選択のドロップダウンメニュー
* 検索フォーム(未実装)

### 左サイドバー
* タブ(node or link)
* リスト(node or link)

### 右サイドバー
* データ編集フォーム(node or link)

### グラフ描画エリア
* Force Layout (d3.js)

## 設計
### データモデル
()は未実装
#### node
* (id)
* (microsoftacademic_id, mendelye_id:外部データベースの一意フラグ)
* group
* title
* authors
* journal
* year
* abstract
* url
* memo
* (files:pdfなどの添付ファイル)

#### link
* source(:nodeオブジェクト:保存時はインデックス)
* target(:nodeオブジェクト:保存時はインデックス)
* memo

### アップロード(未実装)
プロジェクト単位でアップロードすることでグラフ(`paper tree`)を共有。
（サーバー側はrailsで実装予定）

### インポート(未実装)
一々入力するのめんどくさいので。 __ここがしっかりできれば使ってもらえるかな？__
* bibtex
* mendeley api
* 諸論文データベース

### エクスポート(未実装)
参考文献などtexへの貼付けなどに。
* bibtex

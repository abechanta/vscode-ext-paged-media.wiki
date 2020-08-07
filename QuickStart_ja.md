# クイックスタート

Visual Studio Code（以下「VS Code」）および W3C Paged Media Viewer エクステンションをインストールしたあと、すばやく Markdown ドキュメントで原稿を書く手順について説明します。
Markdown で文章を書くことができるユーザーを想定しています。

ここでは触れませんが、HTML5 および CSS3 の知識をお持ちのユーザーは独自スタイルを自作することで、行間、フォントサイズ、余白サイズ、段落と段落のマージン、見出しのデコレーション、コードブロックのデコレーションなど、さまざまな構成要素の見栄えをより自由に調整することが可能です。

## プレビュー版のまえがき

W3C Paged Media Viewer エクステンションは、本書執筆時点でプレビュー版となっています。
「この執筆環境ひとつで⼊稿・印刷が可能な出⼒を得ること」が本来あるべきゴールではありますが、出⼒の完成度については道半ばと認めざるを得ない状態です。
細かいことには⽬をつぶったとしても、ページをまたぐコードが⼀部⽋落したり、レンダリングが延々と終了しなかったり、残念ながら不備・不具合は散⾒されます。

そのような不具合回避のため、原稿の随所に改ページを挿⼊するといった調整が必要になる場合があります。
この環境下での技術書執筆にチャレンジされる⽅は、その点についてご了承ください。
修正バージョンがリリースされるのを、気⻑にお待ちいただくことになるかと思います。

## examples のダウンロード

フォルダー [examples](https://github.com/abechanta/vscode-ext-paged-media/tree/master/examples) からファイル一式をダウンロードして、ドキュメント置き場に展開してください。
仮にドキュメント置き場を C:\Users\abechanta\Documents\mybook1\ とすると、ファイルツリーは以下のようになります。

```
C:\Users\abechanta\Documents\mybook1\
│  a4.css
│  a5.css
│  format.css
│
│  index.md
│  preface.md
│  cat-coding-advanced.md
│  cat-coding-revised.md
│  appendix.md
│
│  cat-coding.md
│
├─.vscode
│      settings.json
│
└─images
    └─webview
            basics-developer_tools.png
            basics-drag.gif
            :
            scripts-webview_to_extension.gif
```

mybook1\ 直下には、原稿となる md ファイルと、スタイル指定となる css ファイルがあります。
.vscode\ には VS Code の Workspace 設定ファイルがあります。
images\ には md ファイルから参照される画像ファイルがあります。

原稿は複数の md ファイルに分割することができます。
その際、ルート（根元）となるファイルを１つ決める必要があり、それがここでは index.md になっています。

## 原稿を印刷ビューで表示する

VS Code でフォルダー mybook1\ を開いてみましょう。

続けて index.md を覗いてみましょう。
index.md は、別の md ファイルと css ファイルを参照していることが分かります。

続けて index.md にカーソルがある状態で、Ctrl + Shift + V とタイプしてみましょう。
Markdown Preview が開き、印刷ビューで表示されれば正常です。

![Markdown Preview を開いたところ](https://github.com/abechanta/vscode-ext-paged-media/blob/master/media/preview1.png)

## 印刷用原稿をエクスポートする

続けて index.md にカーソルがある状態で、F1 または Ctrl + Shift + P とタイプして現れるコマンドパレットから "Paged View: Export in PDF Format" を選択してみましょう。
あるいはコンテキストタイトルメニューから "Export in PDF Format" をクリックしてみましょう。
トーストが表示されてエクスポートが始まります。

トーストが赤い表示にならず、mybook1\index.pdf が出力されていれば正常です。

## 書籍としての体裁の調整

### ページ体裁

index.md の冒頭で指定しています。

```
<link rel="stylesheet" href="a4.css" />
```

a4.css を指定すると、A4 版の原稿がエクスポートされます。
a5.css を指定すると、A5 版の原稿がエクスポートされます。

### トビラ（カバーページ）

index.md の前半部 #titlepage セクションで指定しています。

```
:::{#titlepage .blank}
- 
- The Title{#title}
- The Author{#author}
- The Issuer{#issuer}
:::
```

### 奥付

index.md の後半部 #colophon セクションで指定しています。

```
:::{#colophon .blank}
**The Title**

---
- YYYY 年 MM 月 DD 日 発行
- 著　者　　The Author
- 発行者　　The Issuer
- 印刷所　　The Printer
---
:::
```

### 序文・「はじめに」

preface.md がその原稿です。

序文に設けられた見出しを目次に載せないようにするため、それぞれの見出しの行末に {.unnumbered} を指定しています。

```
# はじめに{.unnumbered}
```

序文が不要な場合は index.md の下記箇所を削除します。

```
![rel=content](preface.md)
```

### 付録・「あとがき」

appendix.md がその原稿です。

付録に設けられた見出しを目次に載せないようにするため、それぞれの見出しの行末に {.unnumbered} を指定しています。

```
# あとがき{.unnumbered}
```

付録が不要な場合は index.md の下記箇所を削除します。

```
![rel=content](appendix.md)
```

## 原稿の執筆

examples は本文が２つの章で構成されています。

- cat-coding-revised.md
    - 原稿は [VS Code 開発者向けドキュメント](https://github.com/Microsoft/vscode-docs/blob/master/api/extension-guides/webview.md) から引用しています
- cat-coding-advanced.md
    - 原稿はダミーです

cat-coding-revised.md は、元原稿 cat-coding.md にいくつかのマークアップを追加して作成しました。
加えた変更は主に以下の３つです。
diff 出力を提示しながら解説しましょう。

### セクションの開始

```diff
*** C:/Users/abech/Documents/dev/vscode-ext-paged-media/examples/cat-coding.md	Thu Aug  6 23:36:22 2020
--- C:/Users/abech/Documents/dev/vscode-ext-paged-media/examples/cat-coding-revised.md	Thu Aug  6 23:36:22 2020
***************
*** 1,5 ****
--- 1,14 ----
+ <!--
+     @page
+     source: https://github.com/Microsoft/vscode-docs/blob/master/api/extension-guides/webview.md
+ -->
+ 
+ {.new-chapter}
+ 
  # Webview API
  
+ {.running}
+ 
  The webview API allows extensions to create fully customizable views within Visual Studio Code. For example, the built-in Markdown extension uses webviews to render Markdown previews. Webviews can also be used to build complex user interfaces beyond what VS Code's native APIs support.
  
  Think of a webview as an `iframe` within VS Code that your extension controls. A webview can render almost any HTML content in this frame, and it communicates with extensions using message passing. This freedom makes webviews incredibly powerful, and opens up a whole new range of extension possibilities.
***************
```

見出し Webview API の前に {.new-chapter} を指定しています。
これで章番号の自動採番などを処理しています。これはアノテーションとして不可欠です。

見出し Webview API の後に {.running} を指定しています。
これで柱（＝ランニングヘッダー、ページ余⽩に配置される章題）を処理しています。これはアノテーションとして不可欠です。

![柱の指定](https://github.com/abechanta/vscode-ext-paged-media/blob/master/media/preview2.png)

（冒頭にコメントブロック @page を追加していますが、特に意味はありません）

### コードブロックのキャプション

```diff
*** 70,75 ****
--- 81,88 ----
  
  Now let's implement the `catCoding.start` command. In our extension's main file, we register the `catCoding.start` command and use it to show a basic webview:
  
+ extension.ts{.top-caption}
+ 
  ```ts
  import * as vscode from 'vscode';
  
***************
```

コードブロックの前に「キャプション{.top-caption}」というブロックを挿入し、キャプションを指定しています。
このときリスト番号の自動採番が機能します。

![コードキャプション](https://github.com/abechanta/vscode-ext-paged-media/blob/master/media/preview3.png)

リスト番号付きのキャプションがあることで、読みやすさが改善します。
省略することも可能です。

### 図のキャプション

```diff
*** 191,196 ****
--- 214,222 ----
  
  ![Updating the webview content](images/webview/basics-update.gif)
+ {.figures}
+ 
+ Updating the webview content{.bottom-caption}
  
  Setting `webview.html` replaces the entire webview content, similar to reloading an iframe. This is important to remember once you start using scripts in a webview, since it means that setting `webview.html` also resets the script's state.
  
***************
```

図の直後に {.figures} という行を追加し、図がブロックを構成するように指定しています（この指定が無い図は、インライン要素としてレンダリングされます）。
２つの図を横に並べたいときは "\!\[title\]\(uri\)" を２行に記述してから、３行目に {.figures} を記述します。

図ブロックの後に「キャプション{.bottom-caption}」というブロックを挿入し、キャプションを指定しています。
このとき図番号の自動採番が機能します。

![図キャプション](https://github.com/abechanta/vscode-ext-paged-media/blob/master/media/preview4.png)

図番号付きのキャプションがあることで、読みやすさが改善します。
省略することも可能です。

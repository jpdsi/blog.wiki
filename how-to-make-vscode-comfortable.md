## 目次<!-- omit in toc -->

- [PasteImage](#PasteImage)
- [Markdown All in One](#Markdown-All-in-One)
  - [インストール方法](#インストール方法)
  - [目次の自動生成](#目次の自動生成)
  - [ヘッダーの連番数字化](#ヘッダーの連番数字化)

## PasteImage

画像を貼るのが大変なときは、これをいれてみてください。

![](./how-to-make-vscode-comfortable/how-to-make-vscode-comfortable_2021-05-19-22-30-19.png)

入れたら [Ctrl + Shift + P] でコマンドパレットを開きます。

Preferences: Open Setting (JSON) を開きます。

![](./how-to-make-vscode-comfortable/how-to-make-vscode-comfortable_2021-05-19-22-30-54.png)

おおきな { } の JSON の設定の項目に以下を登録してください。

```
    "pasteImage.namePrefix": "${currentFileNameWithoutExt}_",
    "pasteImage.path": "${currentFileDir}/${currentFileNameWithoutExt}",
    "pasteImage.prefix":"./",
    "pasteImage.showFilePathConfirmInputBox":true,
    "pasteImage.filePathConfirmInputBoxMode":"onlyName"
```

![](./how-to-make-vscode-comfortable/how-to-make-vscode-comfortable_2021-05-19-22-35-03.png)

こうするとコピーした画像などを [ctl + alt + V] で マークダウン中に貼り付けることができます。

ファイルは .\/\<markdown名\>\/\<markdown名\>_\<year-day-time\>.png で保存されるようになります。

現在の markdown の記法上、正しいパスに登録されますので、もうファイルを保存するのに時間がかかることはなくなります！

Windows + Shift + P でコピー、ペイントで編集、コピーして ctrl + alt + V で貼り付け、流れ作業でマークダウンに画像を貼れるようになります。

※ 画像の説明 \!\[<画像説明>\] の部分はもともと空欄ですので、きちんとした記事の場合はちゃんと書きましょう。

## Markdown All in One

- 目次(Table Of Contents)の自動生成
- ヘッダーの連番数字化

などなど色々できちゃいます。

### インストール方法

アイコンをクリックして markdown で検索し、インストールします。

![](./how-to-make-vscode-comfortable/how-to-make-vscode-comfortable_2021-05-22-03-55-06.png)

### 目次の自動生成

コマンドパレットを開き、 setting を検索します。
[Preferences: Open Settings (JSON)] クリックし、JSON ファイルを開いたら \{ \} の中に以下の記述を行います

```json
    "markdown.extension.toc.downcaseLink": false,
    "markdown.extension.toc.slugifyMode": "gitea",
```

![](./how-to-make-vscode-comfortable/how-to-make-vscode-comfortable_2021-05-30-23-01-02.png)

これで Markdown 中に目次を入力したいところに合わせ、[Ctrl + Shift + P] でコマンドパレットを開き、[Markdown All in One:Create Table of Contents] で目次を作成します。

※ 注意として、もともと "markdown.extension.toc.slugifyMode" : "vscode" にしていたのですが、記事をパブリッシュすると 1.1 などの h2 レベルのヘッダーへの移動がうまくいかなかったため、 "gitea" にしてあります。 "gitea" の場合は、**VSCode だと h2 レベル以下のヘッダーは1.1 のようにナンバリングしてあると移動しません。ただし記事としてパブリッシュすると問題なくリンクできます。**

![](./how-to-make-vscode-comfortable/how-to-make-vscode-comfortable_2021-05-22-04-03-50.png)


デフォルトだとすべてのヘッダーの目次を作成してしまうので、
以下のコマンドで x から y までのヘッダーのみ取得するように指定可能です。

```json
    "markdown.extension.toc.levels":"x..y"
例: "markdown.extension.toc.levels":"1..3"
```

例であれば \#\<h1 ヘッダー\> から \#\#\#\<h3 ヘッダー\> までのリンクを目次に作成します。

また 上の 1..3 の設定を仮にしたとしても、 \##<h2 ヘッダー> のみを目次に作成したくないとします。

例えば、\#\#目次 などを、目次の項目の中に入れたくありません。

![](./how-to-make-vscode-comfortable/how-to-make-vscode-comfortable_2021-05-22-04-08-59.png)

そういう時は目次から消したいヘッダーに \<\!\-\- omit in toc \-\-\> を記述してください。

```markdown
## 目次 <!-- omit in toc -->
```

すると、以下のように設定した項目が消えます。

![](./how-to-make-vscode-comfortable/how-to-make-vscode-comfortable_2021-05-22-04-10-52.png)


### ヘッダーの連番数字化

[Crtl + Shift + P] でコマンドパレットを開き、[Markdown All in One: Add/Update section numbers] を実行します。

![](./how-to-make-vscode-comfortable/how-to-make-vscode-comfortable_2021-05-22-04-13-39.png)

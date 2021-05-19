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
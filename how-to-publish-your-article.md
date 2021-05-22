# 目次<!-- omit in toc -->

- [前提条件](#%E5%89%8D%E6%8F%90%E6%9D%A1%E4%BB%B6)
- [記事作成手順](#%E8%A8%98%E4%BA%8B%E4%BD%9C%E6%88%90%E6%89%8B%E9%A0%86)
	- [Github のレポジトリをコピー](#Github-%E3%81%AE%E3%83%AC%E3%83%9D%E3%82%B8%E3%83%88%E3%83%AA%E3%82%92%E3%82%B3%E3%83%94%E3%83%BC)
		- [すでに新しいデザインのレポジトリがローカルにある場合](#%E3%81%99%E3%81%A7%E3%81%AB%E6%96%B0%E3%81%97%E3%81%84%E3%83%87%E3%82%B6%E3%82%A4%E3%83%B3%E3%81%AE%E3%83%AC%E3%83%9D%E3%82%B8%E3%83%88%E3%83%AA%E3%81%8C%E3%83%AD%E3%83%BC%E3%82%AB%E3%83%AB%E3%81%AB%E3%81%82%E3%82%8B%E5%A0%B4%E5%90%88)
		- [レポジトリがローカルにない場合](#%E3%83%AC%E3%83%9D%E3%82%B8%E3%83%88%E3%83%AA%E3%81%8C%E3%83%AD%E3%83%BC%E3%82%AB%E3%83%AB%E3%81%AB%E3%81%AA%E3%81%84%E5%A0%B4%E5%90%88)
	- [作業用ブランチに移動](#%E4%BD%9C%E6%A5%AD%E7%94%A8%E3%83%96%E3%83%A9%E3%83%B3%E3%83%81%E3%81%AB%E7%A7%BB%E5%8B%95)
	- [マークダウンのシンタックスについて](#%E3%83%9E%E3%83%BC%E3%82%AF%E3%83%80%E3%82%A6%E3%83%B3%E3%81%AE%E3%82%B7%E3%83%B3%E3%82%BF%E3%83%83%E3%82%AF%E3%82%B9%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)
	- [記事作成の際の注意点について](#%E8%A8%98%E4%BA%8B%E4%BD%9C%E6%88%90%E3%81%AE%E9%9A%9B%E3%81%AE%E6%B3%A8%E6%84%8F%E7%82%B9%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)
		- [注意点](#%E6%B3%A8%E6%84%8F%E7%82%B9)
		- [アクセシビリティ観点](#%E3%82%A2%E3%82%AF%E3%82%BB%E3%82%B7%E3%83%93%E3%83%AA%E3%83%86%E3%82%A3%E8%A6%B3%E7%82%B9)
		- [画像について](#%E7%94%BB%E5%83%8F%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)
		- [ヘッダーについて](#%E3%83%98%E3%83%83%E3%83%80%E3%83%BC%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)
		- [アクセシビリティについて](#%E3%82%A2%E3%82%AF%E3%82%BB%E3%82%B7%E3%83%93%E3%83%AA%E3%83%86%E3%82%A3%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)
		- [命名規則について](#%E5%91%BD%E5%90%8D%E8%A6%8F%E5%89%87%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)
		- [フッターについて](#%E3%83%95%E3%83%83%E3%82%BF%E3%83%BC%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)
		- [その他](#%E3%81%9D%E3%81%AE%E4%BB%96)
	- [記事の確認](#%E8%A8%98%E4%BA%8B%E3%81%AE%E7%A2%BA%E8%AA%8D)
	- [作成した記事をコミット](#%E4%BD%9C%E6%88%90%E3%81%97%E3%81%9F%E8%A8%98%E4%BA%8B%E3%82%92%E3%82%B3%E3%83%9F%E3%83%83%E3%83%88)
		- [VSCode の GUI からコミットする場合](#VSCode-%E3%81%AE-GUI-%E3%81%8B%E3%82%89%E3%82%B3%E3%83%9F%E3%83%83%E3%83%88%E3%81%99%E3%82%8B%E5%A0%B4%E5%90%88)
	- [コミットを push してリモートレポジトリに反映させる](#%E3%82%B3%E3%83%9F%E3%83%83%E3%83%88%E3%82%92-push-%E3%81%97%E3%81%A6%E3%83%AA%E3%83%A2%E3%83%BC%E3%83%88%E3%83%AC%E3%83%9D%E3%82%B8%E3%83%88%E3%83%AA%E3%81%AB%E5%8F%8D%E6%98%A0%E3%81%95%E3%81%9B%E3%82%8B)
		- [VSCode の GUI で push するには](#VSCode-%E3%81%AE-GUI-%E3%81%A7-push-%E3%81%99%E3%82%8B%E3%81%AB%E3%81%AF)

# 前提条件

GitHub Blog で利用しているツールは下記のとおりです。
ダウンロード必須になりますので、それぞれのリンクからダウンロードしてください。

- Visual Studio Code https://code.visualstudio.com/
- Git for Windows https://gitforwindows.org/
- Docker (Windowsであれば 再起動が必要です) https://www.docker.com/products/docker-desktop
	
なお、GitHub 上のプロジェクトは下記のとおりです。
https://github.com/jpdsi/

ブログを作成するためには、jpdsi の Organization に参加する必要があります。
事前に GitHub アカウントを作成してください。

GitHub アカウントが作成できましたら管理者にお知らせください。

管理者が jpdsi に Join させる間に、Microsoft のコミュニティに Join しましょう。 
https://docs.opensource.microsoft.com/tools/github/index.html


# 記事作成手順

## Github のレポジトリをコピー

### すでに新しいデザインのレポジトリがローカルにある場合

もしすでに一回この手順通りに行い手元に新しいデザインの blog レポジトリが手元にある場合は クローンではなくプルしてください。

/blog のフォルダで以下のコマンドを実行します。

```
git pull 
```

#### GUI で行う場合

または以下の手順にしたがってください。

Visual Studio Code 上で [ソース管理] を開きます

![](./how-to-publish-your-article/how-to-publish-your-article_2021-05-17-22-17-54.png)

右上の […] をクリックして、[プル] をクリックします

![](./how-to-publish-your-article/how-to-publish-your-article_2021-05-17-22-18-20.png)

GitHub 上のリポジトリと同期されたことを確認します

念の為以下も行ってください。

```
git submodule update -i
```

### レポジトリがローカルにない場合

まずはブログ記事をクローンします。

以下の画像の様に Clone or download を選択します。

![](./how-to-publish-your-article/how-to-publish-your-article_2021-05-16-22-12-52.png)

ファイルパスをコピーします。

![](./how-to-publish-your-article/how-to-publish-your-article_2021-05-16-22-23-24.png)

VSCode を開き、適当な作業フォルダを開いてください。

![](./how-to-publish-your-article/how-to-publish-your-article_2021-05-16-22-24-56.png)

クローンを行います。

```
git clone https://github.com/jpdsi/blog.git
```

するとフォルダの下に blog というローカルレポジトリが生成されました。

![](./how-to-publish-your-article/how-to-publish-your-article_2021-05-16-22-25-51.png)

このレポジトリは別の github レポジトリのフォルダをサブフォルダとして利用しています。
以下のコマンドを実行してください。

```
git submodule update -i
```

## 作業用ブランチに移動

現在はリモートレポジトリと全く同一のファイルを持っています。  
ここからブログを作成していくのですが、重要なのが一回自分の作業用ブランチに移ります。

```
git checkout -b <your branch>
```

例えば自分が IIS の FREBDump の機能について書きたい場合は、iis-frebdump-\<your alias\>のようにします。

```
git checkout -b iis-frebdump-akshoji
```

キチンとチェックアウトできているか git branch コマンドで確認します。

```
git branch
```

![](./how-to-publish-your-article/how-to-publish-your-article_2021-05-16-22-34-36.png)

画像のようにアスタリスクマークが自分のブランチについていれば OK です。

最終的なアウトプットとしてはこの状態で blog/articles 以下のフォルダに .md 形式の記事を書くことです。

![](./how-to-publish-your-article/how-to-publish-your-article_2021-05-16-22-49-14.png)

general を 除いて jpdsi のサポート範囲として 3 つのフォルダがあります。

- azure-bot-service  (bot に関する記事を下に置きます) 
- internet-explorer-microsoft-edge (IE または Edge に関する記事を下に置きます)
- web-apps (IIS に関する記事を下に置きます)

それぞれ自分が書く記事に合わせて保存してください。

今回の例としては IIS の FREBDump ですので、web-apps 以下に frebdump.md という記事を作成します。

![](./how-to-publish-your-article/how-to-publish-your-article_2021-05-16-22-53-47.png)

## マークダウンのシンタックスについて

markdown についてはインターネット上に情報がたくさんありますため探していただけると幸いです。
- https://keijirotanabe.github.io/blog/2017/02/04/markdown/
- https://photo-tea.com/p/hexo-markdown-notation/ など

Ctrl + shift + P でコマンドパレットを開き、\[Open Preview to the Side\] を実行すると、自分のマークダウンファイルのプレビューを右側に表示できます。

こちらを見ながら作業することをおすすめします。

![](./how-to-publish-your-article/how-to-publish-your-article_2021-05-17-22-07-00.png)

## 記事作成の際の注意点について

### 注意点

- 画像はファイル名のフォルダをマークダウンと同じ階層に作成する
- マークダウン中の画像のファイルのパスは ./\<markdown 名\>/<画像ファイル名>.png など相対パスにする
- 画像のファイル名は必ず英数字のみにする
- ヘッダーのタグや作成日を適切に設定する

### アクセシビリティ観点

- MDのタイトルは小文字、文字間はハイフンでつなぐ (例: 正 ie-mode-faq   誤 ie-mode-FAQ, IEModeFaq)
- ピクチャの名前は \!\[\<説明書き\>\]\(\<リンク\>\)  のような感じで説明書きをちゃんと書いておく

昔のブログ作成との違い:

- フッター の免責事項を消す (今のデザインだと自動で追加されるので)

### 画像について

もし画像を記事内に差し込む場合は、記事のファイル名と同じフォルダーを作成し、その中に画像ファイルの格納をお願いします。

![](./how-to-publish-your-article/how-to-publish-your-article_2021-05-17-22-11-51.png)

仮に frebdump.md に使用する画像を登録したいなら、その同一の階層に frebdump という同一のファイル名を作成し、その下に frebdump-pic.png などの形で画像を保存します。

また、記事に埋め込むときは下記のように記載します。
\!\[\<説明文\>\]\(./frebdump/frebdump-pic.png)

![](./how-to-publish-your-article/how-to-publish-your-article_2021-05-16-23-21-04.png)

*画像の注釈ですが、本当はもう少しどういう意味の図なのかを示す文言の方がよいですね。例として、以下のページの注釈はとてもよいです。*

https://jpdsi.github.io/blog/web-apps/GrpcChatOnAspNetCore/ より:

![](./how-to-publish-your-article/how-to-publish-your-article_2021-05-18-10-49-48.png)


**画像のファイル名は英数字とハイフンやアンダーバーなどの一部特殊文字のみにする必要があります。**

### ヘッダーについて

記事の先頭には必ず下記の形式で記事に関する情報の埋め込みをする必要があります。

```
	title: 記事のタイトル
	date: 日付 (例 : 2019-12-23)
	tags: 
	  - タグ
	  - キーワード的なもの
  - キーワード的なもの
```

- title: には日本語、それがページのトップのタイトルになります。
- date: は公開日を設定してください。
- tags: 最初のタグは現在下記の 6 種類のいずれかを設定してください。	キーワード的なものは自由に複数設定いただいて問題ないです。

```	
    - Azure Bot Service
    - Internet Information Services
    - ASP.NET
    - ASP.NET Core
    - Internet Explorer
    - Microsoft Edge

```

ここで設定した内容がブログの下記のところに反映されます。

![](./how-to-publish-your-article/how-to-publish-your-article_2021-05-17-22-11-09.png)

### アクセシビリティについて

画像の説明書きは日本語で "~の説明画像"など日本語で記述したほうが好ましいです。

```
× ![](./frebdump/iis-manager-freb-icon.png)

○ ![IIS Manager での失敗した要求トレースのアイコンの説明画像](./frebdump/iis-manager-freb-icon.png)
```

**※注意点として、画像のパスは日本語にしないでください。記事生成時に現時点ではパスの日本語は解釈できないので画像がキチンと反映されません。**

### 命名規則について

またマークダウンの名前は frebdump.md や ie-mode-faq などのように、**文字は小文字**で**単語同士をハイフン '-' でつなぐようにしてください。**

※今までのブログ記事では形式がバラバラですが、すでにお客様にご紹介していてこのマークダウンの名前が URL リンクにも使われる観点から修正しないことにしています。これから先のブログについてはすべてマークダウンの名前の命名規則に従ってください。

### フッターについて

昔の記事では、以下のようにフッターを記述していましたが、今のデザインでは自動的にフッターが追加されます。なので書かなくて結構です。

(config.yaml の disclaimer: で指定した文言が自動で各記事に追加されます。)

```
---
なお、本ブログは弊社の公式見解ではなく、予告なく変更される場合があります。
もし公式な見解が必要な場合は、弊社ドキュメント (https://docs.microsoft.com/ や https://support.microsoft.com) をご参照いただく、もしくは私共サポートまでお問い合わせください。
```

### その他

ブログの公開までいろいろ詰まった！ そんな時は [If you stack with problems](https://github.com/jpdsi/blog/wiki/if-you-stack-with-problems) をご確認ください。

ブログをもっと楽に書きたい！ そんなときは [How to make VSCode comfortable](https://github.com/jpdsi/blog/wiki/how-to-make-vscode-comfortable) をご確認ください。

## 記事の確認

記事を書き終えたら、ローカル環境で記事が問題ないか確認します。

/blog の階層に戻り、そこから docker compose up を行います。

```
docker compose up
```

そうすると、自動的にローカル環境にブログを作成します。

![](./how-to-publish-your-article/how-to-publish-your-article_2021-05-17-01-04-14.png)

そうすると、http://localhost:4000 にアクセスして記事を確認できます。
URL を ctrl + click でアクセスします。

![](./how-to-publish-your-article/how-to-publish-your-article_2021-05-17-01-05-52.png)

Read more で記事を確認します。

![](./how-to-publish-your-article/how-to-publish-your-article_2021-05-17-01-11-54.png)

問題なく表示されました。Discliamer も最後についているので良さそうです。

![](./how-to-publish-your-article/how-to-publish-your-article_2021-05-17-01-12-28.png)

VSCode の Terminal 上で Ctrl + C を押して、 docker を終了させます。

もしこの時点で修正を加えたい場合は、この状態でローカルレポジトリにある記事を編集してください。

F5 で localhost 上のサーバーをリロードすれば、記事が更新されます。

## 作成した記事をコミット

記事を書き終えたら自分の成果を git に反映させます。
現在は自分用のブランチにいることを確認します。

.git がある /blog のフォルダパスまで戻り git branch で確認します。
※ もし main にいる場合は必ず自分のブランチにチェックアウトしてください。(git checkout -b \<branch name\>)

```
git branch
```

![](./how-to-publish-your-article/how-to-publish-your-article_2021-05-17-00-04-55.png)

git status コマンドで clone してきたファイルと現在の差分を検出します。

```
git status
```

![](./how-to-publish-your-article/how-to-publish-your-article_2021-05-17-00-13-10.png)

今回の例だと、frebdump.md と画像をいくつか新しく足したので正しそうです。

git add . と git commit -m "コメント" によってコミットを行います。

```
PS C:\Users\akshoji\Documents\blog> git add .
PS C:\Users\akshoji\Documents\blog> git commit -m "added frebdump article"
```

![](./how-to-publish-your-article/how-to-publish-your-article_2021-05-17-00-14-57.png)


git はコミットによって、バージョンを管理しています。コミット = git で管理するファイルの状態を確定する行為だと思ってください。
この場合ですと、clone してきた時には誰かの最新のコミットが存在していましたが、自分が今回コミットしたことにより、その最新が自分のコミットになります。

実際に git log コマンドで確認すると、
自分のコミットが一番上にあることがわかります。 HEAD → <ブランチ名> として自分のブランチが HEAD つまり先頭ですよと書いてあります。

```
git log
```

![](./how-to-publish-your-article/how-to-publish-your-article_2021-05-17-00-20-27.png)

(git add . とは git によって差分を検知するファイルに . (カレントフォルダ以下)の違いをすべて入れますということを意味します。つまりコミット時にちゃんと差分として自分が作った frebdump.md などを記録するようにするために git add . を行っているのです。)

※ 重要なのは差分を検知するように まずは git add で書いた物を git に認識させ、その上でコミットすることです。 git add しない状態で git commit しても差分として認識されませんので、以下の様に「なんもないよ」と git に言われてしまいます。

![](./how-to-publish-your-article/how-to-publish-your-article_2021-05-17-00-26-44.png)


さて、git add . / git commit -m "コメント" によって、自分が書いた記事をローカルレポジトリに確かに記録することができました。

次はこのローカルレポジトリの内容をリモートレポジトリ、つまり github 側にも反映させます。 それが git push です。

### VSCode の GUI からコミットする場合

コマンドでコミットするのに不安がある場合は、以下の手順を行ってください。

作成＆変更内容は、まず手元のローカル環境上に対して変更としてコミットし、その後 GitHub 環境へプッシュする必要があります。

Visual Studio Code 上で [ソース管理] を開き、変更した内容について念のため確認します

![](./how-to-publish-your-article/how-to-publish-your-article_2021-05-17-22-22-35.png)

右上に表示されている [・・・] をクリックして、[すべてコミット] をクリックします

![](./how-to-publish-your-article/how-to-publish-your-article_2021-05-17-22-22-54.png)

下記のようなメッセージが表示された場合には [はい] を選択いただいて問題ありません。(※これは add されていないのですべて git add して、その後コミットするのと同意です)

![](./how-to-publish-your-article/how-to-publish-your-article_2021-05-17-22-23-10.png)

メッセージを入力して [Enter] キーを押下します (ここで入力された内容が GitHub にプッシュした場合に反映されます)

![](./how-to-publish-your-article/how-to-publish-your-article_2021-05-17-22-24-03.png)

コミット時にユーザー名の登録がないなどのエラーが発生した場合は、ターミナルで下記のように登録してみてください。

![](./how-to-publish-your-article/how-to-publish-your-article_2021-05-17-22-24-17.png)

以下の様にコマンドを実行してください。

## コミットを push してリモートレポジトリに反映させる

```
git push origin <branch名>

e.g. git push origin iis-frebdump-akshoji
```

(もし現在のブランチがわからない場合は git branch で確認してください。)

![](./how-to-publish-your-article/how-to-publish-your-article_2021-05-17-00-28-40.png)

注意点として、main には絶対にプッシュしないでください。
main にプッシュすると添削を待たずに自動的に記事が公開されます。

ここまでできたらあとは main に取り込むようにお願いするべく pull request を生成します。

画像の赤枠の URL を ctrl + click します。

![](./how-to-publish-your-article/how-to-publish-your-article_2021-05-17-00-45-26.png)

そうすると Open a pull request と出るので、自分のブランチから main にちゃんと向けられているか、添削してほしい人を Reviewer や Assignees に登録されているか、などを確認して Create pull request を送ります。

![](./how-to-publish-your-article/how-to-publish-your-article_2021-05-17-00-55-03.png)

これで終了です！
添削や書き直しが要求された場合は、Reviewer の言う通りにローカルレポジトリを修正し、git add . / git commit -m "\< comment \>" をして再度 push を行い、pull request を送ってください。

pull request が merge され main のブランチに自分の記事が記録されると、github action によって 1 分ほど待てば自動的に記事が https://jpdsi.github.io/blog に投稿されます。

### VSCode の GUI で push するには

プッシュは、GUI からはコミットしたときと同様に、右上に表示されている [・・・] をクリックして、[プッシュ] をクリックします

![](./how-to-publish-your-article/how-to-publish-your-article_2021-05-17-22-26-14.png)
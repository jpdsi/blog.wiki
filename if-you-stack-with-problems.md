# 目次<!-- omit in toc -->

- [h1ヘッダーが記事から消えてしまう](#h1ヘッダーが記事から消えてしまう)
- [画像が VSCode では見れるけど、Docker compose up した時に見れない](#画像が-VSCode-では見れるけど-Docker-compose-up-した時に見れない)
- [docker compose up した後にローカルのマークダウンファイルをいじっても反映される？](#docker-compose-up-した後にローカルのマークダウンファイルをいじっても反映される)
- [docker compose up するときにこんなエラーが出たんだけど](#docker-compose-up-するときにこんなエラーが出たんだけど)
- [blog を main に push したけど GithubPages でずっと 404 が表示される](#blog-を-main-に-push-したけど-GithubPages-でずっと-404-が表示される)
- [docker compose up しようとしたら、open //./pipe/docker_engine: The system cannot find the file specified. が出た。](#docker-compose-up-しようとしたら-open-pipe-docker-engine-The-system-cannot-find-the-file-specified-が出た)
- [ブランチ作業中に github の方に誰かが push したので作業ブランチが古くなっちゃった](#ブランチ作業中に-github-の方に誰かが-push-したので作業ブランチが古くなっちゃった)
- [docker compose up で npx gulp で npm ERR! が出た](#docker-compose-up-で-npx-gulp-で-npm-ERR-が出た)

## h1ヘッダーが記事から消えてしまう

記事のジェネレートをする過程で \# \<h1 header\> のようなヘッダーはなくなるようになっています。  
ヘッダーを使いたい場合は \#\# \<h2 header\> から使用してください。  

## 画像が VSCode では見れるけど、Docker compose up した時に見れない

画像の名前に日本語を使っていたりしませんか？  
画像のファイル名は英数字とハイフンやアンダーバーなどの一部特殊文字のみにする必要があります。

## docker compose up した後にローカルのマークダウンファイルをいじっても反映される？

されます。いじったあとにリロードすればOKです。

※ 2021-05-23 時点だと Windows の VSCode から実行する場合は docker compose down して一回止め、 docker compose up しないと反映されないようです。 

## docker compose up するときにこんなエラーが出たんだけど

```
Error response from daemon: invalid mount config for type "bind": bind source path does not exist: <path to your blog>/blog/scaffolds
```

Windows なら C: ドライブ以外にブログフォルダをおいていませんか？ D: ドライブ のSDカードで作業していたらこんなエラーが出たという事例がありましたので、ご参考ください。

## blog を main に push したけど GithubPages でずっと 404 が表示される

root: /blog を /blog/ としていたら 404 で記事が反映されませんでした。

_config.yaml には以下のようにしてください。

```
○ root: /blog
× root: /blog/
```

## docker compose up しようとしたら、open //./pipe/docker_engine: The system cannot find the file specified. が出た。

```
docker compose up
error during connect: This error may indicate that the docker daemon is not running.: Get "http://%2F%2F.%2Fpipe%2Fdocker_engine/v1.24/containers/json?all=1&filters=%7B%22label%22%3A%7B%22com.docker.compose.project%3Dblog%22%3Atrue%7D%7D&limit=0": open //./pipe/docker_engine: The system cannot find the file specified.
```

Windows にインストールした Docker のアプリを起動してみてください。

以下抜粋です。
https://github.com/docker/for-win/issues/1738

```
This is general connectivity error to the service. Most likely related to desktop app not being running. So make sure it's in the tray icon up and running, otherwise restart it. Otherwise, check the firewall and antivirus for any block rules.
```

## ブランチ作業中に github の方に誰かが push したので作業ブランチが古くなっちゃった

```
git fetch origin
git merge origin/main
```

を実行してください。

## docker compose up で npx gulp で npm ERR! が出た

```
blog_1  | [07:23:49] 'watchFiles' errored after 1.01 s
blog_1  | [07:23:49] Error: no parsers registered for: "](."
blog_1  |     at parse (/blog/node_modules/snapdragon/lib/parser.js:473:15)
blog_1  |     at Parser.parse (/blog/node_modules/snapdragon/lib/parser.js:477:24)
blog_1  |     at Snapdragon.parse (/blog/node_modules/snapdragon/index.js:122:28)
blog_1  |     at Snapdragon.<anonymous> (/blog/node_modules/braces/lib/braces.js:40:45)
blog_1  |     at Braces.parse (/blog/node_modules/braces/lib/braces.js:66:26)
blog_1  |     at Braces.expand (/blog/node_modules/braces/lib/braces.js:87:18)
blog_1  |     at create (/blog/node_modules/braces/index.js:142:15)
blog_1  |     at memoize (/blog/node_modules/braces/index.js:298:13)
blog_1  |     at Function.braces.create (/blog/node_modules/braces/index.js:165:10)
blog_1  |     at Function.braces.expand (/blog/node_modules/braces/index.js:81:17)
blog_1  |     at getDirParts (/blog/node_modules/chokidar/index.js:435:31)
blog_1  |     at FSWatcher.<anonymous> (/blog/node_modules/chokidar/index.js:452:24)
blog_1  |     at /blog/node_modules/readdirp/readdirp.js:220:72
blog_1  |     at Array.filter (<anonymous>)
blog_1  | npm ERR! code ELIFECYCLE
blog_1  | npm ERR! errno 1
blog_1  | npm ERR! blog-build-tools@0.1.2 start: `npx gulp`
blog_1  | npm ERR! Exit status 1
blog_1  | npm ERR!
blog_1  | npm ERR! Failed at the blog-build-tools@0.1.2 start script.
blog_1  | npm ERR! This is probably not a problem with npm. There is likely additional logging output above.
blog_1  |
blog_1  | npm ERR! A complete log of this run can be found in:
blog_1  | npm ERR!     /root/.npm/_logs/2021-05-22T07_23_49_967Z-debug.log
blog_1 exited with code 1
```

なんかの拍子にフォルダに ![] とかがついてました。。。
フォルダやファイルの命名規則は注意が必要です。

![](./if-you-stack-with-problems/if-you-stack-with-problems_2021-05-24-02-56-57.png)
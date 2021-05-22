# 目次<!-- omit in toc -->

- [画像が VSCode では見れるけど、Docker compose up した時に見れない](#%E7%94%BB%E5%83%8F%E3%81%8C-VSCode-%E3%81%A7%E3%81%AF%E8%A6%8B%E3%82%8C%E3%82%8B%E3%81%91%E3%81%A9Docker-compose-up-%E3%81%97%E3%81%9F%E6%99%82%E3%81%AB%E8%A6%8B%E3%82%8C%E3%81%AA%E3%81%84)
- [docker compose up した後にローカルのマークダウンファイルをいじっても反映される？](#docker-compose-up-%E3%81%97%E3%81%9F%E5%BE%8C%E3%81%AB%E3%83%AD%E3%83%BC%E3%82%AB%E3%83%AB%E3%81%AE%E3%83%9E%E3%83%BC%E3%82%AF%E3%83%80%E3%82%A6%E3%83%B3%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%82%92%E3%81%84%E3%81%98%E3%81%A3%E3%81%A6%E3%82%82%E5%8F%8D%E6%98%A0%E3%81%95%E3%82%8C%E3%82%8B)
- [docker compose up するときにこんなエラーが出たんだけど](#docker-compose-up-%E3%81%99%E3%82%8B%E3%81%A8%E3%81%8D%E3%81%AB%E3%81%93%E3%82%93%E3%81%AA%E3%82%A8%E3%83%A9%E3%83%BC%E3%81%8C%E5%87%BA%E3%81%9F%E3%82%93%E3%81%A0%E3%81%91%E3%81%A9)
- [blog を main に push したけど GithubPages でずっと 404 が表示される](#blog-%E3%82%92-main-%E3%81%AB-push-%E3%81%97%E3%81%9F%E3%81%91%E3%81%A9-GithubPages-%E3%81%A7%E3%81%9A%E3%81%A3%E3%81%A8-404-%E3%81%8C%E8%A1%A8%E7%A4%BA%E3%81%95%E3%82%8C%E3%82%8B)
- [docker compose up しようとしたら、open //./pipe/docker_engine: The system cannot find the file specified. が出た。](#docker-compose-up-%E3%81%97%E3%82%88%E3%81%86%E3%81%A8%E3%81%97%E3%81%9F%E3%82%89open-pipedockerengine-The-system-cannot-find-the-file-specified-%E3%81%8C%E5%87%BA%E3%81%9F)
- [ブランチ作業中に github の方に誰かが push したので作業ブランチが古くなっちゃった](#%E3%83%96%E3%83%A9%E3%83%B3%E3%83%81%E4%BD%9C%E6%A5%AD%E4%B8%AD%E3%81%AB-github-%E3%81%AE%E6%96%B9%E3%81%AB%E8%AA%B0%E3%81%8B%E3%81%8C-push-%E3%81%97%E3%81%9F%E3%81%AE%E3%81%A7%E4%BD%9C%E6%A5%AD%E3%83%96%E3%83%A9%E3%83%B3%E3%83%81%E3%81%8C%E5%8F%A4%E3%81%8F%E3%81%AA%E3%81%A3%E3%81%A1%E3%82%83%E3%81%A3%E3%81%9F)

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

# FAQ

## docker compose up した後にローカルのマークダウンファイルをいじっても反映される？

されます。いじったあとにリロードすればOKです。

## docker compose up するときにこんなエラーが出たんだけど

```
Error response from daemon: invalid mount config for type "bind": bind source path does not exist: /run/desktop/mnt/host/d/Blog/blog2/blog/scaffolds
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
git merge origin/master
```

を実行してください。
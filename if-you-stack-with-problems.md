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
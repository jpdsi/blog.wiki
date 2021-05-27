# 目次<!-- omit in toc -->

- [前提条件](#%E5%89%8D%E6%8F%90%E6%9D%A1%E4%BB%B6)
- [1. レビュー時のローカル動作確認の手順](#1-%E3%83%AC%E3%83%93%E3%83%A5%E3%83%BC%E6%99%82%E3%81%AE%E3%83%AD%E3%83%BC%E3%82%AB%E3%83%AB%E5%8B%95%E4%BD%9C%E7%A2%BA%E8%AA%8D%E3%81%AE%E6%89%8B%E9%A0%86)
- [2. GitHub 上のレビュー手順](#2-GitHub-%E4%B8%8A%E3%81%AE%E3%83%AC%E3%83%93%E3%83%A5%E3%83%BC%E6%89%8B%E9%A0%86)
  - [事前手順](#%E4%BA%8B%E5%89%8D%E6%89%8B%E9%A0%86)
  - [A. 修正してほしいレビューコメントがある場合](#A-%E4%BF%AE%E6%AD%A3%E3%81%97%E3%81%A6%E3%81%BB%E3%81%97%E3%81%84%E3%83%AC%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B3%E3%83%A1%E3%83%B3%E3%83%88%E3%81%8C%E3%81%82%E3%82%8B%E5%A0%B4%E5%90%88)
  - [B. 修正はなく LGTM の場合](#B-%E4%BF%AE%E6%AD%A3%E3%81%AF%E3%81%AA%E3%81%8F-LGTM-%E3%81%AE%E5%A0%B4%E5%90%88)
  - [記事作成者がレビューコメントを受けた後](#%E8%A8%98%E4%BA%8B%E4%BD%9C%E6%88%90%E8%80%85%E3%81%8C%E3%83%AC%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B3%E3%83%A1%E3%83%B3%E3%83%88%E3%82%92%E5%8F%97%E3%81%91%E3%81%9F%E5%BE%8C)

# 前提条件

- Blog 記事作成者より Pull request のレビュアーにアサインされている
- [ローカルで動作確認ができる状態である](https://github.com/jpdsi/blog/wiki/how-to-publish-your-article#%E8%A8%98%E4%BA%8B%E4%BD%9C%E6%88%90%E6%89%8B%E9%A0%86)
- [ローカルで最新のリポジトリの状態になっている](https://github.com/jpdsi/blog/wiki/if-you-stack-with-problems#%E3%83%96%E3%83%A9%E3%83%B3%E3%83%81%E4%BD%9C%E6%A5%AD%E4%B8%AD%E3%81%AB-github-%E3%81%AE%E6%96%B9%E3%81%AB%E8%AA%B0%E3%81%8B%E3%81%8C-push-%E3%81%97%E3%81%9F%E3%81%AE%E3%81%A7%E4%BD%9C%E6%A5%AD%E3%83%96%E3%83%A9%E3%83%B3%E3%83%81%E3%81%8C%E5%8F%A4%E3%81%8F%E3%81%AA%E3%81%A3%E3%81%A1%E3%82%83%E3%81%A3%E3%81%9F)

# 1. レビュー時のローカル動作確認の手順

1. docker compose up で実行する前に該当の Pull Request のブランチに切り替えます。

例) origin/frebdump のリモートブランチに切り替える場合

```
git checkout remotes/origin/frebdump
```

2. docker compose up を実行し、該当ブランチでの動作確認します。


# 2. GitHub 上のレビュー手順

## 事前手順

1. アサインされている Pull Requests のページに飛びます。

2. Add your review でレビューを開始します。A または B に状況に応じて進んでください。

![Add your review ボタン](./how-to-review-article/how-to-review-article_2021-05-26-20-42-39.png)

## A. 修正してほしいレビューコメントがある場合

1. コメントを入れたい行にカーソルを合わせて + の記号を押します。
![レビューコメント](./how-to-review-article/how-to-review-article_2021-05-26-20-43-56.png)

2. レビューコメントを入れ、"Start a review" ボタンを押し、3 を繰り返し複数のレビューコメントを入れます。

5. Review changes ボタンを開き、[Request changes] を押し、[Submit changes] を押します。
(修正依頼というよりはディスカッションしたいポイントがあるのみだった場合は Comment を選択します。)

![Request changes](./how-to-review-article/how-to-review-article_2021-05-26-20-56-04.png)

## B. 修正はなく LGTM の場合
コメントを残しつつ、Approve を選択し、[Submit changes] を押します。
![Approve](./how-to-review-article/how-to-review-article_2021-05-26-20-57-44.png)


## 記事作成者がレビューコメントを受けた後

コメントを確認しつつ、再度手元のブランチで修正を行います。 (もし相手がブランチにコミットしていた場合は、git pull してください)
修正後、git push origin \<branch\> で再度プッシュすると、自動的にプルリクのコミットが新しくなります。


![](./how-to-review-article/how-to-review-article_2021-05-27-15-58-02.png)

再度、assignees や reviewer に確認をお願いしましょう。

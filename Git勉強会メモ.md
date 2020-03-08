## 第一弾
git pullなどのコマンド

ブランチについて

### 環境構築(ターミナル、エディタ)

参考：https://twitter.com/mightysosuke32/status/1231829784881090566?s=20

1. ターミナル

https://qiita.com/iwaseasahi/items/28f84db949fe26c74c77

`iceberg`
https://qiita.com/kinchiki/items/57e9391128d07819c321

`prezto`
https://qiita.com/rocca0504/items/2457c9d44988645e04a7

2. エディタ

https://qiita.com/sensuikan1973/items/74cf5383c02dbcd82234

### よく使うコマンドについて
メモ　よく使うコマンドと、オプションを説明し、エイリアスも作れたら作る

```zsh
$ git init
$ git add
$ git commit
$ git push
$ git log
$ git log --oneline
$ git status
$ git branch hoge
$ git branch
$ git checkout hoge
$ git checkout -b hoge
$ git stash
$ git stash list
$ git stash apply stash@{1}
$ git stash save
$ git stash save -u
$ git stash drop stash@{1}
$ git stash clear
```



### ブランチについて

エイリアスの設定

## 第二弾
git flowとissue管理

第一弾が出来たら、`git clone`でリポジトリ作成方式に変更
`git pull` もここで説明
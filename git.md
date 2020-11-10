# 事前準備
1. [ホームページのリポジトリ](https://github.com/YokoyamaLab/YokoyamaLab.github.io)をクローンする<br>
→既存のリモートリポジトリをローカルリポジトリ(自分のPC)に複製する

```
$ git clone <リモートリポジトリのURL>

例) ホームページのリポジトリの場合
$ git clone https://github.com/YokoyamaLab/YokoyamaLab.github.io
```

(オプション) VSCodeの拡張機能Markdown Preview Enhancedをインストールし，有効にする．<br>
<br>
![image](https://user-images.githubusercontent.com/38425740/82271591-2fe5b380-99b3-11ea-8507-7f510977441d.png)

# 記事を作成・更新する
## Gitが動作するコンソール上で
1. ブランチを作成し，そのブランチにチェックアウト(移動)する<br>
→ブランチ名は，作成する記事名にする
```
# 2コマンド
$ git branch <ブランチ名> // ブランチ作成
$ git checkout <ブランチ名> // 指定したブランチに移動

# ワンライナー
$ git checkout -b <ブランチ名>

例) ゼミ合宿の記事を書く場合
$ git checkout -b seminar-camp
```

(オプション) ローカルおよびリモートブランチの一覧を表示<br>
→現在自分がいるブランチにはブランチ名の前に*がつく
```
# ローカルブランチのみ
$ git branch

# リモートブランチを含めた全ブランチ
$ git branch -a
```
## 自分のエディタ上で
2. 記事の更新・編集作業をする([[新しい記事の作成方法]])<br>

(オプション) Markdownファイルの編集を確認したい場合，適宜Markdown Preview Enhancedを使う(ctrl + shift + Pでコマンドパレットを表示し，Open Previewを選択)
![image](https://user-images.githubusercontent.com/38425740/82271802-c31ee900-99b3-11ea-901b-160d230352c3.png)

## Gitが動作するコンソール上で
3. ステージング(インデックスに登録)を行う
```
# オプション(ローカルリポジトリの更新点を確認する)
$ git status

# ステージングコマンド
$ git add <ファイル名>

例) README.mdのステージングを行う場合
$ git add README.md

例) 更新した全ファイルのステージングを行う場合
$ git add .
```
4. ローカルリポジトリに変更内容(リビジョン)をコミットする<br>
→コミットメッセージはできるだけ**英語**で書く
```
$ git commit -m <コミットメッセージ>

例) 新しいブログ記事を追加するとき
$ git commit -m 'add new blog post'
```

(Tips) 3 + 4を同時に行う
```
$ git add . && git commit -m 'add new blog post'
```

(オプション) コミット履歴を確認する．
```
$ git log
```

5. ローカルリポジトリの変更をリモートリポジトリにプッシュする
```
$ git push origin <自分のいるローカルブランチ名>

例) ローカルブランチseminar-campにいるとき
$ git push origin seminar-camp
```

## GitHub上で
6. プルリクエスト(PR)を送る<br>
→自分があげたリモートリポジトリに対する変更をリモートリポジトリのmasterブランチに取り込んでくれるように許可を求める作業<br>
→ここでは，プルリクがマージされたら，ホームページの記事が更新される(ローカルの作業ブランチでの変更がリモートのmasterブランチに変更が取り込まれる)

6.1 PRを発行する<br> 
<img width="759" alt="PR1" src="https://user-images.githubusercontent.com/38425740/63760165-c4762600-c8f9-11e9-9f9d-def3c9de5aab.PNG">
<img width="781" alt="PR2" src="https://user-images.githubusercontent.com/38425740/63760166-c4762600-c8f9-11e9-836a-150060997839.PNG">
<img width="786" alt="PR3" src="https://user-images.githubusercontent.com/38425740/63760167-c50ebc80-c8f9-11e9-8ab2-31b5dd879795.PNG">

6.2 PRをマージする<br>
<img width="804" alt="PR4" src="https://user-images.githubusercontent.com/38425740/63760168-c50ebc80-c8f9-11e9-8909-15ce191b5df5.PNG">
<img width="563" alt="PR5" src="https://user-images.githubusercontent.com/38425740/63760170-c50ebc80-c8f9-11e9-9bb7-f8b110890461.PNG">

6.3 今回のプッシュで自動的に作成されたリモートブランチは不要なので削除する
<img width="588" alt="PR6" src="https://user-images.githubusercontent.com/38425740/63760171-c50ebc80-c8f9-11e9-9441-9df44feb891f.PNG">

## Gitが動作するコンソール上で
7. 最新のリモートリポジトリの状態(リモートのmasterブランチ)をローカルリポジトリ(ローカルのmasterブランチ)に取り込む
```
# masterブランチにチェックアウトする
$ git checkout master

パターン1
# フェッチする(リモートリポジトリの最新の履歴を取得する)
$ git fetch

# マージする(実際にリモートのmasterブランチをローカルのmasterブランチに取り込む)
$ git merge origin/master

パターン2
# プルする(フェッチとマージを一度に行う)
$ git pull origin master
```

(オプション) ローカルリポジトリとフェッチしたリモートリポジトリ(起点)との差分を表示
```
$ git diff origin/master
```

8. 更新作業で使った不要なローカルブランチを削除する
```
$ git branch -d <ブランチ名>

例) ゼミ合宿の記事の作成に使ったローカルブランチを削除する
$ git branch -d seminar-camp
```

## Teams上で
9. 複数人チャットのホームページ係でページ更新を報告する
10. 他のメンバーは7を行って，自分のローカルリポジトリ(masterブランチ)を最新の状態にする
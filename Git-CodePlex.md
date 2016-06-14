## 手動での手順
### 初期設定
- CodePlex でプロジェクトを作成する
- 作業フォルダーを作成する :
  - Git Shell を起動する
  - git clone https://git01.codeplex.com/sakapongit1 SakaponGit1
  - (初回はユーザー名とパスワードを対話形式で入力)

### ファイルの更新
- ファイルを作業フォルダーにコピーする
- リポジトリにプッシュする :
  - Git Shell を起動する

```
cd SakaponGit1
git add --all .
git commit -m "Auto copy."
git push -u origin master
```

## バッチ化
### 初期設定

### ファイルの更新
- TFS からファイルを取得する
- 「.git」から始まるフォルダー・ファイルを削除しないように注意する
- ユーザー名とパスワードは毎回入力する

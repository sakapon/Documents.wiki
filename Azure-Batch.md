Azure Batch の検証はいったん頓挫した。

### サンプル
- [BatchTaskConsole](https://github.com/sakapon/Samples-2016/tree/master/AzureBatchSample/BatchTaskConsole)

### 作成手順
- ストレージ
- Batch アカウント

### 追加手順
- アプリケーション
- プール
  - ノード: 1
- ジョブ
- タスク
  - アプリケーションを設定
  - コマンド: `cmd /c BatchTaskConsole.exe`

### 参照
- [Azure Portal を使用して Azure Batch アカウントを作成する](https://azure.microsoft.com/ja-jp/documentation/articles/batch-account-create-portal/)
- [.NET 向け Azure Batch ライブラリの概要](https://azure.microsoft.com/ja-jp/documentation/articles/batch-dotnet-get-started/)
  - このチュートリアルの通りに実施するしかない？

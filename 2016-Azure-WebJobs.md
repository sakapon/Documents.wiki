[Azure Web ジョブでバッチを実行する](https://sakapon.wordpress.com/2016/10/03/azure-webjobs-batch/)の補足です。

### 素数を求める時間
#### CPU 利用率 100%
- 1-10000000: 30秒
- 1-30000000: 5分

#### Sleep Level: 100
- 1-10000000: 4分
- 1-30000000: 15分

### 調査済み
- Azure WebJobs SDK は、Web App 以外からでも実行できる
- 定期的なジョブを分単位で構成する場合、有料
  - 無料で使うのであれば、最低でも 1 時間の間隔

### 未検証
- 定期的なジョブの数の制限
- WEBJOBS_IDLE_TIMEOUT を設定しても変わらない？
- WEBJOBS_IDLE_TIMEOUT の既定値は？

### 参照
- [Azure WebJob timeout configuration settings](http://stackoverflow.com/questions/26596968/azure-webjob-timeout-configuration-settings)

- [Code First Migrations](http://msdn.microsoft.com/en-us/data/jj591621)
- [Entity Framework 6 での Code First の 優れた機能](http://msdn.microsoft.com/ja-jp/magazine/dn519921.aspx)

### 手順

```
Enable-Migrations
Add-Migration AddProp1
Update-Database
Update-Database -TargetMigration:InitialCreate
```

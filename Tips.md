[たまに利用する .NET Tips 集](https://sakapon.wordpress.com/2011/05/23/tips/)

### Visual Studio の置換で正規表現
#### ArgumentNullException
- 検索する文字列: `ArgumentNullException\("(\w+)"\)`
- 置換後の文字列: `ArgumentNullException(nameof($1))`

### OS の文字コード

```
chcp 65001
```

### csc.exe
DLL の参照

```
csc.exe ZipRelease.cs /reference:System.IO.Compression.FileSystem.dll
```

### MSBuild
.NET Framework の MSBuild

```
"C:\Windows\Microsoft.NET\Framework\v4.0.30319\MSBuild.exe"
```

Visual Studio 2015 で使用される MSBuild

```
"C:\Program Files (x86)\MSBuild\14.0\Bin\MSBuild.exe"
```

### デバッガーのブレーク抑止
デバッガーのステップインの動作に差はなさそう。

- `[DebuggerStepThrough]`: デバッガーのステップインを抑止。コード カバレッジは対象。
- `[DebuggerHidden]`: デバッガーが無視。コード カバレッジも対象外。
- `[DebuggerNonUserCode]`: ユーザーのコードではない。コード カバレッジ対象外。

### Windows 10 インストーラー
- x86 3GB
- x64 3GB
- 両方 6GB
- リカバリ 8GB

### Lync
- [取引先などの外部ユーザーを Lync オンライン会議に招待する](http://community.office365.com/ja-jp/b/office_365_buzz/archive/2013/10/26/inviting-external-users-to-lync-meeting-2003.aspx)
- [Lync 2013 で社外のLync会議に参加したい](http://snow-white.cocolog-nifty.com/first/2013/06/lync-2013-lync-.html)

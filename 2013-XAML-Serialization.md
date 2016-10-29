[XAML へのシリアライズ (その 1)](https://sakapon.wordpress.com/2013/08/25/xaml-serialization1/)、[XAML へのシリアライズ (その 2)](https://sakapon.wordpress.com/2013/08/26/xaml-serialization2/) の補足です。

### 関連する属性？
- Bindable
- DefaultBindingProperty
- DefaultProperty
- DefaultEvent

### 調査項目
- 添付プロパティ →不可
- コンストラクターではなく、set で初期値を与えられるようにする
- System.Int32 オブジェクトなどをルートとしてシリアル化することも可能である。
- DependencyObject を継承する必要があるか
- カスタム コレクション型
- プロパティが Type 型の場合
- x:Name 属性によりコード ビハインドからアクセスできるか？
- Resource の利用

## WPF で 3D オブジェクトを表示する

WPF の 3D グラフィックスの機能を使って、3D オブジェクトを表示してみます。
ここでは、XAML でさいころのような立方体を描画することを目指します。

図

先に XAML を示します。この後に簡単な説明が続きます。

3D オブジェクトを描画するには、まず Viewport3D を配置し、その中に次のものを配置します。

- カメラ
  - PerspectiveCamera を使うと、遠近感が出ます。Viewport3D.Camera プロパティに指定します。
- 照明
  - AmbientLight を使うと、影がなく、一様にオブジェクトが表示されます。通常のオブジェクトと同様に、Viewport3D.Children にモデルとして追加します。
- オブジェクト
  - 主に ModelVisual3D として定義し、Viewport3D.Children に追加します。

**参照**  
[3-D グラフィックスの概要](https://msdn.microsoft.com/ja-jp/library/ms747437.aspx)  
[3-D 変換の概要](https://msdn.microsoft.com/ja-jp/library/ms753347.aspx)

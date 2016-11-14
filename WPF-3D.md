## WPF で 3D オブジェクトを表示する

WPF の 3D グラフィックスの機能を使って、3D オブジェクトを表示してみます。
ここでは、XAML でさいころのような立方体を描画することを目指します。

図

先に XAML を示します。この後に簡単な説明が続きます。

[gist bdec458e3e528ef85ae37aed68d3cd31]

3D オブジェクトを描画するには、まず Viewport3D を配置し、その中に次のものを配置します。

- カメラ
  - PerspectiveCamera を使うと、遠近感が出ます。Viewport3D.Camera プロパティに指定します。
- 照明
  - AmbientLight を使うと、影がなく、一様にオブジェクトが表示されます。通常のオブジェクトと同様に、Viewport3D.Children にモデルとして追加します。
- オブジェクト
  - 主に ModelVisual3D として定義し、Viewport3D.Children に追加します。

例えば、

```
<MeshGeometry3D Positions="-1,-1,1 1,-1,1 1,1,1 -1,1,1" TriangleIndices="0 1 2 0 2 3" TextureCoordinates="0,1 1,1 1,0 0,0"/>
```

とした場合は、P0(-1,-1,1), P1(1,-1,1), P2(1,1,1), P3(-1,1,1) の4点があり、
メッシュは P0P1P2 と P0P2P3 の2つの三角形で構成され、
P0 が左下、P1 が右下、P2 が右上、P3 が左上となるようにテクスチャを描画するという意味になります。

### アフィン変換 (移動、スケール、回転など) について
3D オブジェクトのアフィン変換は、ModelVisual3D.Transform で指定します。

XAML はそのまま C# などの .NET のコードに変換することもできます。
同一の処理が繰り返される場合には、コードで生成したほうが簡単に表現できることもあります。

**作成したサンプル**  
[Wpf3DSample (GitHub)](https://github.com/sakapon/Samples-2016/tree/wpf-3d/Wpf3DSample): コードで描画した例もあります。

**参照**  
[3-D グラフィックスの概要](https://msdn.microsoft.com/ja-jp/library/ms747437.aspx)  
[3-D 変換の概要](https://msdn.microsoft.com/ja-jp/library/ms753347.aspx)

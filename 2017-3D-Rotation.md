[3D における回転の表現と相互変換](https://sakapon.wordpress.com/2017/01/15/3d-rotation-conversion/) の補足です。

- 「四元数 → 2 点の座標」を考えても、行列の演算に帰着されます。
- ソースコード: [corefx - System.Numerics.Vectors](https://github.com/dotnet/corefx/tree/master/src/System.Numerics.Vectors/src/System/Numerics)

### UWP
- UWP は yaw, pitch, roll の順 (おそらく)
- デバイスの傾きを利用する方法: [DiceOrientationWpf](https://github.com/sakapon/Samples-2016/tree/master/Wpf3DSample/DiceOrientationWpf)

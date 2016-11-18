## WPF で 3D オブジェクトを回転させる
wpf-3d-rotation

![Dice Rotation](https://github.com/sakapon/Samples-2016/raw/master/Images/Wpf3DSample/DiceRotationWpf-0.png)

[gist 635dca42214a603f0f014d876e38eed9]

MatrixTransform3D を使います。

RepeatButton を配置します。
押したままにしておけば、断続的に Click イベントが発生します。

6種類の回転軸
1回につき5°ずつ回転させます。

最初の状態から x 軸の負の方向に 60° 回転させた状態  
![Dice Rotation](https://github.com/sakapon/Samples-2016/raw/master/Images/Wpf3DSample/DiceRotationWpf-x-60.png)


[Matrix3D.Rotate メソッド](https://msdn.microsoft.com/ja-jp/library/system.windows.media.media3d.matrix3d.rotate.aspx)を使います。
引数には、回転軸と回転角度を表す Quaternion (四元数) を指定します。

![Dice Rotation](https://github.com/sakapon/Samples-2016/raw/master/Images/Wpf3DSample/DiceRotationWpf-Play.gif)

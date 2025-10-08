## 入出力と parse

https://atcoder.jp/contests/math-and-algorithm/tasks/math_and_algorithm_aa

```python
n = int(input())
a = list(map(int, input().split()))
a.sort()
print(" ".join(map(str, a)))
```

https://atcoder.jp/contests/past202012-open/tasks/past202012_d

```python
n = int(input())
s = [input() for _ in range(n)]
s.sort(key=lambda x: (int(x), -len(x)))
for x in s: print(x)
```

その他

```python
h, w = map(int, input().split())

start_time = time.perf_counter()
print(time.perf_counter() - start_time)

start_time = time.time()
print(f"処理時間: {time.time() - start_time} 秒")
```

5. データ構造
https://docs.python.org/ja/3/tutorial/datastructures.html

- str
  - スライス: `form[3:-1]`
- tuple: `("taro", 123)` (`()` は省略可能)
  - `tuple[str, int]`
- list: `[123, 456]`
  - 結合: `+`
  - 同様に、`[-1] * n`
  - スライス: `form[3:-1]`
- set: `{123, 456}`
- dict: `{'taro': 111, 'jiro': 222}`

ループ
- 降順: `for i in range(n - 1, -1, -1):`

メソッド
- 静的メソッド
  - `@staticmethod` を付ける
- インスタンス メソッド
  - 第1引数を `self` とする

引数に渡すためにアンパック
- `np.atan2(*reversed(v))`

コレクション操作
- 条件を満たすものの個数
  - `sum(index == 1 for index in indexes)`
  - https://note.nkmk.me/python-collections-counter/

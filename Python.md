
# Python3  標準入出力

## 入力が1行に1つ
```
12
```
```
n = int(input())
  # 整数で取得したいとき

n = input()
```
## 入力が1行に複数
```
10 20

abcd efghi
```
```
n, m = map(int, input().split())
  # 数値

s, t = input().split()
  # 文字列
```
## 入力が1行に複数　リストで取得
```
1 2 3 4

a b c d e
```
```
a = list(map(int, input().split()))
  # 数値 [1, 2, 3, 4] になる

s = list(input())
  # ['a', 'b', 'c', 'd', 'e'] になる
```
## 数列・文字列をリストとして受け取る
```
12345
abcde
```
```
s = [int(x) for x in str(n)]
  # 数列

s = list(input())
  # 文字列 ['a', 'b', 'c', 'd', 'e'] になる
```

## 複数行  n行に1列ずつ
```
4
1
2
3
4
```
```
n = int(input())
a = [int(input()) for i in range(n)]
  # [1, 2, 3, 4] になる

a = [input() for i in range(n)]
  # 文字列のとき
```
## 複数行
```
3
###
###
...
```
```
H = int(input())
S = list(input() for i in range(H))
 # S = ['###', '###', '...']

S = [list(input()) for i in range(H)]
 # S = [['#', '#', '#'], ['#', '#', '#'], ['.', '.', '.']]
```

## 複数行  n行に複数列ずつ
```
3
5 6 7 8
1 2 3 4
9 10 11 12
```
```
n = int(input())
a = [list(map(int, input().split())) for i in range(n)]
# [[5, 6, 7, 8], [1, 2, 3, 4], [9, 10, 11, 12]] になる

2次元配列をソートする
a = sorted(a, key=lambda x: x[0])
# [[1, 2, 3, 4], [5, 6, 7, 8], [9, 10, 11, 12]] になる
```
## 複数行　1行に2種類の値を配列に格納
```
4
3 2
2 5
2 1
1 2
```
```
n = int(input())
X,Y=[],[]
for i in range(n):
  x,y=map(int,input().split())
  X.append(x)
  Y.append(y)
```
## 配列をindexつきの辞書型に変換
```
array = ["a", "b", "c"]
```

```
{i+1: x for i,x in enumerate(array)}
# {1: 'a', 2: 'b', 3: 'c'}

# sort, set との併用
{i+1: x for i,x in enumerate(sorted(list(set(array))))}
# {1: 'a', 2: 'b', 3: 'c'}
```

## 配列をn:stringの配列型に変換
```
array = ["a", "b", "c"]
```
```
[f'{i+1}: {x}' for i,x in enumerate(lines)]
# ["1: a", "2: b", "3: c"]
```

## スペース区切りで出力
入力:
```
x = [1,2,3,4,5]
print(*x)
```

出力:
```
1 2 3 4 5
```

## スペースやカンマ区切りで出力
入力:
```
x = [1,2,3,4,5]
x = [str(i) for i in x]
print(" ".join(x)) 
 # 区切りたい文字列を" "に入れればOK
```
出力:
```
1 2 3 4 5
```
# メモ
https://takeg.hatenadiary.jp/entry/2019/11/29/220817
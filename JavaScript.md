# 標準入出力
## 入力が1行に1つ
```
1
```
```
process.stdin.resume();
process.stdin.setEncoding("utf8");

let lines = [];
let reader = require("readline").createInterface({
  input: process.stdin,
  output: process.stdout,
});
reader.on("line", (line) => {
  lines.push(line);
});
reader.on("close", () => {
//
});
```

## 入力が1行に複数
```
1 2 3
```

```
process.stdin.resume();
process.stdin.setEncoding('utf8');

let lines = [];
let reader = require('readline').createInterface({
  input: process.stdin,
  output: process.stdout
});
reader.on('line', (line) => {
  lines = line.split(" ");
});
reader.on('close', () => {
//
});
```
## 入力が1行に複数(数値で格納)

let array = lines[0].split(" ").map(Number);

# 配列
## 先頭・末尾を取得する
```
先頭 array[0]
末尾 array[array.length - 1]
末尾 array.slice(-1)[0]  //sliceは配列で返されるため、[0]でスカラー値に変換する、ただし配列が空の場合undefined
```


## ソート
JavaScriptのソートは破壊的
同じ序列を持つ値の順番が保証されない(return 0する)  
逆順にするときは .reverse() する  
### 連想配列のソート
```
[{score:55},{score:33},{score:44}].sort((x , y) => (x.score - y.score));
```
### ２次元配列を複数条件でソート(数値の降順)
```
[[50, 30],[35, 40],[35, 50]].sort((x, y) => {
  //配列[0]でソート
  if ( x[0] > y[0] ) return 1;
  if ( x[0] < y[0] ) return -1;
  //配列[1]でソート
  if ( x[1] > y[1] ) return 1;
  if ( x[1] < y[1] ) return -1;
  return 0;
});
```
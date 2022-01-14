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


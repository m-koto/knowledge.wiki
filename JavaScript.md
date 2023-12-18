# 標準入出力
## 入力が1行に1つ
```
1
```
```
const lines = require('fs').readFileSync('/dev/stdin','utf8').split('\n');
let line = lines[0];
```

## 入力が1行に複数
```
1 2 3
```
```
const lines = require('fs').readFileSync('/dev/stdin','utf8').split('\n');
let line = lines[0].split(' ');
```
## 入力が1行に複数(数値で格納)
```
let array = lines[0].split(" ").map(Number);
```

## 入力がn行に複数を２次元配列で格納
```
4
1 ２
3 4
5 6
7 8
```
```
const n = parseInt(lines[0]);
let array = []
for (let i = 1; i <= n; i++) {
  array.push(lines[i].split(' ').map(Number));
}
```
## 改行を伴わない出力
※数字を出力する場合にはString()で文字列化する
```
process.stdout.write(String(count));
```

## 文字列

### 文字を順に処理する
※aからzを文字コードにすることでfor文で処理する
```
for (let i = 'a'.charCodeAt(0); i <= 'z'.charCodeAt(0); i++) {
  const targetStr = String.fromCharCode(i);
  …
}
```
### 文字列の逆順(反転)
JavaScriptには文字列に対する組み込みのreverse関数は存在しないため、下記のいずれかの方法を取る
#### メソッドチェーンを用いる方法
```
str.split("").reverse().join("");
```
#### forループを用いる方法
```
let reverseString = "";
for (let i = str.length - 1; i >= 0; i--) {
  reverseString += str[i];
}
```
#### 再帰関数を用いる方法
````
(str === '') ? '' : reverseString(str.substr(1)) + str.charAt(0);
````

# 配列
## 配列の作成
```
let array = [...Array(N)].map(x => x = 0); //要素Nの配列で値0埋め
let array = [...Array(N)].map((_, i) => i + 1); //要素Nの配列で値を1から連番
let arrayReverse = [...Array(N)].map((_, i) => i + 1).reverse(); //要素Nの配列で値をNから1まで連番

let array2d = [...Array(N)].map(x => x = [...Array(N)].map(x => x = 0)); //要素Nの2次元配列で値0埋め
```
## 配列の先頭・末尾を取得する
### 先頭 
```
array[0]
```
### 末尾
```
array[array.length - 1]
array.slice(-1)[0] //sliceは配列で返されるため、[0]でスカラー値に変換する、ただし配列が空の場合undefined
```

## 配列の結合
```
let a = [1,2,3]
let b = [4,5,6]

let c = [...a,...b] //スプレッド演算子
```
## 配列から要素を削除する
```
//①
array = array.filter(e => e !== name);

//②
let index = array.indexOf(name);
array.splice(index,1);

//③
let index = array.findIndex(e => e === name);
array.splice(index,1);
```

## オブジェクト(連想配列)
※連想配列は言語や内部実装によって辞書型、マップ、ハッシュなどとも呼ばれるが、いずれもデータ構造は同じ物を指す  
### オブジェクト作成オブジェクトの要素(キー/値)の追加 ※プロパティ名・プロパティ値の代入とも
※要素へのアクセスにはドット演算子とプラケット演算子がある  
※存在しないプロパティ名であるとき、プロパティの追加となる  
※数値やハイフンを含む文字列を識別子に使う場合や変数の値をプロパティ名にしたい場合、ドット演算子は使えない  
```
let obj = {};
obj.key = value //ドット演算子
obj[key] = value； //ブラケット演算子
```
### オブジェクトの長さ
```
Object.keys(obj).length
```
### オブジェクトのキー・バリューの出力
```
console.log(Object.keys(obj));
console.log(Object.values(obj));
```
### オブジェクトの値の取得/出力
```
for (let key of Object.keys(obj)) {
  console.log(obj[key]);
}
```
## Setオブジェクト
## Setで重複を排除する
```
let setObj = new Set([1, 2, 2, 3, 4, 5])
console.log(setObj) // Set { 1, 2, 3, 4, 5 }
```
### Setオブジェクトを配列に変換する
```
Array.from(setObj)
console.log(setObj)
```

## データ構造
### オブジェクト
下記の場合、「1行目：bbb,2行目aaa」ようなコードでは「{ bbb: 0, aaa: 0 }」になる
オブジェクトのプロパティは生成した順序で格納され、順番の概念がないため
順序に意味がある場合にはデータ構造を変えるべき必要がある
```
let s = {};
for (let i = 1; i <= N; i++) {
  const str = lines[i];
  s[str] = 0;
}
```
### 配列-オブジェクトの格納例(重複しない要素を格納、重複する場合はvalueを加算)
```
let S = [];
for (let i = 1; i <= N; i++) {
  const str = lines[i];
  const index = S.findIndex(e => e.key === str);
  if (index === -1) {
      S.push({key:str, value:1});
  } else {
      S[index].value = S[index].value + 1;
  }
}
```

## 検索・フィルター
### 
``` 文字列Sから特定の文字の数を数える
const count = [...S].filter(x => x === targetStr).length;
```

### 一致する最初の要素を返す
```
array.findIndex(x => x === k ); //kに一致する要素の添字を返す
```

### 配列の中で一つでも一致する要素があればtrueを返す
```
array.some(x => x === k);
```

### 一致する要素の添字をすべて配列で返す
```
array.reduce((arr, value, i) => (value === k && arr.push(i), arr), []); //kに一致する要素の添字を配列で返す
```

## 2次元配列の特定列の合計を計算する
### 各配列の0番目の要素を合計
```
[[ 1, 7 ],  [ 5, 22 ]].reduce((previousValue, currentValue) => previousValue + currentValue[0], 0);
```

## ソート
JavaScriptのソートは破壊的  
同じ序列を持つ値の順番が保証されない(return 0する)  
逆順にするときは .reverse() する  
### 連想配列のソート
文字
```
[{key:aac},{key:aab}].sort((a, b) =>  a.key < b.key ? -1 : 1);
```
数字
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

### ２次元配列内に値が含まれるかを判定する

```
array.some(e => e.includes("test"));
```

## 配列の出力
### for … of による indexつきの出力
```
for (const [index, value] of ['a', 'b'].entries()) {
  console.log(`${index}番目は${value}`);
}  
//0番目はa
//1番目はb
```

## メモ
### 三項演算子とreturn
return の位置は三項演算子の前(忘れがちなのでメモ)
```
const gcd = (x, y) => {
    return x % y ? gcd(y, x % y) : y;
};
```
### NaN === NaN
```
if(paserInt(num) === NaN) {}

if(isNaN(num)) {}
```
前者の条件式は、 NaN === NaN が false になるため必ず false になる
NaN の判定には後者の isNaN を利用する

### 代入
```
let [d,f] = b.filter(x => x %2 ===0)
```
↑はいいけど  
↓はだめ
```
let {A, B} = b.filter(x => x %2 ===0)
```
### splitには正規表現が使える
```
array.split(/\s/);
```
### その他
* https://language-and-engineering.hatenablog.jp/entry/20100111/p1
* https://ginpen.com/2018/12/23/array-reduce/
* https://zenn.dev/wkb/books/node-tutorial/viewer/todo_09
* http://deztec.jp/x/05/faireal/25-index.html
* https://zenn.dev/ymmt1089/articles/20220603_big_number

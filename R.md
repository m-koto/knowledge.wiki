## 導入
### インストール
* [R](https://www.r-project.org/about.html) 
* [RStudio](https://www.rstudio.com/products/rstudio/)

### RStudio の初期設定
デフォルトのワーキングディレクトリの変更

`RStudio > preferences > General > Default working directory`

再起動することで反映される

## 使い方・記法・関数

* 終了：q()
* 余り：`a%%b` a を b で割ったときの余り
* べき乗：`a^b` aのb乗
* コメント：`#` #以降がコメントと判断される
* 代入：`a <- 3` a に ３ を代入("Alt + =" or "opt + =" でショートカット)
* combine：c()
* 合計：sum()
* 平均：mean()
* 最大・最小：max()、min()
* 中央地：median()
* 分散：var()
* 標準偏差：sd()
* 相関：cor()

### データ形式
* スカラ
* ベクトル
```
> y1 <- matrix(c(1,2,3,4,5,6),ncol=3,nrow=2)
> print(y1)
     [,1] [,2] [,3]
[1,]    1    3    5
[2,]    2    4    6
```
```
> y1 <- matrix(c(1,2,3,4,5,6),ncol=3,byrow=T)
> print(y1)
     [,1] [,2] [,3]
[1,]    1    2    3
[2,]    4    5    6
```
* 行列
* リスト
* データ・フレーム

## メモ
* R Script の拡張子 .R
* control + l で console クリア

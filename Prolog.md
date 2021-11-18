## Prolog について
* 宣言型言語
* 1972 に開発された

## ルール
### 先頭
小文字はアトム(Rubyのシンボルような固定値)
大文字かアンダースコアは変数

```
likes(wallace, cheese).
likes(grommit, cheese).
likes(wendolene, sheep).
```

`friend(X,Y) :- \+(X = Y), likes(X, Z), likes(Y, Z).`

※\+(X = Y) は倫理否定なので、「XとYは等しくない」の意

### 質問
?- likes(wallace, sheep).
no が返る
?- likes(grommit, cheese).
yes が返る

定義したルールに対する質問
?- friend(grommit, wallace).

?- friend(wallace, grommit).


## if 文する
```
check(X, Y, Result):-
  Result is X * Y,          (,で連結)
  (N<0;M<0)                 (()でif文、;はまたは)
```

## for 文する
```
for(X, Y, L, Z) :-
  X < Y,  L is 処理, X1 is X + 1, for(X1, Y, L, Z);
  Z is L
```

## List する


```
function(X,Y,Z) :- Z is X*Y.
```

```
function(X, Y) :- ans(X, Y).
    ans(true, 'Yes').
    ans(false, 'No').
```

```
function(N, M, Result) :-
  N > 0, M > 0, Result is N * M; Result = 0.
```

```
area_or_perimeter(L,W,Answer) :-
  (L == W ->
    Answer is L * W;
    Answer is L + L + W + W
  ).
```


```
sum_list([],0).
sum_list([Head|Tail], Total):-
  sum_list(Tail, Rest),
  Total is Head * Head + Rest.

square_sum(Numbers, Result):-
  sum_list(Numbers, Result).
```


# Optional型

- Optionalはnilを入れられる型なだけではない。
- Hoge?はOptional<Hoge>のシンタックスシュガー
- Optionalとは箱である(nilを入れられる箱)。値を使うには箱から取り出す必要がある

- Optionalのmapは箱の中身を取り出して操作を行う方法

## mapメソッド

```swift
 func map<U>(f: T -> U) -> U?
```

- 箱の中身がnilならnilを返す
- 箱の中身がnilでなかったら関数fを適応する

```swift
// 箱の中身に対しての処理が失敗するかもしれない場合はOptional chainingで書けば簡単に書ける
let array: [Int]? = [1,2,3]
let result: Int? = array?.first
// array.map{$0.first} では戻り値がInt??になってしまう
```

- Optional chainingでは箱の中身に対してメソッドをCallできても、中身を引数に渡すことはできない。



## 参考URL
- [モナドについて](https://qiita.com/koher/items/12f72f2fc2db7fa709cf)
- [Optionalを極める](https://qiita.com/koher/items/c6f446bad54442a28bf4)

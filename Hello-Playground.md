# 新規Playgroundを作成する

1. Xcodeを起動する
1. 「Get started with a playground」を選択する  
	<img width="493" alt="1 get_started_with_a_playground" src="https://user-images.githubusercontent.com/16277668/28046902-dbb289b8-6621-11e7-8ec0-d640d2358150.png">
1. プロジェクト設定を行う  
今回は以下のように設定します。  
	<img width="732" alt="2 choose_options" src="https://user-images.githubusercontent.com/16277668/28046928-0e46ce8e-6622-11e7-8b8d-14d1991d966b.png">  
	- Name:  
		HelloPlayground
	- Platform:  
		iOS
1. 保存する場所を選ぶ  
任意の場所を選択します。  
playgroundのファイルは今後大量に作ることになると思うので、「playground」とかいうフォルダにまとめて入れておくと  
「昔作ったあのソースどこだっけ？」とかならないので良いかと思います。  
	<img width="812" alt="3 choose_directory" src="https://user-images.githubusercontent.com/16277668/28047115-04c6fd24-6623-11e7-9e74-e997b4e25b3a.png">
1. 「Create」ボタンを押す  
以上で新規Playgroundが作成されます。

# 実行する

実行する、と言いいますがPlayground作成後自動で実行されます

1. Create直後は「Runnning」状態  
	<img width="1072" alt="1 running" src="https://user-images.githubusercontent.com/16277668/28047317-2966c168-6624-11e7-9ffc-2928a8558c2d.png">
1. しばらく待つと右側のリザルトサイドバーに「"Hello, playground"」と表示される
	<img width="1072" alt="2 success" src="https://user-images.githubusercontent.com/16277668/28047318-29693132-6624-11e7-9b26-0494d944e7a7.png">

# Playgroundについて

## エリア名

- 左側のソースコードを記述するエリアを「ソースエディタ」
- 右側の結果が表示されるエリアを「リザルトサイドバー」

と言います。

## 使い方の流れ

1. ソースエディタにコードを記述する
1. Xcodeがプログラムを実行
1. リザルトサイドバーに実行結果が表示される

# Playgroundでプログラムを書いてみる

まずはXcodeでコードを書くことに慣れていきます。

## 変数の中身の表示

以下のように `print` を追加して変数の中身を表示します。

```diff
var str = "Hello, playground"
+ print(str)
```

![print](https://user-images.githubusercontent.com/16277668/28276654-8813b38c-6b52-11e7-8147-f7f2243ab424.png)

## 文字列書き換え

以下のように `str` の中身を書き換えます。

```diff
- var str = "Hello, playground"
+ var str = "こんにちは"
```

![changestring](https://user-images.githubusercontent.com/16277668/28277075-b62d9822-6b53-11e7-833e-de79618d812f.png)

## コンパイルエラーを発生させる

以下のように末尾の `"` を消します。  
構文エラーが発生するのでXcodeがエラーを出します。

```diff
- var str = "こんにちは"
+ var str = "こんにちは
```

![error](https://user-images.githubusercontent.com/16277668/28277015-8fd02b40-6b53-11e7-9d22-0e51311e9ac1.png)

※次の作業に備えて消した `"` を元に戻しておきます。

## コンソールを表示する

![debugareaicon](https://user-images.githubusercontent.com/16277668/28277227-3c237956-6b54-11e7-913b-033d8bf04dad.png)アイコンをタップするとデバッグエリアが表示されます。

![2017-07-18 0 59 38](https://user-images.githubusercontent.com/16277668/28277278-65c9c378-6b54-11e7-83c1-a928bfad49d6.png)

`print()` 関数を利用するとデバッグエリアにprint結果が表示されます。

## コード補完を試す

ソースエディタに `prin` まで入力すると、コード補完が働きます。

![2017-07-18 1 03 32](https://user-images.githubusercontent.com/16277668/28277447-f9fd6824-6b54-11e7-8281-677485bbe760.png)

- 「esc」キーを押すと予測が消えますが、再度「esc」キーを押すとまた予測が表示されます  
- 表示された予測の中から「↑」「↓」キーで利用したいものを選び、「enter」キーを押すとコードが補完されます

![cap](https://user-images.githubusercontent.com/16277668/28277924-50ce4208-6b56-11e7-8984-cec2c00b7c8c.gif)

## コメントの追加

コメントは `//` で書きます。

```swift
// コメント
```

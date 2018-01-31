# 新規プロジェクトを作成する

1. Xcodeを起動する
1. 「Create a new Xcode project」を選択する  
![1 create_a_new_xcode_project](https://user-images.githubusercontent.com/16277668/28026482-2d376a3e-65d1-11e7-9e58-04ff51fac938.png)
1. 使用するテンプレートを選ぶ  
今回は「iOS＞Application＞Single View Application」を選択します。  
![2 choose_template](https://user-images.githubusercontent.com/16277668/28026619-9dd760c8-65d1-11e7-9b23-bbb59af9b04e.png)
1. プロジェクト設定を行う  
今回は以下のように設定します。  
![3 choose_options](https://user-images.githubusercontent.com/16277668/28026710-dbf8fc40-65d1-11e7-8520-309d10b30b66.png)
    - Product Name:  
      HelloWorld
    - Organizetion Name:  
      （任意の値）
    - Organization Identifire:  
      （任意の値）
    - Language:  
      Swift
    - Devices:  
      Universal
    - 以下のチェックをすべて外す
      - Use Core Data
      - Include Unit Tests
      - Include UI Test  
1. 保存する場所を選ぶ  
任意の場所を選択します。  
![4 choose_directory](https://user-images.githubusercontent.com/16277668/28027048-d732584a-65d2-11e7-8aad-5c5a151d57e8.png)
1. 「Create」ボタンを押す  
以上で新規プロジェクトが作成されます。

# ラベルを追加する

このままでも動かせるのですが、起動後に何も表示されないアプリになっているのでラベルを追加します。

1. 「Main.storyboard」をクリックしてInterface Builderを開く  
	![cap](https://user-images.githubusercontent.com/16277668/28248116-d2c06b02-6a79-11e7-9d41-022aba0f338a.gif)
1. Object Libraryエリアから「Label」を探し、ドラッグ・アンド・ドロップで画面に配置する  
	検索ボックスに「Label」と入力するとフィルターされて探しやすくなります。  
	![cap](https://user-images.githubusercontent.com/16277668/28248132-43394a7a-6a7a-11e7-86ce-cf7931395500.gif)
	- Object Libraryエリアは「Utilities」の中に存在します  
		Utilitiesが表示されていない場合は下記の操作を行い、Utilities＞Object Libraryを表示します  
		![cap](https://user-images.githubusercontent.com/16277668/28248185-2371f060-6a7b-11e7-91f1-43c3f300f81a.gif)
1. ラベルのテキストを変更する  
	![cap](https://user-images.githubusercontent.com/16277668/28274866-33b0efd0-6b4d-11e7-847e-7f7dfdf1de6a.gif)
	1. 配置したラベルを選択する
	2. Attributes Inspectorからテキストを「Label」→「Hello World」に変更する
	3. Labelの幅が足りなくなり末尾が「...」で省略されてしまっているので、幅を適当に伸ばします。

これでアプリの最初の画面に「Hello World」という文字のラベルを配置することができました。

# アプリを動かす  

これでHelloWorldアプリの完成です。実際にシミュレータで動かしてみましょう。

1. アプリを実行します  
	![cap](https://user-images.githubusercontent.com/16277668/28275184-1423b048-6b4e-11e7-8e8d-00a397b6c047.gif)
	1. バー上のschema選択から任意のシミュレータ（ここではiPhone 7）を選択し、実行ボタン「▶」を押す
	1. シミュレータが起動し、アプリが実行される

「Hello World」という文字が表示されるアプリが出来上がりました。

# 確認課題

[Swiftではじめる iPhoneアプリ開発の教科書　【Swift 2＆Xcode 7対応】 (教科書シリーズ)](https://www.amazon.co.jp/dp/B016ZGUKQ6)  
上記書籍の「Chapter2 Xcodeの使い方を知る」記載のボタンアプリを作成する
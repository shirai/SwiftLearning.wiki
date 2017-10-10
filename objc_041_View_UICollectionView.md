# UICollectionView

## 概論
### 目標
* UICollectionViewの概論が説明できる。
### わかったこと
* UICollectionViewはセルのサイズやレイアウトを自由に設定できる、TableViewのようなもの
* Cellのlayoutの差し替えが可能
#### 実装方法
* セクション数の決定
 - (NSInteger)numberOfSectionsInCollectionView:(UICollectionView *)collectionView
* セル数の決定
 - (NSInteger)collectionView:(UICollectionView *)collectionView numberOfItemsInSection:(NSInteger)section
* セルの生成
 - (UICollectionViewCell *)collectionView:(UICollectionView *)collectionView cellForItemAtIndexPath:(NSIndexPath *)indexPath {
     UICollectionViewCell *cell = [collectionView dequeueReusableCellWithReuseIdentifier:@"Cell" forIndexPath:indexPath];
     return cell;
 }
*
### つぎにやること
■CollectionView実践
■学習まとめ作成
□レイアウト部分学習まとめ作成(拡張チュートリアル実施後に作成)
### 参考
[[iOS6 UICollectionViewを使ってみる Developers.IO|http://dev.classmethod.jp/smartphone/iphone/ios6-uicollectionview?/]]
[[[Objective-C] UICollectionViewControllerを使う|http://qiita.com/edo_m18/items/9a79696aaa628d6f55bc]]

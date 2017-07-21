# UIPickerView

## 概論
### 目標
* UIPickerViewの概要を説明することができる
### わかったこと
* UIPickerViewは特定の値の中から、一つを選択させた時に利用するUI部品
* UIDatePickerと言う、日付に特化したものも用意されているが、UIPickerViewは、任意の値を設定できる
* TableView同様delegateとdatasourceメソッドがあり、特に列数と行数を返すdatasourceプロトコル内のメソッドはrequiredのため、実装必須である
#### 実装方法
 - (NSInteger)numberOfComponentsInPickerView:(UIPickerView *)pickerView{
  return 列数;
 }
 
 - (NSInteger)pickerView:(UIPickerView *)pickerView numberOfRowsInComponent:(NSInteger)component{
  return 行数;
 }

### つぎにやること
■課題アプリ作成（DatePicker）
■Picker実践
■学習まとめ作成

### 参考
[[UIPickerView - iPhoneアプリ開発の虎の巻|http://iphone-tora.sakura.ne.jp/uipickerview.html]]

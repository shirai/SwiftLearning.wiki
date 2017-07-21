# TabBarController

## 概論
### 目標
* UITabBarControllerの概念を説明できる
### わかったこと
* UITabBarControllerクラスは並列的な画面遷移を管理するクラス
* 独立して動く（あまり関連生のない画面）を並列で管理したいときに使う
* UITabBarControllerとViewControllerの間にNvigationControllerを挟むことによって、tab毎にPushで遷移することができる
* 注意点としては「設定」など他のタブに影響を及ぼすタブを作成した際はmodalで遷移し、delegateで処理を委譲しなければバグる
### つぎにやること
■課題アプリ作成
■学習まとめ作成

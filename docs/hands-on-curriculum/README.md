# Kotlin Androidアプリ開発 ハンズオンカリキュラム

## 概要

このハンズオンカリキュラムでは、Kotlinを使ったAndroidアプリ開発をゼロから学び、実際にデプロイするまでの全プロセスを実践的に習得します。

## 学習の流れ

1. **開発環境のセットアップ** → 2. **基本アプリの作成** → 3. **リリースとデプロイ**

各ステップで、理論と実践を組み合わせた学習を行います。

---

## カリキュラム構成

### 第1部: 環境構築と基礎

#### [Step 1: 開発環境のセットアップ](./01-setup-development-environment.md)
- Android Studioのインストール
- SDKの設定
- エミュレータのセットアップ
- 実機デバッグの準備

**所要時間**: 1〜2時間

---

### 第2部: 実践的なアプリ開発

#### [Step 2: 最初のAndroidアプリを作成](./02-create-first-app.md)
- プロジェクトの作成
- Activityの理解
- レイアウトの作成
- アプリの実行

**所要時間**: 2〜3時間
**成果物**: Hello Worldアプリ

---

#### [Step 3: UI実装の実践(ビュー編)](./03-ui-implementation-views.md)
- View/ViewGroupの理解
- ConstraintLayoutの使い方
- RecyclerViewでリスト表示
- カスタムView作成

**所要時間**: 4〜5時間
**成果物**: タスクリストアプリ

---

#### [Step 4: UI実装の実践(Compose編)](./04-ui-implementation-compose.md)
- Jetpack Composeの基礎
- State管理
- Composable関数の作成
- Navigationの実装

**所要時間**: 4〜5時間
**成果物**: Composeを使ったモダンUIアプリ

---

#### [Step 5: ネットワーク通信の実装](./05-network-communication.md)
- Retrofitのセットアップ
- APIクライアントの作成
- JSON パース(Gson/Moshi)
- エラーハンドリング

**所要時間**: 3〜4時間
**成果物**: ニュース閲覧アプリ

---

#### [Step 6: データ永続化とオフライン対応](./06-data-persistence-offline.md)
- SharedPreferencesの使用
- Roomデータベース
- オフラインファースト設計
- データ同期の実装

**所要時間**: 4〜5時間
**成果物**: オフライン対応のメモアプリ

---

#### [Step 7: 認証機能の実装](./07-authentication.md)
- Firebase Authenticationのセットアップ
- メール/パスワード認証
- Google Sign-In
- 認証状態の管理

**所要時間**: 3〜4時間
**成果物**: ログイン機能付きアプリ

---

#### [Step 8: プッシュ通知の実装](./08-push-notifications.md)
- Firebase Cloud Messagingのセットアップ
- 通知の受信と表示
- トピック購読
- データペイロードの処理

**所要時間**: 2〜3時間
**成果物**: プッシュ通知機能

---

#### [Step 9: アーキテクチャパターンの適用](./09-architecture-patterns.md)
- MVVMアーキテクチャ
- ViewModelとLiveData
- Repositoryパターン
- Dependency Injection (Hilt)

**所要時間**: 5〜6時間
**成果物**: 保守性の高いアプリ構造

---

### 第3部: テスト・デバッグ・リリース

#### [Step 10: テストとデバッグ](./10-testing-debugging.md)
- ユニットテスト(JUnit)
- UIテスト(Espresso)
- デバッグ手法
- Logcatの活用

**所要時間**: 3〜4時間
**成果物**: テストカバレッジの高いアプリ

---

#### [Step 11: リリース準備とデプロイ](./11-release-and-deploy.md)
- リリースビルドの作成
- APK/AABの署名
- Google Play Consoleへのアップロード
- ストアリスティング作成
- アプリの公開

**所要時間**: 3〜4時間
**成果物**: Google Play Storeで公開されたアプリ

---

## 総合プロジェクト: タスク管理アプリの開発

全ステップを統合した、実用的なタスク管理アプリを開発します。

### 機能:
- ユーザー認証(Firebase)
- タスクのCRUD操作
- オフライン対応
- プッシュ通知
- ダークモード対応
- Material Design 3

### 所要時間: 10〜15時間

---

## 学習のポイント

### 1. 段階的な学習
各ステップは独立しているので、自分のペースで進められます。

### 2. 実践重視
すべてのステップで、実際にコードを書いて動かします。

### 3. ベストプラクティス
現代的なAndroid開発のベストプラクティスを学びます:
- Kotlin Coroutines
- Jetpack Compose
- MVVMアーキテクチャ
- Dependency Injection

### 4. トラブルシューティング
各ステップには、よくあるエラーとその解決方法を記載しています。

---

## 前提知識

- **Kotlinの基礎**: 変数、関数、クラス、null安全性
- **オブジェクト指向プログラミング**: 継承、インターフェース
- **Git/GitHub**: バージョン管理の基本

Kotlin未経験の方は、[Kotlin公式ドキュメント](https://kotlinlang.org/docs/home.html)で基礎を学んでから始めることをおすすめします。

---

## 推奨環境

- **OS**: Windows 10/11, macOS 12以降, Ubuntu 20.04以降
- **メモリ**: 8GB以上(推奨16GB)
- **ストレージ**: 10GB以上の空き容量
- **Android Studio**: 最新安定版(2024年時点: Hedgehog以降)

---

## サポートリソース

### 公式ドキュメント:
- [Android Developers](https://developer.android.com/)
- [Kotlin Documentation](https://kotlinlang.org/docs/)
- [Jetpack Compose](https://developer.android.com/jetpack/compose)

### コミュニティ:
- [Stack Overflow - Android](https://stackoverflow.com/questions/tagged/android)
- [Reddit - r/androiddev](https://reddit.com/r/androiddev)

---

## 次のステップ

準備ができたら、[Step 1: 開発環境のセットアップ](./01-setup-development-environment.md)から始めましょう。

Happy Coding!

# Android アプリ開発 完全ガイド

Androidアプリの技術的原理とKotlinを使った実践的な開発方法を学ぶための包括的なドキュメントです。

## 📚 ドキュメント構成

このリポジトリには、以下の2つの主要なドキュメントセットが含まれています:

### 1. [技術原理解説](./docs/technical-principles/)

Androidアプリが動作する技術的な仕組みを詳しく解説します。

#### 📖 技術原理ドキュメント一覧:

1. **[ハードウェアとOSの基礎](./docs/technical-principles/01-hardware-and-os-basics.md)**
   - Androidデバイスのハードウェアアーキテクチャ
   - Linuxカーネル層
   - HAL(ハードウェア抽象化層)
   - Android Runtime(ART)

2. **[プロセス・スレッド・メモリ管理](./docs/technical-principles/02-process-thread-memory-management.md)**
   - プロセスモデルとライフサイクル
   - プロセス間通信(Binder IPC)
   - スレッド管理とコルーチン
   - メモリ管理とガベージコレクション

3. **[ネットワークとAPI通信](./docs/technical-principles/03-network-and-api-communication.md)**
   - TCP/IP、HTTP/2、HTTP/3
   - OkHttp、Retrofit
   - WebSocket通信
   - ネットワークセキュリティ

4. **[UIレンダリングとライフサイクル](./docs/technical-principles/04-ui-rendering-and-lifecycle.md)**
   - SurfaceFlinger、VSync
   - Viewシステムの仕組み
   - Activity/Fragmentライフサイクル
   - Jetpack Compose

5. **[認証認可とアカウント管理](./docs/technical-principles/05-authentication-and-account-management.md)**
   - OAuth 2.0とOpenID Connect
   - Google Sign-In
   - Firebase Authentication
   - 生体認証(BiometricPrompt)

6. **[Google Play Storeと課金](./docs/technical-principles/06-google-play-and-billing.md)**
   - APK/AABの構造と署名
   - Google Play Billing
   - サブスクリプション
   - レシート検証

7. **[プッシュ通知とオフライン動作](./docs/technical-principles/07-push-notifications-offline.md)**
   - Firebase Cloud Messaging
   - バックグラウンド処理(WorkManager)
   - オフラインファースト設計
   - データ同期戦略

8. **[アプリインストールとKotlinランタイム](./docs/technical-principles/08-app-install-and-kotlin-runtime.md)**
   - APKの内部構造
   - インストールプロセス
   - Kotlinコンパイルの仕組み
   - ProGuard/R8最適化

---

### 2. [ハンズオンカリキュラム](./docs/hands-on-curriculum/)

Kotlinを使ったAndroidアプリ開発を実践的に学びます。

#### 🛠️ ハンズオンステップ一覧:

**第1部: 環境構築と基礎**

- **[Step 1: 開発環境のセットアップ](./docs/hands-on-curriculum/01-setup-development-environment.md)**
  - Android Studio、SDK、エミュレータ
  - 所要時間: 1〜2時間

**第2部: 実践的なアプリ開発**

- **[Step 2: 最初のAndroidアプリを作成](./docs/hands-on-curriculum/02-create-first-app.md)** *(Coming Soon)*
  - プロジェクト作成、Activity、レイアウト
  - 所要時間: 2〜3時間

- **Step 3〜9: 各種機能の実装** *(Coming Soon)*
  - UI、ネットワーク、データベース、認証、プッシュ通知など

**第3部: テスト・デバッグ・リリース**

- **[Step 11: リリース準備とデプロイ](./docs/hands-on-curriculum/11-release-and-deploy.md)** *(Coming Soon)*
  - Google Play Storeへの公開
  - 所要時間: 3〜4時間

---

## 🎯 このドキュメントの対象者

- **Androidアプリ開発を始めたい方**
- **Kotlinでモダンなアプリを作りたい方**
- **Androidの内部動作を深く理解したい方**
- **実践的なスキルを身につけたい方**

---

## 📋 前提知識

- Kotlinの基礎(変数、関数、クラス、null安全性)
- オブジェクト指向プログラミングの基本
- Git/GitHubの基本的な使い方

Kotlin未経験の方は、[Kotlin公式ドキュメント](https://kotlinlang.org/docs/home.html)で基礎を学んでから始めることをおすすめします。

---

## 💻 推奨環境

- **OS**: Windows 10/11, macOS 12以降, Ubuntu 20.04以降
- **メモリ**: 8GB以上(推奨16GB)
- **ストレージ**: 10GB以上の空き容量
- **Android Studio**: 最新安定版(2024年時点: Hedgehog以降)

---

## 🚀 学習の始め方

### 1. 技術原理を理解する

まず、[技術原理解説](./docs/technical-principles/)を読んで、Androidの仕組みを理解しましょう。

推奨順序:
1. [ハードウェアとOSの基礎](./docs/technical-principles/01-hardware-and-os-basics.md)
2. [UIレンダリングとライフサイクル](./docs/technical-principles/04-ui-rendering-and-lifecycle.md)
3. 興味のあるトピックを深掘り

### 2. 実践的に学ぶ

[ハンズオンカリキュラム](./docs/hands-on-curriculum/)で、実際にアプリを作りながら学びましょう。

最初のステップ:
- [Step 1: 開発環境のセットアップ](./docs/hands-on-curriculum/01-setup-development-environment.md)

### 3. 総合プロジェクトに挑戦

全ての知識を活かして、実用的なアプリを開発しましょう。

---

## 📝 ドキュメントの特徴

### ✅ 網羅的な解説
Androidの基礎から応用まで、幅広いトピックをカバーしています。

### ✅ 実践的なコード例
すべてのトピックに、実際に動作するKotlinコードサンプルを含めています。

### ✅ ステップバイステップ
ハンズオンカリキュラムは、初心者でも迷わず進められるように設計されています。

### ✅ 最新のベストプラクティス
Jetpack Compose、Kotlin Coroutines、MVVMアーキテクチャなど、モダンな開発手法を採用しています。

---

## 🔗 関連リソース

### 公式ドキュメント:
- [Android Developers](https://developer.android.com/)
- [Kotlin Documentation](https://kotlinlang.org/docs/)
- [Jetpack Compose](https://developer.android.com/jetpack/compose)

### コミュニティ:
- [Stack Overflow - Android](https://stackoverflow.com/questions/tagged/android)
- [Reddit - r/androiddev](https://reddit.com/r/androiddev)
- [Android Developers Blog](https://android-developers.googleblog.com/)

---

## 🤝 コントリビューション

このドキュメントへの貢献を歓迎します!

- **誤字・脱字の修正**
- **サンプルコードの改善**
- **新しいトピックの追加**
- **翻訳**

プルリクエストをお待ちしています。

---

## 📄 ライセンス

このドキュメントは、学習目的で自由に使用できます。

---

## 🎉 さあ、始めましょう!

準備ができたら、以下から学習を開始してください:

1. **理論から学ぶ**: [技術原理解説](./docs/technical-principles/) を読む
2. **実践から学ぶ**: [ハンズオンカリキュラム](./docs/hands-on-curriculum/) で環境を構築

Happy Coding! 🚀

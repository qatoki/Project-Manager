# Project Manager（PMスケジューラ）

案件・タスク管理（多階層・チェックリスト）、カレンダー（Outlook取り込み）、ガントチャート（Excel出力）、日報・週報作成、一時ワーキングフォルダを備えたプロジェクト管理アプリです。

- 生成AIは使用しません
- データはブラウザ内で AES-256-GCM により暗号化してから保存・送信します（エンドツーエンド暗号化）
- クラウド同期（Firebase）を使うと、スマホ・PCで同じ内容を参照できます。クラウドに置かれるのは暗号文のみです
- Content-Security-Policy により、通信先を Firebase の認証・データベースのみに制限しています

## クラウド同期のセットアップ（Firebase）
1. Firebase コンソールでプロジェクトを作成
2. Authentication → ログイン方法で「メール/パスワード」を有効化 → ユーザーを追加
3. Authentication → 設定 → ユーザーアクションで「作成（登録）を有効にする」をオフ
4. Firestore Database を作成（ロケーション：asia-northeast1）
5. Firestore のルールに `firestore.rules` の内容を貼り付けて公開
6. プロジェクトの設定 → ウェブアプリを追加し、表示された `firebaseConfig` をログイン画面に貼り付け

## 作業フォルダをワンクリックで開く（Windows）
`folder-helper.zip` をダウンロード・解凍し、`install-folder-helper.bat` を一度実行してください（管理者権限不要）。

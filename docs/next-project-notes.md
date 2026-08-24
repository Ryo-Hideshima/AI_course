# 次回プロジェクト(レシピ管理アプリ)への引き継ぎメモ

このタスク管理アプリ(AI_course)の開発・AWSデプロイを通じて得た知見をまとめる。次回、レシピ管理アプリを新規プロジェクトとして始める際に、このドキュメントを参照(コピー)して活かす。

## 開発フローで踏襲すべきこと
- **Issue駆動開発**: 何か変更する前に必ず `gh issue create` でIssueを作成する
- **ブランチ運用**: `issue-<番号>-<簡潔な説明>` ブランチで作業し、`main`への直接pushはGitHub側のブランチ保護で禁止。PR経由でマージする(レビュー承認は不要、マージ手段の強制のみ)
- **`CLAUDE.md` にルールを明文化する**: Issue駆動・ブランチ運用・サーバー起動時のポートルールなど、繰り返し守ってほしいルールは`CLAUDE.md`に書いておくとClaude Codeが毎回自動的に参照する
- **繰り返す定型作業はスキル化する**: 「バックエンド/フロントエンドを既定ポートで起動する」手順は `.claude/skills/server-startup/SKILL.md` としてスキル化した。同様のパターンは次回も有効

## ドキュメント構成
- `requirements.md`(要件定義: 概要・背景・目的・利用者・関連ドキュメントへのリンクのみ)+ `docs/`配下に分割(画面設計・機能要件・DB設計・技術構成)すると、1ファイルに詰め込むより見通しが良い
- 実装が進むごとに、ドキュメント(特にREADMEの「現在の実装状況」)を実装内容に合わせて更新する。放置すると実装とドキュメントが食い違う

## 技術スタックの型(そのまま流用できそう)
- フロントエンド: React + TypeScript + Vite + Tailwind CSS(`npm run lint`にoxlint)
- バックエンド: Java + Spring Boot + Gradle(Spotless + Google Java Formatでコードスタイル統一)
- DB: PostgreSQL(ローカル開発は`docker-compose.yml`でDBコンテナのみ起動)
- バージョン管理: GitHub、ブランチ保護・Issue自動クローズ(`Closes #番号`)・マージ後ブランチ自動削除を設定

## バックエンド設計の勘所
- JPAエンティティをAPIの入出力(`@RequestBody`/戻り値)にそのまま使わず、リクエスト用のDTO(record)を用意してBean Validation(`@NotBlank`, `@Pattern`等)をかける
- バリデーションエラーは`@RestControllerAdvice`で捕まえて400+メッセージに変換する(素の500エラーにしない)
- 並び替え機能が必要なら`position`列を持たせ、移動時にサーバー側で対象列内を0始まりで再採番する

## AWSデプロイで得た教訓(★特に重要、次回also発生しうる)
1. **IAMユーザーは初期状態でほぼ何もできない**。EC2/RDS/SSMそれぞれの操作に応じて `AmazonEC2FullAccess` `AmazonRDSFullAccess` `AmazonSSMReadOnlyAccess` 等を個別にアタッチする必要があった
2. **無料利用枠の対象インスタンスタイプはアカウントによって異なる**。今回は`t2.micro`が対象外で`t3.micro`が対象だった。`aws ec2 describe-instance-types --filters "Name=free-tier-eligible,Values=true"` で事前確認するとよい
3. **EC2上でアプリをビルドしない**。t3.micro(メモリ913MB、スワップなし)でGradle/npmビルドを実行したところメモリを使い果たし、SSHごと応答不能になった(AWS側からインスタンス再起動が必要になった)。ビルドはローカルまたはCIで行い、`docker save` → `scp` → `docker load` でイメージを配布するか、ECR等のコンテナレジストリを使う方式にする
4. **DockerイメージのCPUアーキテクチャに注意**。Apple Silicon Mac(arm64)でビルドしたイメージをx86_64のEC2に持ち込むと`exec format error`で起動しない。`docker build --platform linux/amd64`を明示してビルドする
5. **セキュリティグループは最小権限で**。自分のグローバルIPのみ許可し、RDSのインバウンドはEC2のセキュリティグループのみを送信元として許可する(CIDRベースのルールは設定しない)。ローカルPCから直接RDSに繋がらないこと・EC2からは繋がることの両方を実際に検証する
6. **フロントエンドを別オリジンに配置したらバックエンドのCORS設定を忘れず更新する**
7. **AMIはSSMパラメータ経由で最新版を取得する**(ハードコードしない)。ただしCPUアーキテクチャ(arm64/x86_64)とインスタンスタイプの組み合わせを間違えないよう注意(今回はarm64指定のミスに気づいて修正した)
8. **Terraformは一気に全部作らず段階的に進める**(EC2→RDS→アプリデプロイ)と、問題が起きた際の切り分けがしやすい

## そのまま流用できそうな実装パターン
- `infra/`のTerraform構成: `provider.tf`を分離、tfstateはローカル管理、SSH鍵ペアはTerraformで新規生成(`tls_private_key` + `aws_key_pair` + `local_file`)、自分のIPは`data "http" "myip"`で自動取得してセキュリティグループに反映
- Dockerfileのマルチステージビルド: バックエンドは`gradle`イメージでビルド→`amazoncorretto`で実行、フロントエンドは`node`イメージでビルド→`nginx:alpine`で配信
- `.gitignore`にTerraformの`*.tfstate`・秘密鍵(`*.pem`)・`.terraform/`を必ず追加する

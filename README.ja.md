[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [العربية](README.ar.md) · [Kurmancî](README.ku.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

# NextTask

[ワークフローと受入確認（英語）](docs/WORKFLOW.md)

> この公開ドキュメントリポジトリは Framework 仕様に基づいています。実装、リリース、運用準備は個別に審査が必要です。Framework の元資料と履歴は保持されています。
>
> [原仕様](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextTask/README.md) · [計画と分析](https://github.com/human-centered-computing/nextroadmap/tree/main/NextTask)

> **ローカライズ標準:** 英語が正本・既定・フォールバックです。言語選択から 8 種類の文書を開けます。 [HCC ポリシー](https://github.com/human-centered-computing/.github/blob/main/POLICIES.md#10-multilingual-and-universal-design)

## リポジトリとモジュールの依存関係

- **独立した製品リポジトリ:** [NextTask](https://github.com/human-centered-computing/nexttask)
- [Framework リポジトリ一覧](https://github.com/human-centered-computing/nextlife-framework/blob/main/README.md)

**関連するモジュールとリポジトリ（設計上の参照で、実行時の統合を示すものではありません）：**

- [NextID](https://github.com/human-centered-computing/nextid) · [Framework 仕様](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextID/README.md)
- [NextRole](https://github.com/human-centered-computing/nextrole) · [Framework 仕様](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextRole/README.md)
- [NextVoice](https://github.com/human-centered-computing/nextvoice) · [Framework 仕様](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextVoice/README.md)
- [NextProject](https://github.com/human-centered-computing/nextproject) · [Framework 仕様](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextProject/README.md)

## 目的

担当割り当て、状況追跡、期限、チーム調整を扱う NextLife のアプリ作業領域です。

## フィードバックの連携と役割分担

すべてのフィードバックを **（1）返答**、**（2）運用タスク**、**（3）組織変革プロジェクト**の観点で評価します。実行可能な割り当てが必要な場合、NextTask は**運用タスクのみ**を担当します。各タスクは発端となったフィードバック、担当部門、期限、更新、完了証拠に結び付けます。タスクが不要なら、ダミーを起票せず元の評価に理由を記録します。

再発性・構造的な問題には、NextTask での当面の措置と [NextProject](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextProject/README.md) での長期プロジェクトの両方が必要な場合があります。NextProject は関連する実施タスクをここに作成できます。タスクを終えても、元のフィードバックは自動で閉じず、持続的な改善も証明しません。受付と自動連携は提案で、ここには未展開です。

## アーキテクチャ

アプリケーション固有の設定、インターフェース、連携はここで管理します。共有のオープンソース Core コンポーネントは独立してバージョン管理し、このモジュールに複製せず [中央 Core カタログ](https://github.com/human-centered-computing/nextlife-framework/blob/main/Core/README.md)から参照します。

## 既存の作業

個人の NextLife リポジトリには [既存のアプリ作業領域 NextTask](https://github.com/muratdelen/NextLife/tree/main/apps/NextTask)があります。将来の評価と移行の参考資料であり、**ソースコードや構成はここにコピーされていません**。移行前に依存関係、ライセンス、プライバシー、秘密情報を確認してください。

**状態:** ドキュメントの土台のみです。移行されたアプリケーションの実装はこのリポジトリにはまだありません。

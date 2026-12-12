<!-- Managed adapter: source codex-master-rules/templates/dual-agent/CLAUDE.md -->
@AGENTS.md

# Claude Code 連携

- 承認済み共通ルールとプロジェクト固有ルールをAGENTS.mdから読み込む。Claude Codeに存在しないCodex固有Tool/Skillは対応手段を使い、未実行を成功としない。
- Claude Codeは設計・実装・修正を主担当とし、独立保証が必要なら .codex/DUAL_AGENT.md を読み、Codexへcommit固定のレビューを依頼して修正・再検証する。小変更は単独で完了してよい。
- 同一のSpec・受入条件を守り、独立レビューの指摘を証拠に基づき処理。承認境界・Security・実効権限を変更せず、機密送信や新規課金を勝手に許可しない。

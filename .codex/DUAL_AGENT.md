# Claude Code × Codex — Dual Agent HOTL

このファイルの正本は codex-master-rules の rules/DUAL_AGENT.md。配布版は .codex/DUAL_AGENT.md。必要時だけ読む。AGENTS.md の承認境界・Security・固有ルールが優先し、ここから権限を追加しない。登録済みrepoだけに適用する。今回の導入は運用契約と検証基盤であり、モデル性能改善の実証ではない。

## 1. 最小の協調開発

- 人間 / ChatGPT: 目的、承認済み要件、受入条件、アーキテクチャの重要判断、権限と費用上限。
- Claude Code: 原則として設計・実装・単体/結合テスト・修正を担当。Codex: 原則として独立レビュー・結合/E2E/Security検証・リリース証跡を担当。
- 1タスク1主担当。L0/L1の低リスク局所変更は単独で完了してよい。独立保証が必要な変更で連携し、必要性が証明できない常時複数Agent/Reviewerを増やさない。対応CLI/権限がなければ同じ証跡契約で安全な単独実行またはHUMAN CHECK。
- 独立レビュー担当は対象実装を書き換えない。指摘を実装担当へ返し、修正後の新しいcommitを再レビューする。共有ファイルの同時writeを禁止し、独立作業だけWorktreeへ分離する。

## 2. Spec / Steering / Boundary

- Spec: 承認済み要件・設計・タスク・受入条件・正常/異常系・対象外・検証方法を先に特定。既存docs、Issue、ADR、PROJECT.yamlを優先し、別の正本を作らない。小変更で不要な文書を増やさない。
- Steering: ClaudeはCLAUDE.mdからAGENTS.mdをimportし、CodexはAGENTS.mdを使う。両者は同一commit・同一承認済み資料を必要範囲だけ検索する。Codex固有Skill/CLIはClaudeの対応機能を確認して代替し、未提供機能を実行済みとしない。
- Boundary: 自然言語は安全保証ではない。実効Sandbox、Hooks、権限、Git保護、CI、DB/port/環境の分離を確認する。未知の接続/外部送信・本番権限・認証・課金・削除の拡大は行わない。未承認外部AIへの機密送信禁止。Claudeのpermission bypass、Codexのsandbox bypass、Hook trust回避を使わない。
- Claudeは /memory または /context、/status、claude doctor で読込み・設定を確認。Codexは既存harness-checkと実効設定を確認。設定ファイルの存在と有効性を混同しない。

## 3. コミット固定の引継ぎと反復

共有ツールはローカルの正本 checkout にある scripts/shared/dual_agent.py（Python 3.11+、Git）。新しい常駐Agent、MCP、有料サービスは必須としない。実行環境に正本やCLIがなければ手動で同等のcommit/Spec/証跡を照合し、未実行の自動化を成功扱いしない。

1. 承認済みSpecの索引JSONを、実装前の基準commitに含める。templates/dual-agent/spec.example.json を参考に、goal、scope、references、acceptance、checks、riskを記載。秘密や個人情報を入れない。参照資料を複製しない。
2. Claudeが専用branch/worktreeで承認範囲を実装・テストし、対象だけcommitする。ユーザー差分を破壊せずcleanにできない場合はhandoffを停止する。
3. prepareで基準commit、HEAD、Spec SHA-256、変更範囲、必要な受入/検証IDを照合。Specと承認済み参照資料の無断変更・古い証跡・範囲外差分を拒否する。
4. 権限・モデル送信先・費用予算・MCP/Hookの実効安全性を確認済みの場合のみreview --authorize-providerでCodexのread-only構造化レビューを1回実行。レビュー結果のJSONを実装担当に返す。フラグは既存の承認を記録するだけで、新しい許可ではない。未承認ならprepareまで。
5. Codexの別検証セッションまたは既存CIで実際のテストを実行し、head/spec_sha256/roundと必要な各check・acceptanceのstatus/refを対応付ける。実装担当が期待値や必須テストを通過目的で変えることを禁止。gateはレビューと証跡の整合を確認するが、証拠の真正性や本番の安全性は別途確認する。
6. FAILは指摘の根拠を確認してClaudeへ返し、修正・新commit・再検証。初期上限は最大3回。既存タスク状態にroundを記録し、同じtaskで1に戻さない（CLIの引数制限だけでは複数sessionの実行回数を強制できない）。同一原因の未解消が続く場合は原因工程に戻り再計画、実証不能な重大判断はHUMAN CHECK。PASS構造だけでマージ/公開しない。

例（PowerShell。BASEには実装前の承認済み40桁commitを指定し、SPECはそのcommitに存在するrepo相対パス。OUTはrepo外の未存在ファイル。コマンドは同じcheckoutで実施）:

    $tool = "$HOME/.codex-master-rules/scripts/shared/dual_agent.py"
    python $tool prepare --repo . --base $BASE --spec $SPEC --round 1
    python $tool review --repo . --base $BASE --spec $SPEC --round 1 --authorize-provider --out $OUT
    python $tool gate --repo . --base $BASE --spec $SPEC --round 1 --review $OUT --evidence $EVIDENCE

reviewは1回のモデル呼び出しだけ。timeout/失敗時は未検証・停止とし、課金を伴う無制限再試行をしない。CLIやアカウントの利用可否は端末で検証。gateが返す READY_FOR_RELEASE_REVIEW は構造・freshnessの合格であり、本番承認/全体PASSではない。既存Auto-Approval GateとUser Acceptance Gateを必ず適用する。JSON例は正本templates/dual-agent/を参照。

## 4. 検証・E2E・リリース

- Build/Unit/Integration/Static/Securityを変更リスクで選択。既存Playwright/Cypress/APIテストを優先し、UIの主要操作・画面反映・永続化・権限拒否・異常系を本番相当の隔離環境で検証。E2Eは重要業務フローに限定し、全件E2EやAIによる毎回手操作を強制しない。
- テストは決定論的な期待値、正常/異常、証拠refを持つ。機密のないテスト専用データ、スクリーンショット/traceは必要時のみ、失敗時中心・既存の保存期限で管理。無断削除はしない。
- デプロイは既存CI/CD・IaCを優先し、staging隔離、dry-run/差分、費用上限、権限、rollback、smoke、監視を証拠化。正式公開、本番不可逆操作、上限超過、重大権限変更は既存HUMAN CHECK。特定クラウド/Amplify/Kiroを一律採用しない。

## 5. Bot / 運用 / 継続改善

- 反復処理はまず既存CIの決定論的checkへ。CI失敗、依存監査、不要コード検出、ログ/異常通知はread-only検出→証跡→必要なPR提案。自動削除・本番修復・権限変更を許さない。Botを導入する場合はowner/trigger/対象/最小権限/費用/頻度/停止/rollbackを定義し、課金/外部送信/定期稼働を未承認で有効化しない。
- 既存のharness_records.pyとExperience/Evalを共用し、Claude/Codex/dualの実行方式、base/head、model/effort、必要な証跡、時間、各providerのToken/料金、人間修正時間、成功/失敗を比較可能に記録。取得不能はnull、モデル別のプラン利用量を推測換算しない。再利用する成功/失敗はマスク済みの検証済み最小記録のみ。
- 代表課題の単独/連携を同一仕様・commit・fixture・権限・予算で複数回比較し、重大Security回帰0・品質非劣化・実測改善を確認してから安定採用。10倍/100倍を事実・目標達成として扱わない。

## 6. 統合Benchmarkの実行

既存v3 run schemaを再利用し、repo/fixture/test/permission/cache条件と承認済みSpecを固定する。codex/claude/dualの3方式で同じtask_idとpair_id、各task最低3試行を実測し、mode別の標準run配列をローカルのJSONへ記録（specsはtask_id→Spec SHA-256、modesは方式→run配列）。dualでは全Agent・失敗試行・retryを含め、取得不能値はnull。個別providerの利用枠は混合換算しない。

    python $tool benchmark --repo . --runs $RUNS

MEASUREDは比較用入力・主要実測の整合であり、優位性やStable昇格を示さない。欠測・条件不一致はUNVERIFIED。既存v3の集計と品質/安全性基準を併用し、費用やTokenの単位が異なる場合は直接比較を避ける。参考: templates/dual-agent/benchmark-plan.md。

## 参考・復旧

2026-12-11動画 https://youtu.be/2LPAM2V2zBY のSpec/Steering/Boundary、Loop、Deploymentの考え方を抽出。公式資料: https://code.claude.com/docs/en/memory および https://developers.openai.com/codex/cli/reference/ 。PRの通常revertで復旧。既存のプロジェクト固有ルール・Skill・モデル・権限設定を保持する。

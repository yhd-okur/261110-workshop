<!-- code-to-doc-findings
{
  "schemaVersion": 1,
  "scope": "order-import-batch-entry-to-service",
  "sourceCommit": "a8793328c50f436ea073cba0fa2ea8ce826e4d65"
}
-->
# Findings: 受注 CSV 取り込み（バッチ入口〜取り込みサービス）

| ID | Claim | Evidence | Type | Decision | Reason | Decided by |
|---|---|---|---|---|---|---|
| F-001 | バッチ CLI は認証済み Actor に `BATCH` 権限を要求する。 | [[source:wholesale-batch/src/main/java/jp/co/tsubame/wholesale/batch/BatchMain.java#L44-L55]] | fact | pending |  |  |
| F-002 | `import-orders` の実行経路では `SALES` または `MANAGER` 権限を要求する。 | [[source:wholesale-batch/src/main/java/jp/co/tsubame/wholesale/batch/BatchOrchestrator.java#L35-L39]] | fact | pending |  |  |
| F-003 | 受注グループ処理の前に、入力全体から複数回出現する `external_key` を先行走査する。 | [[source:wholesale-batch/src/main/java/jp/co/tsubame/wholesale/batch/BatchOrchestrator.java#L64-L75]] [[source:wholesale-batch/src/main/java/jp/co/tsubame/wholesale/batch/OrderCsv.java#L23-L37]] | fact | pending |  |  |
| F-004 | `OrderCsv` は `external_key` が連続して一致する行を1つの `OrderGroup` にまとめる。 | [[source:wholesale-batch/src/main/java/jp/co/tsubame/wholesale/batch/OrderCsv.java#L39-L56]] | fact | pending |  |  |
| F-005 | `BatchRowService` は `import-orders` の行タスクを `OrderImportService.importDraft` に渡す。 | [[source:wholesale-batch/src/main/java/jp/co/tsubame/wholesale/batch/service/BatchRowService.java#L55-L62]] | fact | pending |  |  |
| F-006 | 新規キーの取り込みでは `OrderImportService` が `OrderService.saveDraft` を呼び出す。 | [[source:wholesale-batch/src/main/java/jp/co/tsubame/wholesale/batch/service/OrderImportService.java#L34-L39]] [[source:wholesale-batch/src/main/java/jp/co/tsubame/wholesale/batch/service/OrderImportService.java#L61-L75]] | fact | pending |  |  |

## Unknowns

なし。ここでは指定範囲のソースコード経路を記録し、実行時観察は行っていない。

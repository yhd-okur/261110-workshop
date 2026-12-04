---
owner: ""           # person or team responsible for this document (people fill it)
sourceRevision: ""  # commit the evidence was last checked against (people fill it at review)
reviewedAt: ""      # YYYY-MM-DD of the last human review
reviewBy: ""        # YYYY-MM-DD by which people re-read it, even without drift
---
# ADR-0001: 受注 CSV の重複商品行の扱い

- Status: proposed
- Scope: `import-orders` における同一受注グループ内の重複 `product_code` の処理
- Related As-Is documents: `docs/as-is/findings/order-import.md`, `docs/as-is/observations.md`

## Context

- 現行コードはグループ内の商品コードを集合で検査し、重複時に `orderImport.duplicateProduct` と商品コードを含むメッセージで例外にする。[[source:wholesale-batch/src/main/java/jp/co/tsubame/wholesale/batch/OrderGroup.java#L71-L83]]
- サンプル `CSV-ORDER-DUPLICATE` は商品コード `P001` の行を2行含む。[[source:samples/orders-rejections.csv#L6-L7]]
- Findings の F-003 は pending で、内容は重複した `external_key` の先行走査であり、重複商品行の実行時結果を確定する根拠ではない。F-003
- OBS-001 は観察表の未記入テンプレートであり、実行時観察はまだ記録されていない。`[[runtime:OBS-001]]` は未確認のため根拠として扱わない。
- CHAR-ORD-001 は拒否コード、受注未作成、終了コード3を期待値として記述しているが、テストは未実行である。[[test:tests/characterization/order-import.characterization.test.mjs#CHAR-ORD-001]]

## Options

| Option | Benefits | Costs and risks | Affected facts and unknowns | Behavior changes |
|---|---|---|---|---|
| Retain：グループ全体を却下し、重複の説明は商品コードだけ | 現行のグループ検証と拒否コードを維持する。[[source:wholesale-batch/src/main/java/jp/co/tsubame/wholesale/batch/OrderGroup.java#L71-L83]] | メッセージから重複した入力行を特定できない。現行メッセージが商品コードだけを示す。[[source:wholesale-batch/src/main/java/jp/co/tsubame/wholesale/batch/OrderGroup.java#L81-L83]] | CHAR-ORD-001 はこの拒否結果を期待しているが未実行。OBS-001 は未記録。[[test:tests/characterization/order-import.characterization.test.mjs#CHAR-ORD-001]] | なし |
| グループ全体を却下し、メッセージに重複行番号を加える | 拒否範囲とエラーコードを保ったまま、入力上の重複箇所を示せる。現行コードはグループ検証時に重複商品を検出する。[[source:wholesale-batch/src/main/java/jp/co/tsubame/wholesale/batch/OrderGroup.java#L71-L83]] | エラーメッセージが変わる。物理行番号の算出と表示形式を定義する必要がある。 | CHAR-ORD-001 はメッセージを比較しないため、行番号追加だけではその期待値を変えない。テストは未実行。[[test:tests/characterization/order-import.characterization.test.mjs#CHAR-ORD-001]] OBS-001 は未記録。 | メッセージに行番号を追加する。拒否範囲はグループ全体のまま。 |
| 重複した行の数量を合算して取り込む | 同一商品の複数行を一つの数量として受け付けられる。 | 現行の拒否挙動から受注作成へ変わり、合算後数量の検証規則を定める必要がある。現行コードは各行の重複を検出した時点で拒否する。[[source:wholesale-batch/src/main/java/jp/co/tsubame/wholesale/batch/OrderGroup.java#L71-L85]] | CHAR-ORD-001 の拒否、受注未作成、終了コード3という期待値は変更が必要。未実行のため現行実測値は未確認。[[test:tests/characterization/order-import.characterization.test.mjs#CHAR-ORD-001]] | 重複行を含むグループが拒否から取り込みに変わる。 |
| 2行目以降だけを却下し、最初の行で受注を作る | 重複グループ内の最初の行を受注に反映し、後続行を個別に扱える。 | 現行の検証はグループ全体の `validate` で重複時に例外を出すため、部分成功の結果表現と保存単位を定義する必要がある。[[source:wholesale-batch/src/main/java/jp/co/tsubame/wholesale/batch/OrderGroup.java#L71-L85]] [[source:wholesale-batch/src/main/java/jp/co/tsubame/wholesale/batch/service/BatchRowService.java#L55-L62]] | CHAR-ORD-001 はグループ全体が拒否され受注がない期待値のため、行単位の結果を表せるテストへの変更が必要。未実行のため現行実測値は未確認。[[test:tests/characterization/order-import.characterization.test.mjs#CHAR-ORD-001]] | 受注グループ全体の拒否から、先頭行の受注作成と後続行の個別却下に変わる。 |

## Characterization tests

- Must stay green: `CHAR-ORD-002` は別のグループ検証（得意先不一致）を固定する。どの案でも対象外の挙動として維持する。[[test:tests/characterization/order-import.characterization.test.mjs#CHAR-ORD-002]]
- Would need an approved change: Option 3 では `CHAR-ORD-001` の拒否・未作成・終了コードの期待値を取り込み結果に合わせて変更する必要がある。Option 4 ではグループ単位の期待値を行単位の結果に置き換える必要がある。[[test:tests/characterization/order-import.characterization.test.mjs#CHAR-ORD-001]]
- `CHAR-ORD-001` と `CHAR-ORD-002` はこの環境では未実行であり、緑であることは未確認。[[test:tests/characterization/order-import.characterization.test.mjs#CHAR-ORD-001]] [[test:tests/characterization/order-import.characterization.test.mjs#CHAR-ORD-002]]

## Decision

<!-- Human only. Copilot must not fill this section. -->

## Rationale

<!-- Human only. -->

## Decided by / Date

<!-- Human only. -->

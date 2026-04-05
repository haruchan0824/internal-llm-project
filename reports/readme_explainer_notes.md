# README Explainer Notes (Interview Prep)

このメモは README を口頭で説明するための補助資料です。  
主張は、実装ファイル・実行スクリプト・`outputs/` / `reports/` に存在する成果物に限定します。

## 1. Project overview

### What I must explain (1–3 sentences)
- このPoCは、技術PDFのRAG、議事録構造化、構造化結果からの根拠検索を1本の流れで検証するために作った。  
- 目的は本番運用ではなく、内部LLM活用の設計と評価の現実的な検証。

### Technical details I must understand
- READMEの概要は3機能を明示: RAG / meeting structuring / bridge。
- meeting要約の実装は `src/internal_llm/meeting/summarize.py`。
- meeting→retrievalのブリッジは `meeting_summary/connect_proposal_to_rag.py`。

### Evidence in this repository
- `README.md`
- `src/internal_llm/meeting/summarize.py`
- `meeting_summary/connect_proposal_to_rag.py`
- `outputs/sample_meeting.summary.json`
- `outputs/sample_meeting.summary.proposal_support.json`

### What NOT to overclaim
- E2Eがあることと、本番品質は別物。
- 大規模運用・高可用性・監視設計は実装範囲外。

### Likely follow-up questions
- 「3機能のうち、どこまでが自動でどこから人手か？」
- 「Bridgeがなぜ必要か？」
- 「PoCとしての成功条件は何か？」

## 2. Why this project matters

### What I must explain (1–3 sentences)
- 議事録整理と技術資料検索を分断せずに接続した点が実務的価値。  
- 生成品質だけでなく、評価可能性と説明可能性を重視している。

### Technical details I must understand
- meeting評価で required fields・推測フラグを確認する実装。
- バッチ集計で傾向を可視化する実装。

### Evidence in this repository
- `src/internal_llm/evaluation/meeting_structuring.py`
- `src/internal_llm/batch_eval_summary.py`
- `outputs/batch_eval.md`
- `outputs/batch_eval_summary.md`

### What NOT to overclaim
- 評価の存在 = 厳密な学術評価、ではない。
- 統計的有意性や他システム比較は未実施。

### Likely follow-up questions
- 「評価が小規模でも意味がある理由は？」
- 「人手確認項目を残す判断理由は？」

## 3. Key features

### What I must explain (1–3 sentences)
- 機能は「検索」「構造化」「評価」「集計」「橋渡し」の5点。  
- `scripts/` が実行入口、`src/internal_llm/` がロジック本体。

### Technical details I must understand
- 要約CLI: `scripts/run_meeting_summary.py`
- 評価CLI: `scripts/run_meeting_eval.py`
- 集計CLI: `scripts/batch_eval_summary.py`
- 設定読込: `src/internal_llm/utils/config.py`

### Evidence in this repository
- `scripts/run_meeting_summary.py`
- `scripts/run_meeting_eval.py`
- `scripts/batch_eval_summary.py`
- `src/internal_llm/utils/config.py`

### What NOT to overclaim
- configは軽量YAML読込のみ（高度な設定基盤ではない）。
- 機能はPoCに必要な範囲に限定。

### Likely follow-up questions
- 「なぜ軽量configに留めたのか？」
- 「scriptsとsrcを分ける利点は？」

## 4. Repository structure

### What I must explain (1–3 sentences)
- `src/` に再利用ロジック、`scripts/` に薄いCLI、`configs/` に非機密既定値を配置した。  
- 既存利用互換のため `meeting_summary/` と `tools/` のラッパーを保持している。

### Technical details I must understand
- 旧CLIは新CLIや`src`実装へ委譲する構成。
- 完全移行ではなく段階移行（`MIGRATION_PLAN.md`）。

### Evidence in this repository
- `README.md`
- `MIGRATION_PLAN.md`
- `meeting_summary/summarize_meeting.py`
- `meeting_summary/eval_meeting_structuring.py`
- `tools/batch_eval_summary.py`

### What NOT to overclaim
- 「移行完了」とは言わない（まだ互換層あり）。
- 単一の最終アーキテクチャに固定済みとは言わない。

### Likely follow-up questions
- 「互換層をいつ外す予定か？」
- 「移行中の品質担保方法は？」

## 5. Quickstart

### What I must explain (1–3 sentences)
- READMEのQuickstartは、実際に存在するコマンドだけを掲載している。  
- 初期検証は `scripts/` パスを使うのが推奨。

### Technical details I must understand
- 要約→評価→集計→retrieval評価の順で実行可能。
- 一部処理は `OPENAI_API_KEY` が必要。

### Evidence in this repository
- `README.md`
- `scripts/run_meeting_summary.py`
- `scripts/run_meeting_eval.py`
- `scripts/batch_eval_summary.py`
- `eval/eval_retrieval.py`

### What NOT to overclaim
- すべてオフラインで再現できるとは言わない。
- APIキー不要と誤解させない。

### Likely follow-up questions
- 「最小再現でどの順に実行する？」
- 「失敗時にまずどこを確認する？」

## 6. Pipeline / architecture

### What I must explain (1–3 sentences)
- 流れは「meeting summary生成→summary評価→必要に応じてproposal_directionsを根拠検索へ接続」。  
- retrieval評価は別系統でHit@k/MRRを確認する。

### Technical details I must understand
- 要約生成: `src/internal_llm/meeting/summarize.py`
- 評価生成: `src/internal_llm/evaluation/meeting_structuring.py`
- バッチ集計: `src/internal_llm/batch_eval_summary.py`
- bridge: `meeting_summary/connect_proposal_to_rag.py`

### Evidence in this repository
- `outputs/sample_meeting.summary.json`
- `outputs/sample_meeting.summary.proposal_support.json`
- `outputs/batch_eval.md`
- `outputs/batch_eval_summary.md`

### What NOT to overclaim
- 完全自動意思決定パイプラインとは言わない。
- bridge結果の品質保証を断言しない。

### Likely follow-up questions
- 「どこで失敗しやすい？」
- 「各ステップの入出力フォーマットは？」
- 「結合テストはあるか？」

## 7. Evaluation

### What I must explain (1–3 sentences)
- retrievalは `eval/eval_retrieval.py`、meetingは `run_meeting_eval.py` + `batch_eval_summary.py` で評価する。  
- 既存の成果物は `outputs/` と `reports/evaluation_summary.md` で確認できる。

### Technical details I must understand
- retrieval: Hit@k / MRR、`--mode compare` あり。
- meeting: required fields、件数系、推測フラグ、human checklist。
- batch summary: global-schemaの`*.eval.json`を集約。

### Evidence in this repository
- `eval/eval_retrieval.py`
- `scripts/run_meeting_eval.py`
- `scripts/batch_eval_summary.py`
- `reports/evaluation_summary.md`
- `outputs/batch_eval.md`
- `outputs/batch_eval_summary.md`

### What NOT to overclaim
- 厳密な網羅評価や外部ベンチマーク比較は未実施。
- retrievalの評価結果が恒常的に高性能と断言しない。

### Likely follow-up questions
- 「何が評価できて何が未評価か？」
- 「評価指標を増やすなら何を追加する？」

## 8. Safety and privacy

### What I must explain (1–3 sentences)
- プロンプト側で推測抑制を明示し、評価側で推測表現フラグを検知している。  
- 秘密情報は `.env` 管理、マスキング補助も実装済み。

### Technical details I must understand
- 推測抑制テンプレート: `src/internal_llm/meeting/templates.py`
- 推測表現検知: `src/internal_llm/evaluation/meeting_structuring.py`
- マスキング: `src/internal_llm/meeting/mask.py`

### Evidence in this repository
- `src/internal_llm/meeting/templates.py`
- `src/internal_llm/evaluation/meeting_structuring.py`
- `src/internal_llm/meeting/mask.py`
- `reports/evaluation_summary.md`

### What NOT to overclaim
- hallucinationゼロ保証はできない。
- マスキングは軽量ルールベースで完全匿名化ではない。

### Likely follow-up questions
- 「推測フラグの誤検知/見逃しへの対策は？」
- 「マスキングの限界は？」

## 9. Refactoring strategy

### What I must explain (1–3 sentences)
- フルリライトではなく、互換維持しながら段階移行した。  
- `src` と `scripts` の分離で、ロジック再利用性とCLI安定性を両立した。

### Technical details I must understand
- 旧パスはラッパー化、実装は `src/internal_llm/` へ。
- Step管理は `MIGRATION_PLAN.md`。

### Evidence in this repository
- `MIGRATION_PLAN.md`
- `meeting_summary/*.py`（互換ラッパー）
- `tools/batch_eval_summary.py`（互換）
- `scripts/*.py`

### What NOT to overclaim
- 「完全に整理済み」とは言わない。
- リファクタで機能改善まで完了したとは言わない（主目的は構造整理）。

### Likely follow-up questions
- 「なぜ今この分離が必要だったか？」
- 「互換層の撤去タイミングは？」
- 「次の移行優先度は？」

## 10. Limitations

### What I must explain (1–3 sentences)
- これはPoCで、評価範囲・データ規模・運用機能に限界がある。  
- ただし、限界はREADMEとreportsで明示し、主張を抑制している。

### Technical details I must understand
- READMEのLimitationsに記載済み制約を説明できること。
- `reports/evaluation_summary.md` と整合した評価範囲説明。

### Evidence in this repository
- `README.md`（Limitations）
- `reports/evaluation_summary.md`
- `outputs/` の現存成果物

### What NOT to overclaim
- 本番導入済み・大規模検証済みとは言わない。
- 安定SLAや運用実績を示唆しない。

### Likely follow-up questions
- 「最も大きな技術的負債は？」
- 「次に潰すべき制約は？」

## 11. Future work

### What I must explain (1–3 sentences)
- 次は `reports/` を中心に再現性資料（失敗例、図、比較条件）を厚くする。  
- その後、bridge/compose系の段階移行を進める。

### Technical details I must understand
- READMEのFuture work項目と、MIGRATION_PLANの次ステップを整合して話す。
- 未来案は「実装済み」と混同しない。

### Evidence in this repository
- `README.md`（Future work）
- `MIGRATION_PLAN.md`
- `reports/evaluation_summary.md`

### What NOT to overclaim
- 未実装機能を「すぐ使える」と言わない。
- 将来改善の効果を数値で断言しない。

### Likely follow-up questions
- 「3か月で何を完了させる？」
- 「改善優先順位の基準は？」
- 「評価改善と実装改善、どちらを先にする？」

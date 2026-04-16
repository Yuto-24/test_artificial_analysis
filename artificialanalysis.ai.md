# artificial analysis

## About

- AI モデル・ Agent の 比較サイト
- 比較はできるが、ベンチマークではない
- ランキング形式では無い

## Model Eval

- Artificial Analysis Intelligence Index
    - GDPval-AA
    - 𝜏²-Bench Telecom
    - Terminal-Bench Hard
    - SciCode
    - AA-LCR
    - AA-Omniscience
    - IFBench
    - Humanity's Last Exam
    - GPQA Diamond
    - CritPt.
- GDPval-AA
- APEX-Agents-AA
- 𝜏²-Bench Telecom
- Terminal-Bench Hard
- SciCode
- Artificial Analysis Long Context Reasoning
- AA-Omniscience: Knowledge and Hallucination
- IFBench
- Humanity's Last Exam
- GPQA Diamond
- CritPt
- Artificial Analysis Openness Index
- MMLU-Pro
- Global-MMLU-Lite
- LiveCodeBench
- MATH-500
- AIME 2025
- MMMU-Pro

## Agent benchmarks

### GDPval-AA (Real World Knowledge Work)

- [openai/gdpval](https://huggingface.co/datasets/openai/gdpval) データセット向けにAAが作成した評価フレームワーク
- 220 のタスク (データセットのROW) からなる
- 業務成果物を反映する多様な出力を生成することが求められる
- Dataset の中身は、wav, pdf, office, zip 等からなる

#### 手法

- [Harness](https://github.com/ArtificialAnalysis/Stirrup)
    - Web Fetch
    - Web Search
    - View Image
    - Run shell
    - Finish
- 100 turn
- output at least 1 file
- ELO of their outputs (Evaluate by `Gemini 3.1 Pro Preview`, using Bradley-Terry model and compute bootstrapped confidence interval)
- Remarks:
    - If sum of the turn history exceed 70% of context length, need to summarize the situation

### APEX-Agents-AA (Agentic Workflows)

- 480 タスクのうち、452 タスクを評価
- 3回平均の得点
- pass@1 方式 (すべての評価項目を満たし場合にのみ合格)
- Agent Harness (Stirrup), 上限 200 turn
- Archipelago 環境 (エージェントの管理レイヤー) 内で動作
    - MCP サーバを介してワークプレイスツールにアクセス
    - エージェントは、ツールを明示的に管理する必要がある
    - Todo 管理をし、完了前に全てがクリアになっている必要がある
- ジャッジ：Gemini 3 Flash, 'low' reasoning

#### Datasets

- 構成
    - タスク数：合計480件(職種別160件)
    - ワールド(タスクを実施するための環境)：合計33(銀行10、コンサルティング11、法律12)
    - 評価基準：二値分類 (ルーブリック一致)。1タスクあたり平均約4つ。
    - 理想的な出力：すべてのタスクに提供されます
    - ワールドアセット：ファイル＋メタデータ
- Web 検索はできない
- ワールドに含まれるもの：カレンダー・チャット・コード実行・ドキュメント・ファイルシステム・メール・PDF・スプレッドシート・プレゼンテーション
- タスク：ファイルの編集や、新規ファイルの作成も含まれる

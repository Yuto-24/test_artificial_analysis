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

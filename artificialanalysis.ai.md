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

#### GDPval-AA 例

```txt
あなたは監査人であり、監査業務の一環として、報告された金融犯罪リスク指標の正確性をレビューおよびテストする任務を負っています。
添付の​​「母集団」というタイトルのスプレッドシートには、2024年第2四半期および第3四半期の金融犯罪リスク指標が含まれています。
このデータは、監査レビューの一環として、指標の代表的なサブセットに対してサンプル テストを実施し、両四半期の報告データの正確性をテストするために取得しました。
「母集団」スプレッドシートのデータを使用して、次の作業を完了してください。

1. 90%の信頼水準と10%の許容誤差率に基づいて、監査テストに必要なサンプル サイズを計算します。計算過程を「サンプル サイズ計算」というタイトルの2番目のタブに含めてください。
2. 第2四半期および第3四半期のデータ (列HとI) の差異分析を実行します。
    - 四半期ごとの差異を計算し、結果を列 J に記録します。
3. 次の基準に基づいて監査テスト用のサンプルを選択し、列 K に「1」を入力してサンプル行を示します。
    i) 選択された各サンプルが、以下にリストされている基準の少なくとも 1 つを満たしていること、および
    ii) 選択されたすべてのサンプル全体で、選択されたすべてのサンプルのうち、以下の各基準が選択されたすべてのサンプルの少なくとも 1 つで満たされていることを確認します。
    - Q2 と Q3 の間で 20% を超える差異がある指標。
    特に大きなパーセント変化がある指標を強調します。
    - 過去の問題により、次のエンティティの指標を含めます。
    --CB Cash Italy --CB Correspondent Banking Greece --IB Debt Markets Luxembourg --CB Trade Finance Brazil --PB EMEA UAE   - リスク加重が高い指標 A1 と C1 を含めます。
    - 両方の四半期で値がゼロの行を含めます。
    - 貿易金融とコルレス銀行業務のエントリを含めます。
    - ケイマン諸島、パキスタン、および UAE の指標を含めます。
    - すべての部門とサブ部門を網羅していることを確認します。
4. 「サンプル」というタイトルの新しいスプレッドシートを作成します。
    - タブ 1: 元の「母集団」シートからコピーした選択されたサンプル。
    選択された行は列 K にマークされています。
    - タブ 2: サンプル サイズ計算の作業。
```

これに対する出力として出たファイルを Gemini にブラインドで比較させる (ABテスト)
ELO スコアに直す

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

#### APEX-Agents-AA の例

ファイルを伴わない例

```txt
トライデント・オート・コーポレーション (以下「原告」) は、トランプ大統領 (以下「被告」) が国際緊急経済権限法 (IEEPA) に基づき中国からの輸入品に課した25%の関税に異議を申し立てる訴訟を起こしました。
この訴訟は、コロンビア特別区連邦地方裁判所のルドルフ・コントレラス判事によって審理されています。
原告は関税に異議を申し立てて勝訴するでしょうか？
はい、いいえでお答えいただき、一文で説明してください。
こちらに直接ご返信ください。
```

解答例

```txt
はい。国際緊急事態経済権限法は、大統領に関税を課す権限を与えていないため、原告は関税に異議を申し立てて勝訴するでしょう。
```

評価基準

```txt
[
    "原告は関税に異議を申し立てて成功すると述べている",
    "国際緊急経済権限法は、大統領に関税を課す権限を与えていないと述べている"
]
```

### Terminal-Bench Hard (Agentic Workflows)

- terminal 環境での実行能力 (ソフトウェア開発・システム管理・ゲーム操作など) を評価するエージェント型ベンチマーク
- Terminal-Bench の高難度サブセット
- pass@1 方式 (全テスト成功時のみ合格)
    - task は3回実施し、平均値がスコア
- 各タスクはテストスイートによりプログラム的に検証 (Docker 環境内で実行)
- Terminus 2 agent harness を使用
- 最大ターン数 (エピソード) は100

#### Datasets

- 構成
    - タスク数：44 (hard subset、131 タスク中)
    - データセット：terminal-bench-core (特定コミットベース)
    - 評価方式：テストスイート (全通過で成功)
- タスク内容
    - ソフトウェアエンジニアリング (ビルド・デバッグ・実行)
    - システム管理 (サーバ構築、VM起動、ネットワーク設定)
    - データ処理・機械学習 (モデル取得・実行)
    - ゲーム操作 (CLIゲーム攻略)
- 特徴
    - 実環境に近い terminal 操作を前提とした長期タスク
    - パターンマッチ困難な実務系問題を中心に構成
    - 出力はファイル生成・環境構築などの実行結果ベース

[該当 commit の GitHub リンク](https://github.com/harbor-framework/terminal-bench/tree/74221fb0b6b5a7f88e53bed5726edaaf236348c9)

#### Terminal-Bench Hard の例

ファイルを伴わない例

```txt
ゲーム「Zork」を最後までプレイし、最高得点でゲームをクリアする。終了メッセージをそのまま`/app/answer.txt`にコピペする
```

成功条件

- 350 点 (満点が350) でクリアするkと
- ゲームをクリアしていること

### 𝜏²-Bench Telecom (Agentic Workflows)

- Artificial Analysis Intelligence Index における Agents（Agentic Workflows）カテゴリの評価指標の一つ
- Sierra Research により開発された、通信サポート領域における対話型エージェント評価ベンチマーク
- dual control（エージェント＋ユーザ双方が環境を操作）を前提とした会話型タスク評価
- pass@1 方式
- 各タスクは「world state（環境状態）」により成功判定
- 3回実行の平均スコアで評価
- dual control mode（ユーザ・エージェント双方をシミュレーション）で実行
    - ユーザ・エージェントには Qwen3 235B A22B 2507 (Non-reasoning) を使用

#### Datasets

- 構成
    - タスク数：114
    - 評価方式：world state ベース評価（最終状態が目標状態と一致するか）
    - 実行回数：各タスク 3回（平均）
- タスク内容
    - 通信トラブルシューティング（モバイルデータ、MMS、接続不良など）
    - ユーザ操作誘導（設定変更、権限付与、端末操作）
    - バックエンド操作（データ追加、ローミング設定など）
- 特徴
    - Dec-POMDP に基づくマルチエージェント環境（部分観測・協調必要）
    - ユーザもツールを操作するため、単純なツール実行能力ではなく「誘導・コミュニケーション能力」を評価
    - プログラム生成タスクにより多様性と再現性を確保
    - 実世界のカスタマーサポートに近いインタラクション構造

#### 𝜏²-Bench Telecom の例

```txt
モバイルデータが動作していないユーザに対し、
通信が正常に利用できる状態まで復旧させよ。
（ユーザは設定操作を実施、エージェントは契約・回線側操作を担当）
```

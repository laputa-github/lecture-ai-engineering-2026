# 第3回 解答

## 演習

- 第1回（素のLLM）とエージェントの回答の違い：

[model] gemini-3.5-flash-lite
AIE2026の講座における「3レベル」とは、宿題の難易度や内容の構成を示す以下の3段階のことです。

1. **基礎**：講義内容の確認を行うレベル
2. **実装**：自分でコードを書いて取り組むレベル
3. **発展**：より高度な調査や試行錯誤を行うレベル

この3つのレベルのうち、どれか1つに取り組めばその回の宿題は完了となります（原則として採点は行われません）。ご自身の興味や理解度に合わせて選んでみてくださいね。

第1回

- `--trace` で見えたツール呼び出し（ツール名と引数）：

[model] gemini-3.5-flash-lite
講座の用語集によると、LoRAとQLoRAの違いは以下の通りです。

* **LoRA（Low-Rank Adaptation）**
  事前学習済みの重みは固定したまま、重みの更新分を2つの小さな行列の積（低ランク行列）で表し、その小さな行列だけを学習するPEFT（Parameter-Efficient Fine-Tuning）手法です。学習するパラメータが少なく、アダプタのファイルサイズも小さくなります。
* **QLoRA（Quantized LoRA）**
  ベースモデルの重みを4ビットなどに量子化してメモリを大幅に節約した状態で固定し、その上でLoRAによる学習を行う手法です。これにより、より大きなモデルを小さなGPUでも扱えるようになります。

関係する回：第2回

--- trace ---
[tool call]   search_glossary({'query': 'LoRA'})
[tool call]   search_glossary({'query': 'QLoRA'})
[tool return] search_glossary -> [{"term": "LoRA", "lecture": 2, "definition": "事前学習済みの重みは固定したまま、重みの更新分を2つの小さな行列の積（低ランク行列）で表し、その小さな行列だけを学習するPEFT手法。学習するパラ…
[tool return] search_glossary -> [{"term": "QLoRA", "lecture": 2, "definition": "ベースモデルの重みを4ビットなどに量子化してメモリを節約したうえで、LoRAで学習する手法。より大きなモデルを小さなGPUで扱える。本講座の第2…
[usage] RunUsage(cost=Decimal('0.0008744'), details={'text_prompt_tokens': 1198}, input_text_tokens=1198, input_tokens=1198, output_tokens=206, requests=2, tool_calls=2)

- 1つの質問での LLM 呼び出し回数（`requests`）：

requests=2

- 追加したツールと、docstring に書いた説明：

[make_quiz]
  指定した回の用語から1つを選び、確認問題と答えを返す。
  
  「第2回の確認問題を出して」「第3回の内容を復習したい」
  など、ユーザーが講義内容の復習や理解度確認のために
  問題を求めたときに使う。
  
  lecture には講義回の番号（1始まりの整数）を指定する。
  指定した回の用語からランダムに1つ選び、
  問題（question）と答え（answer）をJSON文字列で返す。
  引数: {"lecture": {"type": "integer"}}


## 宿題

- 取り組んだレベル：基礎

- やったこと：

app/agent.py の INSTRUCTIONSに以下を追加
- step by step で考える。

- 結果：

[model] gemini-3.5-flash-lite
LoRAとQLoRAの違いについて、ステップ・バイ・ステップで説明します。

1. **共通点（学習手法）**
   * どちらも、事前学習済みのベースモデルの重み自体は固定（凍結）し、モデルの一部（低ランク行列）だけを効率的に追加・学習する **PEFT（Parameter-Efficient Fine-Tuning）** という手法の一種です。これにより、学習コストを大幅に抑えることができます。

2. **LoRAの特徴**
   * 事前学習済みの重みを通常の精度（FP16やBF16など）で保持したまま、低ランクの更新分（LoRAアダプタ）を追加して学習します。

3. **QLoRAの特徴**
   * LoRAの仕組みをベースにしつつ、**ベースモデルの重みを4ビットなどに量子化**（圧縮）してメモリ消費量をさらに劇的に削減します。その上でLoRAの学習を行います。これにより、限られたGPUメモリでも、より大きなモデルのファインチューニングが可能になります。

---

* 関連する回：第2回

--- trace ---
[tool call]   search_glossary({'query': 'LoRA'})
[tool call]   search_glossary({'query': 'QLoRA'})
[tool return] search_glossary -> [{"term": "LoRA", "lecture": 2, "definition": "事前学習済みの重みは固定したまま、重みの更新分を2つの小さな行列の積（低ランク行列）で表し、その小さな行列だけを学習するPEFT手法。学習するパラ…
[tool return] search_glossary -> [{"term": "QLoRA", "lecture": 2, "definition": "ベースモデルの重みを4ビットなどに量子化してメモリを節約したうえで、LoRAで学習する手法。より大きなモデルを小さなGPUで扱える。本講座の第2…
[usage] RunUsage(cost=Decimal('0.0011319'), details={'text_prompt_tokens': 1498}, input_text_tokens=1498, input_tokens=1498, output_tokens=273, requests=2, tool_calls=2)

- 気づき・疑問：

応答に **共通点（学習手法）** が追加された
---
name: Extract Pain Points from X
on:
  workflow_dispatch:
    inputs:
      topic:
        description: "検索キーワードや注目分野"
        required: false
        default: "Web開発"

engine: openai
model: gpt-4o # Azure AI Foundryのデプロイ名に合わせて指定

network:
  allowed:
    - defaults
    - "api.tavily.com"
---

# 目的
X（Twitter）からユーザーの困りごとや不満を収集し、ソフトウェア開発につながる課題リストを作成してください。

# 手順
1. **Tavily検索の実行**:
   - `https://api.tavily.com/search` にPOSTリクエストを送信し、以下のクエリで検索を実行してください。
   - クエリ例: `("${{ inputs.topic }}" AND ("自動化したい" OR "使いづらい" OR "手作業で面倒" OR "こういうツールが欲しい")) site:x.com`
   - リクエストヘッダーに `Authorization: Bearer $TAVILY_API_KEY` を含めてください。

2. **課題の分析と抽出**:
   - 取得した検索結果テキストを読み込み、ソフトウェアで解決可能なペインポイントを特定してください。

3. **ファイルの出力**:
   - 抽出した内容を `output/extracted_pains.md` にMarkdown形式で書き出してください。
   - 出力フォーマット：
     - **課題の概要**
     - **元ツイートの文脈・悩み**
     - **想定されるソフトウェア解決アイデア**

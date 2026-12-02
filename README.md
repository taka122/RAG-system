# RAG-system

PDFを取得して分割し、埋め込み検索で関連箇所を探して回答するRAGの学習用デモです。中心となる実装は `colab_rag_demo.ipynb` です。

## 構成

- `colab_rag_demo.ipynb`: PDFの取得、分割、埋め込み、FAISS検索、回答生成
- `query_list.csv`: デモ用の質問
- `requirements.txt`: ローカル環境の依存パッケージ
- `.env.example`: APIキー設定の雛形

## 実行方法

1. Google Colabで `colab_rag_demo.ipynb` を開き、セルを順番に実行します。
2. ノートブックの設定セルで対象PDFのURLを確認し、必要に応じて公開可能な資料へ差し替えます。
3. 実行時に `OPENAI_API_KEY` を設定します。キーをノートブックやGitへ保存しないでください。
4. `query_list.csv` の質問を使い、検索結果と回答を確認します。

ローカルで依存パッケージを準備する場合:

```bash
python3.11 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## 処理の流れ

```text
公開PDF → テキスト抽出 → チャンク分割 → 埋め込み → FAISS検索 → LLM回答
```

これは学習用デモです。回答の正確性、引用の妥当性、外部PDFの利用条件を利用者が確認してください。外部APIの利用料金が発生する場合があります。

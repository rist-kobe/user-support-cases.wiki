# GitHub Pages ビューア

本節が GitHub Pages ビューアの公式な説明です。`tools/README.md` は補足として参照できる簡易ガイドです。`cases/` 配下のJSONをブラウザ上で閲覧できます。

- 公開URL: https://rist-kobe.github.io/user-support-cases/
- 機能: カテゴリ別一覧・キーワード全文検索・タグ絞り込み(支援タグ / 技術タグ)・詳細表示(`?case=` クエリパラメータまたはモーダル)

## GitHub Pages の有効化手順

GitHub Pages自体の有効化はリポジトリ設定のため、リポジトリの管理者が以下の手順で有効化してください。

1. GitHubリポジトリの **Settings** タブを開く
2. 左メニューの **Pages** を選択
3. **Build and deployment** の **Source** を `Deploy from a branch` に設定
4. **Branch** を `main` 、フォルダを `/docs` に設定して **Save**
5. 数分後、上記の公開URLでサイトが閲覧可能になります

## `docs/data/cases.json` の再生成方法

GitHub Pagesは `docs/` 配下のファイルしか配信できないため、`cases/**/*.json` を1つのJSONファイルに集約したものをビルド成果物として `docs/data/cases.json` に配置しています。

```bash
python scripts/build_pages_data.py
```

`main` ブランチへの push で `cases/**/*.json` に変更があった場合、GitHub Actionsワークフロー(`.github/workflows/pages-data.yml`)が自動的に `docs/data/cases.json` を再生成します。

---

# JSONフォーマット

```json
{
  "case_id": 1,
  "case_type": "performance_improvement",
  "problem": "...",
  "classification": "...",
  "support_tags": ["..."],
  "technical_tags": ["MPI","IO"],
  "support_content": "...",
  "support_result": "...",
  "document": "..."
}
```

---

# 利用例

- GitHub上での事例検索
- RAGの知識ベース
- LangChain/LlamaIndexへのインポート
- OpenWebUI、Difyのデータセット
- Microsoft Copilot等への参照データ

---

# 事例確認ツール (Streamlit)

JSON変換結果や技術タグを確認するための簡易検索ツールを提供しています。

## インストール

```bash
pip install streamlit pandas
```

## 起動

```bash
cd tools
streamlit run viewer.py
```

## 主な機能

- キーワード検索
- 技術タグ検索
- 種別による絞り込み
- 高速化倍率による絞り込み
- ノード数による絞り込み
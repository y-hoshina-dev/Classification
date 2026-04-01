# 該非判定自動化システム MVP

このフォルダは、**CISTECチェックシートをMarkdown化した社内資料** をもとに、Codexチャット上で該非判定ドラフトを作るための初期スキャフォールドです。

## 目的

- `knowledge/cistec/` に配置したMarkdown資料を主参照元として使う
- `refs/jp/` に配置したMETI関連資料を補助参照元として使う
- Codexチャットで不足情報を聞き返しながら、Markdownの判定ドラフトを作る
- 正式判定や提出帳票ではなく、**人手レビュー前提のAIドラフト** を作る

## 使い始め方

1. `knowledge/cistec/` にCISTECチェックシートのMarkdownを置く
2. `refs/jp/` に参考資料を置く
3. `input/product_notes/初回入力テンプレート.md` を埋める
4. 必要なら `prompts/system_prompt.md` と `prompts/output_template.md` を参照しながら Codexチャットで判定を依頼する
5. 出力結果を `drafts/` に保存する

## 最低限そろえるもの

- `knowledge/cistec/00_index.md`
- CISTEC各カテゴリのMarkdownファイル
- `refs/jp/matrix/`
- `refs/jp/catch_all/`
- `refs/jp/end_user/`
- `refs/jp/procedure/`

## 注意

- 未公開図面、詳細製造条件、契約条件、価格情報、個人情報はチャットに入力しない
- AIの出力は正式判定ではない
- 最終判断は輸出管理担当者が行う

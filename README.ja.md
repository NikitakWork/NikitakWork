[English](./README.md) | [Русский](./README.ru.md) | **日本語**

# Nikita — AIシステム・ラピッドプロトタイピングエンジニア

ハードウェアやプライバシー制約の厳しい環境下で、**ローカル／分散LLM推論インフラ**、**プライベートRAGパイプライン**、および**オフライン動作対応のデスクトップ／Web AIツール**を設計・構築しています。

**短期プロトタイプ開発（3〜14日）・直接契約・技術監査に対応可能 · フルリモート（国内外）**  
📩 **連絡先:** [dobaboda85@gmail.com](mailto:dobaboda85@gmail.com)

---

### 主な提供領域（3〜14日での短期構築）

- **ローカル／分散LLMデプロイ:** 高額なクラウドAPIや新規GPUサーバーに依存せず、既存ハードウェアや限られたリソース上で実用的なLLM環境を構築。
- **プライベートハイブリッドRAG・AIパイプライン:** 検索前RBACアクセス制御、出典引用、回答棄権（abstention）ガードを備えたローカル文書検索・QAシステム。
- **AIプロトタイプ開発・コードベース監査:** FastAPI + React/TS + Tauri 2 によるエンドツーエンドのデスクトップ／Web MVP構築、および不安定なAIプロトタイプの安定化・修正。

---

### 主要プロジェクト事例（応用R&D・NDA適用）

**DeepSeek分散推論クラスタおよびローカルAIオーケストレーション**  
`llama.cpp` · `NVIDIA GPU` · `1 Gbps Ethernet` · `Qwen (~9B)` · `Hermes Desktop`

- **課題:** 企業向け高価GPUを新規購入せず、既存のオフィスPC群のみで大規模DeepSeekモデルをローカル実行し、スペックの異なるノード間のタスク調整を自動化する。
- **ハードウェア制約:** 異種NVIDIA GPU搭載のオフィスPC約20台（合計RAM約320 GB・合計VRAM約160 GB）＋中央制御ノード1台（RAM 32 GB・VRAM 16 GB）を標準の1 Gbps Ethernet LANで接続。
- **アプローチ:** `llama.cpp` を基盤にパイプライン並列・テンソル並列・MoE構成を比較検証。1 Gbps帯域での同期ボトルネックによりテンソル並列を不採用とし、**各ワーカーにKVキャッシュをローカル保持するパイプライン並列（約10論理ステージ）**を採用。中央ノードではローカルQwenモデル（約4B → 約9Bへ拡張、学習約9時間・サンドボックス検証約5時間、設定コンテキスト長約512K）をHermes Desktopへ統合し、ノード稼働確認と実行計画生成を担わせた。
- **プロトタイプ観測結果:** データセンター級GPU投資ゼロでマルチノード推論を稼働。大規模マルチエキスパート分散構成で約30 tok/sを観測（別条件の小規模モデル単一GPU構成では約110〜120 tok/s）。
- **詳細技術レポート:** [技術ケーススタディ全文を読む (JA)](./case-studies/deepseek-distributed-inference-ja.md) · [EN](./case-studies/deepseek-distributed-inference-en.md) · [RU](./case-studies/deepseek-distributed-inference-ru.md)

---

### 稼働中のエンジニアリングシステム（デモ動画付き）

| プロジェクト | 領域 | 技術スタック | 概要 |
| :--- | :--- | :--- | :--- |
| **[kobo-visual-inspection](https://github.com/NikitakWork/kobo-visual-inspection)** | 産業用CV | PatchCore · ONNX Runtime · FastAPI · Tauri 2 | OK/NG判定・異常スコア・欠陥ヒートマップを出力するローカル外観検査システム。 |
| **[genba-local-rag](https://github.com/NikitakWork/genba-local-rag)** | プライベートRAG | BM25 · FAISS · Ollama · FastAPI · Tauri 2 | 検索前RBAC・出典引用・回答棄権ガードを備えたローカルファーストのハイブリッドRAG。 |
| **[orchestra-llm-router](https://github.com/NikitakWork/orchestra-llm-router)** | LLMインフラ | FastAPI · Ollama · React · Chart.js · Tauri 2 | コスト／レイテンシ制御、サーキットブレーカー、Ollamaフェイルオーバー、リアルタイム監視を備えた決定論的LLMルーター。 |
| **[hoshu-ops-console](https://github.com/NikitakWork/hoshu-ops-console)** | 産業保守・運用 | FastAPI · SQLite FTS5 · React · Tauri 2 | プロンプトインジェクション検知と監査ログを備えたオフライン動作対応の決定論的インシデント・保守コンソール。 |

---

### コア技術スタック

`Python` · `FastAPI` · `TypeScript` · `React` · `Rust (Tauri 2)` · `llama.cpp` · `Ollama` · `PyTorch / ONNX Runtime` · `FAISS` · `SQLite FTS5` · `Linux`

---

### お問い合わせ

AIプロトタイプの短期構築、プライベートLLM／RAG環境の導入、既存コードベースの技術監査などについては、課題と制約条件を添えて **[dobaboda85@gmail.com](mailto:dobaboda85@gmail.com)** までご連絡ください。技術的な整理と対応スケジュールの目安をご返信いたします。

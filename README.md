# Customer Personality Analysis
## 顧客セグメンテーションによるマーケティング戦略の最適化

[![Kaggle Dataset](https://img.shields.io/badge/Data-Kaggle-blue)](https://www.kaggle.com/datasets/imakash3011/customer-personality-analysis)

---

## 概要

2240人の顧客データをK-Meansクラスタリング + PCAで4つのセグメントに分類し、各グループへの最適なマーケティング施策を提案した分析プロジェクトです。

**「全員に同じキャンペーンを送る」非効率を、データで解決する**

---

## 使用技術

| カテゴリ | ツール |
|--------|------|
| 言語 | Python 3.x |
| データ分析 | pandas, numpy |
| 機械学習 | scikit-learn (K-Means, PCA) |
| 可視化 | matplotlib, seaborn |
| 環境 | Jupyter Notebook |

---

## データ

- **ソース**: [Customer Personality Analysis - Kaggle](https://www.kaggle.com/datasets/imakash3011/customer-personality-analysis)
- **件数**: 2,240件（前処理後: 2,212件）
- **特徴量**: 29列（年齢・収入・家族構成・商品カテゴリ別購入金額・チャネルなど）

> データのダウンロードはKaggleアカウントが必要です。`archive/marketing_campaign.csv` として配置してください。

---

## 分析結果

### 4つの顧客グループ

| グループ | 年齢 | 収入 | 年間購入額 | 子供 | 特徴 |
|---------|------|------|-----------|------|------|
| **Rich** | 55歳 | $76,679 | $1,411 | ほぼなし | 高収入・高購入・子供なし |
| **Young Family** | 47歳 | $30,235 | $111 | 少ない | 若い・低収入・子育て中 |
| **Middle** | 60歳 | $42,917 | $133 | 多い | ワイン好き・肉は買わない |
| **Saving Family** | 59歳 | $61,596 | $863 | 多い | 高齢・節約志向・子供多い |

### 重要な発見

1. **来店頻度は全グループ同じ（約49日）**  
   → 来店促進キャンペーンは効果なし。購入金額を上げる施策が有効

2. **Middleグループの隠れたポテンシャル**  
   ワインは買うが肉をほとんど買わない → 肉の割引クーポンで購入額アップが見込める

### ビジネス提案（ROI分析）

**Middleグループへの肉10%割引A/Bテスト**

```
テスト対象: 263人（Middleグループの半数）
割引コスト: $6,982
期待収益増: $22,955
期待利益:   $15,973
```

成功すれば残り526人全員に展開 → 最大$31,946の追加収益

---

## ファイル構成

```
.
├── portfolio.ipynb          # メイン分析ノートブック（推奨）
├── analysis.ipynb           # 詳細分析ノートブック
├── archive/
│   └── marketing_campaign.csv  # データ（要Kaggleダウンロード）
└── README.md
```

---

## 実行方法

```bash
# 依存ライブラリのインストール（uvを使用）
uv run jupyter notebook

# または pip の場合
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
jupyter notebook
```

---

## 学んだこと

- **K-Meansクラスタリング**: エルボー法でK=4を選択
- **PCA（主成分分析）**: 高次元データを2次元に圧縮して可視化
- **ビジネス思考**: 分析結果をROIに落とし込む方法
- **A/Bテスト設計**: 仮説を検証するための実験設計

---

*データ分析学習中。フィードバック歓迎します。*

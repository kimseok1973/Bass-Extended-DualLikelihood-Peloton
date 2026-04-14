# 二重尤度ベイズ推定による Bass 拡張モデルの識別性改善

**Peloton Connected Fitness 加入者動態への応用**

## 概要

Bass 拡張モデル（加入・離脱・再加入の3状態 ODE、疫学の **SIRS 型モデルと同型**）のパラメータ識別性を、加入者数と月次 net churn 率の**二重尤度**によって改善するベイズ推定フレームワーク。

Peloton Interactive の 2018〜2025年の四半期 Connected Fitness Subscribers と月次 net churn 率を同時観測値として用いる。

## 主な結果

- **加入者数のみ（11パラメータ）**: 識別良好（CI幅/中央値 < 1）なパラメータは 3/11
- **二重尤度（12パラメータ）**: 識別良好なパラメータは **11/12**
- 推定された平常時月次 churn 率は **0.69%**（IR 開示範囲 0.3〜1.9% 内）
- COVID ブースト（2021年2月、p₁ +7倍）と FY2024-2025 の構造的 churn 上昇（中心 2025年1月、+157%）を同時に分離検出

## 数理モデル

市場 $M$ を3区画（潜在 $S$、アクティブ $A$、離脱 $X$）に分割、$s + a + x = 1$ と正規化：

```
ds/dt = -(p1(t) + q1·a)·s
da/dt =  (p1(t) + q1·a)·s + α·(p1(t) + q1·a)·x - (p2(t) + q2·x)·a
dx/dt =  (p2(t) + q2·x)·a - α·(p1(t) + q1·a)·x
```

時変パラメータはガウス摂動で表現：

$$p_i(t) = p_{i,\text{base}} + A_i \cdot \exp\left(-\tfrac{1}{2}\left(\tfrac{t - c_i}{w_i}\right)^2\right)$$

### SIR/SIRS モデルとの対応

| Bass 拡張 | 疫学モデル |
|---|---|
| S（潜在層） | S（Susceptible） |
| A（アクティブ会員） | I（Infectious） |
| X（離脱者） | R（Recovered） |
| q₁·a·s（口コミ加入） | β·I·S（感染） |
| p₂·a（自発離脱） | γ·I（回復） |
| α·(p₁+q₁a)·x（再加入） | SIRS の R→S 遷移 |

## ファイル構成

| ファイル | 内容 |
|---|---|
| `Peloton_DualLikelihood_Paper.ipynb` | 論文相当のメインノートブック |
| `peloton_subscribers.csv` | Peloton 四半期加入者・月次 churn データ |
| `curves_japan_integrated.csv` | Appendix A 用カーブスジャパンデータ |
| `fig_3state_flow.png` | 3状態フロー図 |
| `fig_p1t_p2t.png` | p₁(t), p₂(t) 事後推定 |
| `fig_dual_fit.png` | 二重尤度フィット結果 |

## 実装環境

- Julia 1.10
- Turing.jl（NUTS サンプラー、4チェーン × 1000 サンプル）
- DifferentialEquations.jl（Tsit5, abstol=reltol=1e-6）
- ForwardDiff.jl 対応（型推論のため `zeros(T, n)` パターン使用）

## 関連研究

- Bass (1969) — 標準 Bass モデル
- Lee et al. (2011) *Ind. Mgmt. Data Syst.* — 飽和 ICT 市場 churn モデル
- Øverby et al. (2023) *Telecomm. Policy* — コンパートメント型デジタル経済モデル
- Moldovan & Goldenberg (2004) — 負の WOM の Bass 組み込み

## ライセンス

研究用途。データは公開 IR 情報より抽出。

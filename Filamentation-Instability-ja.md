[English](Filamentation-Instability) · **日本語** · ソース: [`examples/filamentation`](https://github.com/ytworks/pypic/tree/main/examples/filamentation)

# 電流フィラメンテーション（ワイベル）不安定性

±x 方向に互いを通り抜ける 2 本のプラズマビームは、流れに垂直な摂動に対して不安定です。電流の小さな横方向の
さざ波が磁場を作り、その磁場が同じ向きの電流を引き寄せ、逆向きの電流を押し離します。さざ波は電流
フィラメントに成長し、フィラメントの運ぶ磁場が、のちに無衝突衝撃波を媒介します。ペアプラズマで測った
モード m = 2…10 の成長率は、冷たい相対論的理論から中央値で 2.2% の
ずれです（ゲート 10 %）。

## 物理

x 方向にドリフト β（ローレンツ因子 γ）で進む冷たいビームと、流れに垂直な波数ベクトル k に対して、相対論的
流体理論は純成長モードの成長率 Γ を与えます（c = 1）。

```math
\Gamma^4 + \Gamma^2\left(k^2 + \sum_s \frac{\omega_{ps}^2}{\gamma_s^3}\right) - k^2 \sum_s \frac{\omega_{ps}^2\beta_s^2}{\gamma_s} = 0 .
```

ドリフト方向の応答には縦方向の質量 γ³m が効きます。Γ は k とともに増え、k ≫ ω_p/c で βω_p/√γ に近づきます。
プランナーは計算領域に入る全フーリエモードについて Γ を計算します。

| 設定 | ビーム | 領域内の最大成長モードの Γ | k → ∞ の Γ | 捕捉による B_sat の見積もり |
|---|---|---|---|---|
| `pair` | 電子と陽電子がそれぞれ u = ±0.5 の 2 本のビーム | 0.582 ω_pe | 0.598 ω_pe | 0.150 |
| `electron_ion` | 静止イオン上の u = ±1 の電子ビーム | 0.582 ω_pe | 0.595 ω_pe | 0.169 |

磁場は、フィラメントの磁場がビーム粒子を捕捉するとき、つまり磁場中のバウンス周波数が成長率に達するときに
おおよそ飽和します: B_sat ≈ γ₀mΓ²/(qβ₀k)（Davidson et al. 1972）。

## 実験条件

規格化単位: c = ε₀ = 1、長さは c/ω_pe、時間は 1/ω_pe。計算領域は流れの方向に 4 セルしかなく、二流体モード
（k ∥ v）を除外しています。(y, z) 面内の k を、スキン長 c/ω_p あたり 10 セルで分解します。

| ケース | `pair` | `electron_ion` |
|---|---|---|
| **データ** | 新規実行 | 新規実行 |
| **解法** | explicit | explicit |
| **格子数** | 4 × 256 × 256 | 4 × 256 × 256 |
| **計算領域 [c/ω_pe]** | 0.2777 × 17.77 × 17.77 | 0.3926 × 25.13 × 25.13 |
| **Δx [c/ω_pe]** | 0.06942 | 0.09815 |
| **Δt [1/ω_pe]** | 0.03808 | 0.05383 |
| **ステップ数** | 1,128 | 798 |
| **終了時刻 [1/ω_pe]** | 42.95 | 42.96 |
| **セルあたり粒子数** | 16 | 16 |
| **マクロ粒子数** | 16,777,216 | 12,582,912 |
| **粒子種** | electron (q=-1, m=1): n=0.5, u=(0.5, 0, 0), θ=0.0001; n=0.5, u=(-0.5, 0, 0), θ=0.0001<br>positron (q=+1, m=1): n=0.5, u=(0.5, 0, 0), θ=0.0001; n=0.5, u=(-0.5, 0, 0), θ=0.0001 | electron (q=-1, m=1): n=0.5, u=(1, 0, 0), θ=0.0001; n=0.5, u=(-1, 0, 0), θ=0.0001<br>ion (q=+1, m=1836.15): n=1, θ=5.45e-08 |
| **境界条件** | x, y, z: periodic | x, y, z: periodic |
| **外部場・初期場** | なし | なし |
| **電流フィルタ** | なし | なし |
| **GPU 数** | 4 | 4 |
| **計算時間** | 16 s | 12 s |

<details><summary>プランナーのパラメータ</summary>

| プランナーのパラメータ | `pair` | `electron_ion` |
|---|---|---|
| `mixture` | e-p | e-i |
| `u0` | 0.5 | 1 |
| `theta` | 0.0001 | 0.0001 |
| `L_perp_wavelengths` | 4 | 4 |
| `cells_per_skin_depth` | 10 | 10 |
| `nx` | 4 | 4 |
| `ppc` | 16 | 16 |
| `growth_times` | 25 | 25 |

</details>

## アニメーション

![ペアプラズマのフィラメンテーション](images/filamentation/pair.gif)

`pair`、流れに垂直な (y, z) 面。

- **左上、B_z** と **右上、J_x**: 雑音から、符号の交互に並ぶ電流フィラメントが現れ、それぞれが自分の磁場に
  包まれます。その後、小さなフィラメントが合体して、数の少ない大きなフィラメントになります（飽和後の合体）。
- **左下、位相空間 (y, u_x)**: u_x = ±0.5 の 2 本のビームは、磁場の成長とともに曲げられます。
  後半では、粒子がフィラメントの磁場に捕捉されてフィラメントを横切るように振動します。
- **右下、エネルギー**: 磁場エネルギーは成長率の 2 倍で指数関数的に増え、初期運動エネルギーの約
  19% で飽和します。

## 線形理論との比較

![k に対する成長率（ペアプラズマ）](images/filamentation/pair-filamentation.png)

`pair`。**左**: 共通の線形区間で |B(k_⊥)| から測った各モードの成長率（点）と、冷たい理論の曲線 Γ(k)（破線）。
**中央**: 3 つのモードの |B(k)| の時間変化。速いモードほど先に飽和します。**右**: 磁場エネルギーが最大の
ときの B_z。

![k に対する成長率（電子–イオン）](images/filamentation/electron_ion-filamentation.png)

`electron_ion`（報告のみで、ゲート設定ではありません）。同じ解析です。

| 設定 | \|Γ_PIC − Γ_理論\|/Γ_理論 の中央値（m = 2…10） | 最大 | ゲート | 線形区間 [1/ω_pe] | 最大時の ε_B | 最大の時刻 [1/ω_pe] |
|---|---|---|---|---|---|---|
| `pair` | 2.2% | 15.9% | 10 % | 6.8 – 10.4 | 0.195 | 31.7 |
| `electron_ion` | 9.0% | 15.9% | 報告のみ | 9.7 – 11.0 | 0.195 | 40.4 |

ε_B は磁場エネルギーを初期運動エネルギーで割ったものです。ガウスの法則は 5.5e-13
（`pair`）と 8.0e-13（`electron_ion`）の精度で成り立っています。

## 補足

- **共通のフィット区間.** 多くのモードが同時に成長し、最も速いモードが飽和するとすべてのモードが線形領域を
  外れます。そこで区間は全磁場エネルギーから決めます。振幅で初期の雑音の e² 倍になった時刻から、ピークの
  1/e² になる時刻（ピークの手前）までです。
- **モード m = 1** はゲートから除外しています。最も成長が遅く、速いモードが飽和する時点でまだ雑音に
  埋もれているためです。
- **`electron_ion`** は報告のみです。測定した成長率は小さい k では理論曲線に沿いますが、大きい k では系統的に
  下回ります（ずれの中央値 9.0%）。原因はまだ調べていません。

## 再現方法

```bash
python -m pypic.launch -n 4 examples/filamentation/run.py --config examples/filamentation/configs/pair.yaml \
    --out output/wiki/filamentation/pair
python examples/filamentation/analyze.py output/wiki/filamentation/pair --movie
```

## データの出所

| ケース | データ | シミュレーションのコミット | run id | 開始時刻 | GPU | 出力ディレクトリ | 記録済みエビデンス |
|---|---|---|---|---|---|---|---|
| `pair` | 新規実行 | `a8caa8f69` | 49024833 | 2026-11-10T02:06:31+09:00 | 4 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/wiki/filamentation/pair` | — |
| `electron_ion` | 新規実行 | `a8caa8f69` | 4115c55b | 2026-11-10T02:06:51+09:00 | 4 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/wiki/filamentation/electron_ion` | — |

## 参考文献

- E. S. Weibel, "Spontaneously growing transverse waves in a plasma due to an anisotropic velocity
  distribution", Phys. Rev. Lett. 2, 83 (1959).
- B. D. Fried, "Mechanism for instability of transverse plasma waves", Phys. Fluids 2, 337 (1959).
- R. C. Davidson, D. A. Hammer, I. Haber and C. E. Wagner, "Nonlinear development of electromagnetic
  instabilities in anisotropic plasmas", Phys. Fluids 15, 317 (1972).

---
*この記事の数値・図・動画はコミット `4c2c58602` の解析コードで 2026-11-10 に生成しました。*

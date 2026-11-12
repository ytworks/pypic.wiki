[English](Relativistic-Shock) · **日本語** · ソース: [`examples/relativistic_shock`](https://github.com/ytworks/pypic/tree/main/examples/relativistic_shock)

# 相対論的電子陽電子衝撃波

ローレンツ因子 γ₀ = 15 の冷たい電子陽電子の流れを反射壁にぶつけます（ピストン法）。
入射するプラズマと反射したプラズマが互いを通り抜け、フィラメンテーション（ワイベル）不安定性が磁場を作り、
無衝突衝撃波ができて流れの上流へ進みます。衝撃波の内部で何が起きても、衝撃波をはさんだ速度と密度の跳びは
粒子数・運動量・エネルギーの保存から決まります。PIC の衝撃波は、2 次元でも 3 次元でも相対論的なジャンプ条件を
±10 % のゲート内で再現し、長時間の run ではフェルミ加速による非熱的なテイルができ始めます。

## 物理

壁の静止系が下流の静止系です。下流のプラズマを温度 θ₂ = T₂/(mc²) の相対論的マクスウェル–ユトナー（Synge）
気体とすると、エネルギーと粒子数の保存から次が得られます。

```math
\langle\gamma\rangle(\theta_2) = \gamma_0, \qquad
\beta_{sh} = \frac{\theta_2}{\gamma_0\beta_0}, \qquad
\frac{n_2}{n_1} = 1 + \frac{\beta_0}{\beta_{sh}} ,
```

⟨γ⟩(θ) は気体の平均ローレンツ因子で、粒子運動の自由度の数によって変わります。準 2 次元の run では 2、3 次元の
run では 3 です。

| 気体 | θ₂ | β_sh | n₂/n₁ |
|---|---|---|---|
| 2 次元 Synge 気体 | 7.44 | 0.497 | 3.007 |
| 3 次元 Synge 気体 | 4.97 | 0.332 | 4.006 |
| 断熱指数一定 Γ = 3/2 | — | 0.468 | 3.133 |

**解析的でない既知の結果**: 衝撃波を何度も横切る粒子はエネルギーを得て（フェルミ加速）、べき乗則のテイル
dN/dγ ∝ γ^−p を作ります。2 次元では p ≈ 2.4（Spitkovsky 2008; Sironi et al. 2013）、等方拡散の理論では
p ≈ 2.2〜2.3（Kirk et al. 2000; Achterberg et al. 2001）で、最大エネルギーは γ_max ∝ t^{1/2} で増えます。

## 実験条件

規格化単位: c = ε₀ = 1、長さは c/ω_pe、時間は 1/ω_pe。相対論的スキン長は √γ₀ c/ω_pe =
3.873 です。流れは右から −x 方向に入り、壁は x = 0 にあります。補償付き二項電流
フィルタで、相対論的な流れの数値チェレンコフ不安定性を抑えます。有効な時間は、反対側の壁に開く真空の隙間で
t < L_x/(1 + β_sh) に制限されます。

| ケース | `pair_2d` | `pair_2d_long` | `pair_2d_long_run2` | `pair_3d` | `pair_2d_t4000` | `pair_2d_tail` |
|---|---|---|---|---|---|---|
| **データ** | 新規実行 | 記録済み本番実行 | 記録済み本番実行 | 記録済み本番実行 | 記録済み本番実行 | 記録済み本番実行 |
| **解法** | explicit | explicit | explicit | explicit | explicit | explicit |
| **格子数** | 1,632 × 80 × 4 | 8,128 × 160 × 4 | 8,128 × 160 × 4 | 1,792 × 64 × 64 | 16,256 × 160 × 4 | 32,512 × 160 × 4 |
| **計算領域 [c/ω_pe]** | 632.1 × 30.98 × 1.549 | 3148 × 61.97 × 1.549 | 3148 × 61.97 × 1.549 | 867.5 × 30.98 × 30.98 | 6296 × 61.97 × 1.549 | 1.259e+04 × 61.97 × 1.549 |
| **Δx [c/ω_pe]** | 0.3873 | 0.3873 | 0.3873 | 0.4841 | 0.3873 | 0.3873 |
| **Δt [1/ω_pe]** | 0.1936 | 0.1936 | 0.1936 | 0.2421 | 0.1936 | 0.1936 |
| **ステップ数** | 2,066 | 10,328 | 10,328 | 2,479 | 20,656 | 41,312 |
| **終了時刻 [1/ω_pe]** | 400.1 | 2000 | 2000 | 600.1 | 4000 | 8000 |
| **セルあたり粒子数** | 4 | 8 | 8 | 4 | 8 | 8 |
| **マクロ粒子数** | 4,177,920 | 83,230,720 | 83,230,720 | 58,720,256 | 166,461,440 | 332,922,880 |
| **粒子種** | electron (q=-1, m=1): n=1, u=(-14.97, 0, 0), θ=0.0001<br>positron (q=+1, m=1): n=1, u=(-14.97, 0, 0), θ=0.0001 | electron (q=-1, m=1): n=1, u=(-14.97, 0, 0), θ=0.0001<br>positron (q=+1, m=1): n=1, u=(-14.97, 0, 0), θ=0.0001 | electron (q=-1, m=1): n=1, u=(-14.97, 0, 0), θ=0.0001<br>positron (q=+1, m=1): n=1, u=(-14.97, 0, 0), θ=0.0001 | electron (q=-1, m=1): n=1, u=(-14.97, 0, 0), θ=0.0001<br>positron (q=+1, m=1): n=1, u=(-14.97, 0, 0), θ=0.0001 | electron (q=-1, m=1): n=1, u=(-14.97, 0, 0), θ=0.0001<br>positron (q=+1, m=1): n=1, u=(-14.97, 0, 0), θ=0.0001 | electron (q=-1, m=1): n=1, u=(-14.97, 0, 0), θ=0.0001<br>positron (q=+1, m=1): n=1, u=(-14.97, 0, 0), θ=0.0001 |
| **境界条件** | x: reflecting, y: periodic, z: periodic | x: reflecting, y: periodic, z: periodic | x: reflecting, y: periodic, z: periodic | x: reflecting, y: periodic, z: periodic | x: reflecting, y: periodic, z: periodic | x: reflecting, y: periodic, z: periodic |
| **外部場・初期場** | なし | なし | なし | なし | なし | なし |
| **電流フィルタ** | 二項フィルタ 4 パス | 二項フィルタ 4 パス | 二項フィルタ 4 パス | 二項フィルタ 4 パス | 二項フィルタ 4 パス | 二項フィルタ 4 パス |
| **GPU 数** | 4 | 8 | 8 | 8 | 8 | 8 |
| **計算時間** | 29 s | 461 s | 463 s | 108 s | 10.5 min | 41.1 min |

<details><summary>プランナーのパラメータ</summary>

| プランナーのパラメータ | `pair_2d` | `pair_2d_long` | `pair_2d_long_run2` | `pair_3d` | `pair_2d_t4000` | `pair_2d_tail` |
|---|---|---|---|---|---|---|
| `gamma0` | 15 | 15 | 15 | 15 | 15 | 15 |
| `t_end` | 400 | 2,000 | 2,000 | 600 | 4,000 | 8,000 |
| `cells_per_skin` | 10 | 10 | 10 | 8 | 10 | 10 |
| `Ly_skin` | 8 | 16 | 16 | 8 | 16 | 16 |
| `nz` | 4 | 4 | 4 | — | 4 | 4 |
| `ppc` | 4 | 8 | 8 | 4 | 8 | 8 |
| `filter_passes` | 4 | 4 | 4 | 4 | 4 | 4 |
| `nz_skin` | — | — | — | 8 | — | — |

</details>

## アニメーション

![相対論的衝撃波](images/relativistic_shock/pair_2d.gif)

`pair_2d`、x–y 面（壁は左側）。

- **左上、B_z**: 反射した粒子が流れと出会う場所で磁場のフィラメントができ、衝撃波の後ろでは磁場が乱流状に
  なります。
- **右上、電子密度**: 圧縮された下流領域が壁から広がり、その端（衝撃波）が β_sh ≈ 0.5 で右へ進みます。
- **左下、電子の位相空間 (x, u_x)**: u_x = −15.0 の入射ビームは衝撃波で熱化され、反射した
  粒子は正の u_x で衝撃波の前方を走ります。
- **右下、n_e(x, t)**（横軸 x、縦軸 t）: 原点から伸びる直線が衝撃波です。x 方向の移動距離を経過時間で割ったものが
  衝撃波の速度 β_sh（≈ 0.5）なので、この図での線の傾き Δt/Δx は 1/β_sh になります。

## ジャンプ条件との比較

### 全 run の衝撃波速度と圧縮比

![全 run のジャンプ条件](images/relativistic_shock/jump_conditions.png)

両方の量について、各 run の次元に合わせた気体（準 2 次元の run は 2 次元、`pair_3d` は 3 次元）の理論値に対する
測定値の比を示します。灰色の帯が ±10 % のゲートです。

| run | 気体 | β_sh PIC / 理論 | 誤差 | n₂/n₁ PIC / 理論 | 誤差 | ゲート |
|---|---|---|---|---|---|---|
| `pair_2d` | 2 次元 | 0.475 / 0.497 | -4.5% | 3.07 / 3.01 | +2.1% | ±10 % |
| `pair_2d_long` | 2 次元 | 0.468 / 0.497 | -5.9% | 3.21 / 3.01 | +6.9% | 報告のみ |
| `pair_2d_long_run2` | 2 次元 | 0.459 / 0.497 | -7.6% | 3.25 / 3.01 | +8.1% | 報告のみ |
| `pair_2d_t4000` | 2 次元 | 0.460 / 0.497 | -7.5% | 3.16 / 3.01 | +5.1% | 報告のみ |
| `pair_2d_tail` | 2 次元 | 0.463 / 0.497 | -7.0% | 3.11 / 3.01 | +3.6% | 報告のみ |
| `pair_3d` | 3 次元 | 0.320 / 0.332 | -3.7% | 4.15 / 4.01 | +3.5% | 報告のみ |

3 次元の run は 3 次元気体の値（β_sh ≈ 1/3、n₂/n₁ ≈ 4）に、準 2 次元の run は 2 次元気体の値（β_sh ≈ 1/2、
n₂/n₁ ≈ 3）に跳びます。衝撃波は、粒子がいくつの方向に動けるかを知っているのです。

### 衝撃波の構造と下流のスペクトル

![pair_2d_long](images/relativistic_shock/pair_2d_long-shock.png)

`pair_2d_long`（t = 2000）。**左**: n_e(x, t) と、ジャンプ条件から求まる衝撃波の軌跡（破線）。**中央**: 測定
時刻の密度分布と n₂/n₁ の水準。**右**: 下流のスペクトル。非熱的なテイルをもつ相対論的マクスウェル分布と、
べき乗則のフィット。

![pair_3d](images/relativistic_shock/pair_3d-shock.png)

`pair_3d`（3 次元、t = 600）。

<details><summary>pair_2d（ゲート）、長時間 run の 2 つ目の実現、t = 4000 と t = 8000 までの run</summary>

![pair_2d](images/relativistic_shock/pair_2d-shock.png)
![pair_2d_long_run2](images/relativistic_shock/pair_2d_long_run2-shock.png)
![pair_2d_t4000](images/relativistic_shock/pair_2d_t4000-shock.png)
![pair_2d_tail](images/relativistic_shock/pair_2d_tail-shock.png)

</details>

### 粒子加速（報告のみ）

| run | 非熱的な割合 | テイルの指数 p（区間フィット） | γ_max ∝ t^α | 終了時の ε_B |
|---|---|---|---|---|
| `pair_2d_long` | 15.2% | 3.91 ± 0.03 | α = 0.36 | 0.0079 |
| `pair_2d_long_run2` | 15.7% | 3.85 ± 0.03 | α = 0.41 | 0.0067 |
| `pair_2d_t4000`（t = 4000） | 16.3% | 4.00 ± 0.06 | α = 0.21 | 0.0040 |
| `pair_2d_tail`（t = 8000） | 18.3% | 3.86 ± 0.10 | α = 0.10 | 0.0021 |
| 文献（2 次元、収束後） | — | ≈ 2.4 | α = 0.5 | — |

**t = 8000 ω_pe⁻¹ まで、伸びたテイルは現れません。** `pair_2d_long` とその 2 つ目の実現は t = 2000
（相対論的プラズマ時間 √γ₀/ω_pe の約 520 倍）で終わります。`pair_2d_t4000` と `pair_2d_tail` は、同じ設定を
より長い計算領域で t = 4000 と t = 8000 まで進めたものです（後者の粒子数は
332,922,880）。

- **指数**: t = 2000 で 3.91 と
  3.85、t = 4000 で
  4.00 ± 0.06
  （スペクトルの時刻 t = 3919）、t = 8000 の run で
  3.86 ± 0.10
  （t = 7838）です。フィットの区間はどれも、γ dN/dγ のピークの 3 倍から
  カットオフの 0.7 倍まで（最後の run では γ ≈ 43–136）
  です。指数は収束値 2.4 に近づきません（Spitkovsky (2008) はこれを約 8700 ω_pe⁻¹ で測っています）。
- **最大エネルギー**: スペクトルの最大の γ は `pair_2d_t4000` の終了時に
  172、`pair_2d_tail` の終了時に
  195 です。増加は +13 % で、
  γ_max ∝ t^1/2 なら +41 % になるはずです。フィットした指数 α は run が長いほど小さくなります（表の右から
  2 列目）。
- **非熱的な割合**: 4 つの run すべてで 15–18 % です。

この設定（横幅 62 c/ω_pe = 相対論的スキン長の 16 倍、セルあたり 8 粒子、4 パスの電流フィルタ）では、時間を
延ばすだけでは発表されているテイルになりません。どの条件がテイルを抑えているかは、ここでは切り分けて
いません（ロードマップ項目 R11）。

## 補足

- **長時間 run の 2 つの実現**: 同じ設定・同じシードで、この設定に影響しない 2 つのコミットで実行したもの
  です。GPU の電流割り付けは原子的加算の順序が非決定的で、乱流が丸め誤差の違いを増幅するため、2 つの run は
  独立な実現になります。その差は統計的な不確かさの目安です。
- **衝撃波速度のフィット区間**: 有効時間の 0.3〜0.7 倍。それより後では、反射粒子の前駆体が後退するプラズマの
  端に届いてしまいます。

## 再現方法

```bash
python -m pypic.launch -n 4 examples/relativistic_shock/run.py \
    --config examples/relativistic_shock/configs/pair_2d.yaml --out output/wiki/relativistic_shock/pair_2d
python examples/relativistic_shock/analyze.py output/wiki/relativistic_shock/pair_2d --movie
```

## データの出所

| ケース | データ | シミュレーションのコミット | run id | 開始時刻 | GPU | 出力ディレクトリ | 記録済みエビデンス |
|---|---|---|---|---|---|---|---|
| `pair_2d` | 新規実行 | `a8caa8f69` | f65a178a | 2026-11-10T02:07:06+09:00 | 4 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/wiki/relativistic_shock/pair_2d` | — |
| `pair_2d_long` | 記録済み本番実行 | `200af1306` | — | 2026-11-09T22:55:51+09:00 | 8 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/relativistic_shock/pair_2d_long` | `bench/results/2026-11-09-200af1306-example-relativistic_shock-pair_2d_long.json` |
| `pair_2d_long_run2` | 記録済み本番実行 | `20b2e74c1` | 40c0ca85 | 2026-11-10T00:44:43+09:00 | 8 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/relativistic_shock/pair_2d_long_run2` | `bench/results/2026-11-10-20b2e74c1-example-relativistic_shock-pair_2d_long-run-40c0ca85.json` |
| `pair_3d` | 記録済み本番実行 | `3bec889ef` | — | 2026-11-09T22:17:18+09:00 | 8 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/relativistic_shock/pair_3d` | `bench/results/2026-11-09-3bec889ef-example-relativistic_shock-pair_3d.json` |
| `pair_2d_t4000` | 記録済み本番実行 | `29451458d` | 014c11db | 2026-11-11T22:48:35+09:00 | 8 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/relativistic_shock/pair_2d_t4000` | `bench/results/2026-11-11-29451458d-example-relativistic_shock-pair_2d_t4000-run-014c11db.json` |
| `pair_2d_tail` | 記録済み本番実行 | `29451458d` | b012ba98 | 2026-11-11T22:59:11+09:00 | 8 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/relativistic_shock/pair_2d_tail` | `bench/results/2026-11-11-29451458d-example-relativistic_shock-pair_2d_tail-run-b012ba98.json` |

## 参考文献

- A. Spitkovsky, "On the structure of relativistic collisionless shocks in electron-ion plasmas",
  ApJ 673, L39 (2008); "Particle acceleration in relativistic collisionless shocks: Fermi process at
  last?", ApJ 682, L5 (2008).
- L. Sironi, A. Spitkovsky and J. Arons, "The maximum energy of accelerated particles in relativistic
  collisionless shocks", ApJ 771, 54 (2013).
- J. G. Kirk, A. W. Guthmann, Y. A. Gallant and A. Achterberg, ApJ 542, 235 (2000).
- A. Achterberg, Y. A. Gallant, J. G. Kirk and A. W. Guthmann, MNRAS 328, 393 (2001).
- J. L. Synge, *The Relativistic Gas* (North-Holland, 1957).

---
*この記事の数値・図・動画はコミット `a3b3c722e` の解析コードで 2026-11-12 に生成しました。*

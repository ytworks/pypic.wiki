[English](Magnetic-Reconnection) · **日本語** · ソース: [`examples/reconnection`](https://github.com/ytworks/pypic/tree/main/examples/reconnection)

# 相対論的磁気リコネクション

強く磁化した電子陽電子プラズマ（磁化パラメータ σ = B₀²/(n_b,tot mc²) = 10。
磁場のエネルギー密度 B₀²/2 は背景プラズマの静止質量エネルギー密度の σ/2 = 5 倍）の中で、2 枚の薄い電流シートが逆向きの磁場領域を隔てています。シートは磁気島（プラズモイド）の列に
ちぎれ、磁力線がつなぎ変わり、解放された磁場エネルギーが粒子に渡ってべき乗則のスペクトルを作ります。大きな
本番用の計算領域では、2 つの実現で測ったべき指数が p = 2.10 と
2.10 で、Werner et al.（2016）の σ スケーリングによる
2.12 と一致します。

## 物理

**解析的な平衡.** 周期的な二重 Harris シート。半厚さ δ、シートの位置を y₁、y₂ とすると

```math
B_x(y) = B_0\left[\tanh\frac{y-y_1}{\delta} - \tanh\frac{y-y_2}{\delta} - 1\right],
\qquad n(y) = n_{cs}\,\mathrm{sech}^2\frac{y-y_i}{\delta} + n_b .
```

シートの粒子は z 方向に ±β_d でドリフトして電流を担います。アンペールの法則から n_cs β_d = B₀/(2δ)、圧力の
釣り合いから B₀²/2 = 2(n_cs/Γ_d)θ_cs です。σ = B₀²/(n_b,tot mc²) = 10 のとき
B₀ = 4.472、β_d = 0.447、
θ_cs = 1.118、アルヴェン速度は v_A = c√(σ/(1+σ)) =
0.953 c です。

**経験的な比較（解析解ではない）.** 相対論的なペアプラズマのリコネクションは約 0.1 v_A の率で進み、粒子
スペクトルは σ に依存する指数のべき乗則 dN/dγ ∝ γ^−p になります。p ≈ 1.9 + 0.7/√σ（Werner et al. 2016）。
Sironi & Spitkovsky（2014）は σ = 1、3、10、50 で p ≈ 4、3、2、1.5 を報告しています。

## 実験条件

規格化単位: c = ε₀ = 1、長さは（背景プラズマの）c/ω_pe、時間は 1/ω_pe。準 2 次元（z 方向 4 セル）、スキン長
あたり 4 セル、全方向周期境界。各粒子種は背景ビーム 1 本とシートのビーム 2 本からなります。補償付き二項電流
フィルタを使います。

| ケース | `pair_sigma10` | `pair_sigma10_large` | `pair_sigma10_large_run2` | `pair_sigma10_xl` |
|---|---|---|---|---|
| **データ** | 新規実行 | 記録済み本番実行 | 記録済み本番実行 | 記録済み本番実行 |
| **解法** | explicit | explicit | explicit | explicit |
| **格子数** | 400 × 400 × 4 | 1,600 × 800 × 4 | 1,600 × 800 × 4 | 3,200 × 1,600 × 4 |
| **計算領域 [c/ω_pe]** | 100 × 100 × 1 | 400 × 200 × 1 | 400 × 200 × 1 | 800 × 400 × 1 |
| **Δx [c/ω_pe]** | 0.25 | 0.25 | 0.25 | 0.25 |
| **Δt [1/ω_pe]** | 0.125 | 0.125 | 0.125 | 0.125 |
| **ステップ数** | 3,200 | 16,000 | 16,000 | 32,000 |
| **終了時刻 [1/ω_pe]** | 400 | 2000 | 2000 | 4000 |
| **セルあたり粒子数** | 4 | 8 | 8 | 8 |
| **マクロ粒子数** | 7,619,732 | 101,918,138 | 101,918,138 | 367,676,842 |
| **粒子種** | electron (q=-1, m=1): n=1, θ=0.01; n=5, u=(0, 0, 0.5), θ=1.12, sech2 along y; n=5, u=(0, 0, -0.5), θ=1.12, sech2 along y<br>positron (q=+1, m=1): n=1, θ=0.01; n=5, u=(0, 0, -0.5), θ=1.12, sech2 along y; n=5, u=(0, 0, 0.5), θ=1.12, sech2 along y | electron (q=-1, m=1): n=1, θ=0.01; n=5, u=(0, 0, 0.5), θ=1.12, sech2 along y; n=5, u=(0, 0, -0.5), θ=1.12, sech2 along y<br>positron (q=+1, m=1): n=1, θ=0.01; n=5, u=(0, 0, -0.5), θ=1.12, sech2 along y; n=5, u=(0, 0, 0.5), θ=1.12, sech2 along y | electron (q=-1, m=1): n=1, θ=0.01; n=5, u=(0, 0, 0.5), θ=1.12, sech2 along y; n=5, u=(0, 0, -0.5), θ=1.12, sech2 along y<br>positron (q=+1, m=1): n=1, θ=0.01; n=5, u=(0, 0, -0.5), θ=1.12, sech2 along y; n=5, u=(0, 0, 0.5), θ=1.12, sech2 along y | electron (q=-1, m=1): n=1, θ=0.01; n=5, u=(0, 0, 0.5), θ=1.12, sech2 along y; n=5, u=(0, 0, -0.5), θ=1.12, sech2 along y<br>positron (q=+1, m=1): n=1, θ=0.01; n=5, u=(0, 0, -0.5), θ=1.12, sech2 along y; n=5, u=(0, 0, 0.5), θ=1.12, sech2 along y |
| **境界条件** | x, y, z: periodic | x, y, z: periodic | x, y, z: periodic | x, y, z: periodic |
| **外部場・初期場** | Bx profile double_tanh | Bx profile double_tanh | Bx profile double_tanh | Bx profile double_tanh |
| **電流フィルタ** | 二項フィルタ 2 パス | 二項フィルタ 2 パス | 二項フィルタ 2 パス | 二項フィルタ 2 パス |
| **GPU 数** | 4 | 8 | 8 | 8 |
| **計算時間** | 38 s | 10.6 min | 11.4 min | 21.9 min |

<details><summary>プランナーのパラメータ</summary>

| プランナーのパラメータ | `pair_sigma10` | `pair_sigma10_large` | `pair_sigma10_large_run2` | `pair_sigma10_xl` |
|---|---|---|---|---|
| `sigma` | 10 | 10 | 10 | 10 |
| `n_cs_over_nb` | 5 | 5 | 5 | 5 |
| `delta` | 1 | 1 | 1 | 1 |
| `Lx` | 100 | 400 | 400 | 800 |
| `Ly` | 100 | 200 | 200 | 400 |
| `cells_per_skin` | 4 | 4 | 4 | 4 |
| `nz` | 4 | 4 | 4 | 4 |
| `ppc` | 4 | 8 | 8 | 8 |
| `t_end` | 400 | 2,000 | 2,000 | 4,000 |

</details>

## アニメーション

![磁気リコネクション](images/reconnection/pair_sigma10_large_run2.gif)

`pair_sigma10_large`（2 つ目の実現、400 × 200 c/ω_pe、t = 2000 まで）。

黒い線は磁力線です。磁束関数 A_z（B = ∇×(A_z ẑ)）の等高線を、全フレームで同じ値の間隔で描いています。
× は磁力線が切れてつなぎ変わる X 点、○ は磁気島（プラズモイド）の中心である O 点です。

- **左上、J_z と磁力線**: 各シートの両側でまっすぐ逆向きに走っていた磁力線が、並んだ X 点で切れ、O 点を囲む
  閉じたループにつなぎ変わります。島はシートに沿って動いて合体し、その間の X 点で磁力線がつなぎ変わり続け、
  最後には各シートが 1〜2 個の大きな島になります。
- **右上、電子密度と磁力線**: プラズマは島に掃き集められ、閉じた磁力線に囲まれた高密度の塊になります。
- **左下、つなぎ変わった磁束 Ψ(t)**（下側のシート）: 主 O 点と最も深い X 点の間の磁束 |A(O) − A(X)| で、磁力線がつなぎ変わるたびに
  増えます。
- **右下、電子のスペクトル**: 初期の熱的分布（灰色）から、γ ≈ 50 以上まで伸びる硬いべき乗則のテイルが育ちます。

## 磁力線とつなぎ変わり

![6 つの時刻の磁力線](images/reconnection/fieldlines.png)

`pair_sigma10_large`（2 つ目の実現）。t = 0、下側シートのつなぎ変わった磁束が最終値の 15、40、65、90 % に
達した時刻、および終了時の J_z と磁力線（全パネルで A_z の同じ等高線値）、下段はそれらの時刻を印した Ψ(t)
です。Ψ = |A(O) − A(X)| は印を付けた点そのもの（下側シートの主 O 点と最も深い X 点）の間で測るので、テアリング
で X 点と O 点ができてから曲線が始まります（それ以前は測る対象がありません）。

- **t = 0**: 磁力線は各シートをはさんでまっすぐ逆向きに走っています。Harris 平衡です。
- **テアリング**: シートが X 点（×）と小さな島（○）の列にちぎれ、X 点で交差していた磁力線は島を囲む閉じた
  ループになります。
- **合体**: 隣り合う島が合体し、その間の磁力線が新しい X 点でつなぎ変わって、Ψ が段階的に増えます（下段）。
- **終盤**: 各シートには少数の大きな島と少しの X 点だけが残り、自由な磁場エネルギーを使い切ると Ψ は頭打ちに
  なります。

## 発表済みの結果との比較

### σ に対するべき指数

![σ に対するべき指数](images/reconnection/power_law.png)

σ = 10 での各 run の測定指数（フィット誤差付きの点。横方向の小さなずれは点を見分けるためだけのもの）、
Werner et al.（2016）のフィット（破線）、Sironi & Spitkovsky（2014）の値（四角）。大きな計算領域は Werner の
曲線の上に乗ります。小さなゲート用領域（100 × 100、t = 400）ではスペクトルが急になります。べき乗則が育つ
には、より大きな系とより長い時間が必要だからです。

### リコネクション率、スペクトル、電流構造

![大きな run](images/reconnection/pair_sigma10_large-reconnection.png)

`pair_sigma10_large`（1 つ目の実現）。**左**: リコネクション率が最大の時刻の J_z。**中央**: example の解析が報告する
リコネクション率 d(Ψ_y₁)/dt/(B₀v_A) と、発表値の ≈ 0.1。Ψ_y₁ = max_x A_z − min_x A_z は、固定した直線 y = y₁
（下側シートの初期位置）に沿って取った値です。磁力線の図の X/O 点間の磁束とは別の指標で、シートが曲がると
固定した直線が膨らんだ磁力線も横切るため、余分に磁束がつなぎ変わらなくても Ψ_y₁ は増えます。**右**: 最終スペクトルと
σ/2 ≤ γ − 1 ≤ 5σ でのべき乗則フィット。

<details><summary>2 つ目の実現、ゲート用 run、2 倍の計算領域の run</summary>

![大きな run、2 つ目の実現](images/reconnection/pair_sigma10_large_run2-reconnection.png)
![ゲート用 run](images/reconnection/pair_sigma10-reconnection.png)
![xl run](images/reconnection/pair_sigma10_xl-reconnection.png)

</details>

| run | 計算領域 [c/ω_pe] | p（dN/dγ ∝ γ^−p） | Werner 2016 | y = y₁ 上の率の最大値 | y = y₁ 上の活動期の平均率 | 変換された磁場エネルギー | E∥ の寄与（上位 1 %） | 平衡からのずれ / B₀ |
|---|---|---|---|---|---|---|---|---|
| `pair_sigma10`（ゲート） | 100 × 100 | 2.43 ± 0.05 | 2.12 | 0.208 | 0.104 | 55% | +0.005 | 0.0114 |
| `pair_sigma10_large` | 400 × 200 | 2.10 ± 0.03 | 2.12 | 0.191 | 0.064 | 77% | +0.005 | 0.0068 |
| `pair_sigma10_large_run2` | 400 × 200 | 2.10 ± 0.03 | 2.12 | 0.193 | 0.074 | 76% | -0.005 | 0.0068 |
| `pair_sigma10_xl` | 800 × 400 | 2.04 ± 0.02 | 2.12 | 0.168 | 0.066 | 78% | -0.004 | 0.0000 |

- **ゲート**（`pair_sigma10`）: テアリングが始まる前（t ≤ 10）、B_x(y) の分布は解析的な平衡から B₀ の 5 % 以内に
  保たれ、ガウスの法則が成り立ちます（2.6e-13）。それ以外はすべて報告のみです。
- **率**: 最大値は初期のテアリングによるものです。活動期の平均は、ゲート用領域では発表値の 0.1 v_A に近く、
  大きな領域では低くなります。大きな領域の率には、初期のピークの後にいくつかのバーストが見えます（上の中央の
  パネル）。example の README は、これをプラズモイドの合体によるものとしています。
- **2 倍の計算領域と 2 倍の時間**（`pair_sigma10_xl`、800 × 400 c/ω_pe、t = 4000 ω_pe⁻¹ まで、粒子数
  367,676,842）: 指数は
  2.04 ± 0.02 です。半分の
  領域では 2.10 と
  2.10、Werner et al.（2016）では
  2.12 です。指数は 0.06 以内で領域の大きさによりません。
  スペクトルの高エネルギー側のカットオフは、半分の領域より 17–32 % 高いだけで 2 倍にはならず、同じ時刻で
  比べると等しくなります。表は example の README にあります。
- **加速の経路**: 追跡した電子のうち最もエネルギーの高い 1 % は、B に平行な電場成分（E∥）からはほとんど
  エネルギーを得ていません（E∥ の寄与 ≈ 0）。エネルギーは E⊥、つまり外向きの流れとプラズモイドの運動による
  電場から来ています。追跡データは 2.5 ω_pe⁻¹ ごとの記録なので、この内訳は目安です。

## 補足

- **大きな run の 2 つの実現**: 同じ設定・同じシードで、この設定に影響しない 2 つのコミットで実行したもの
  です。GPU の電流割り付けは原子的加算の順序が非決定的で、乱流が丸め誤差の違いを増幅するため、2 つの run は
  独立な実現になります。指数はフィット誤差の範囲で一致し
  （2.101 と 2.104）、
  平均率は 0.064 と
  0.074 v_A です。

## 再現方法

```bash
python -m pypic.launch -n 4 examples/reconnection/run.py --config examples/reconnection/configs/pair_sigma10.yaml \
    --out output/wiki/reconnection/pair_sigma10
python examples/reconnection/analyze.py output/wiki/reconnection/pair_sigma10 --movie
```

## データの出所

| ケース | データ | シミュレーションのコミット | run id | 開始時刻 | GPU | 出力ディレクトリ | 記録済みエビデンス |
|---|---|---|---|---|---|---|---|
| `pair_sigma10` | 新規実行 | `a8caa8f69` | c3f0cc43 | 2026-11-10T02:07:39+09:00 | 4 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/wiki/reconnection/pair_sigma10` | — |
| `pair_sigma10_large` | 記録済み本番実行 | `200af1306` | — | 2026-11-09T23:06:33+09:00 | 8 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/reconnection/pair_sigma10_large` | `bench/results/2026-11-09-200af1306-example-reconnection-pair_sigma10_large.json` |
| `pair_sigma10_large_run2` | 記録済み本番実行 | `d9637cd9f` | e879cfd6 | 2026-11-10T00:33:10+09:00 | 8 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/reconnection/pair_sigma10_large_run2` | `bench/results/2026-11-10-d9637cd9f-example-reconnection-pair_sigma10_large-run-e879cfd6.json` |
| `pair_sigma10_xl` | 記録済み本番実行 | `29451458d` | 0e8c5abd | 2026-11-11T22:26:31+09:00 | 8 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/reconnection/pair_sigma10_xl` | `bench/results/2026-11-11-29451458d-example-reconnection-pair_sigma10_xl-run-0e8c5abd.json` |

## 参考文献

- G. R. Werner, D. A. Uzdensky, B. Cerutti, K. Nalewajko and M. C. Begelman, "The extent of power-law
  energy spectra in collisionless relativistic magnetic reconnection in pair plasmas", ApJL 816, L8 (2016).
- L. Sironi and A. Spitkovsky, "Relativistic reconnection: an efficient source of non-thermal particles",
  ApJL 783, L21 (2014).
- G. R. Werner, D. A. Uzdensky, M. C. Begelman, B. Cerutti and K. Nalewajko, "Non-thermal particle
  acceleration in collisionless relativistic electron–proton reconnection", MNRAS 473, 4840 (2018).
- E. G. Harris, "On a plasma sheath separating regions of oppositely directed magnetic field",
  Nuovo Cimento 23, 115 (1962).

---
*この記事の数値・図・動画はコミット `a3b3c722e` の解析コードで 2026-11-12 に生成しました。*

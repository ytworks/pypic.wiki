[English](Alfven-Inflow) · **日本語** · ソース: [`examples/alfven_inflow`](https://github.com/ytworks/pypic/tree/main/examples/alfven_inflow)

# 流れに運ばれて衝撃波へ入るアルヴェン的な波

磁化した電子–イオンプラズマ（m_i/m_e = 16）が、磁場 B₀ = B₀ ŷ を横切って −x
方向へ流れます。プラズマは x+ 面から注入され、B₀ に沿って伝わる円偏光の波を運び込みます。波は冷たい 2 流体
プラズマの R 波で、k d_i = 0.785、|δB| = 0.2 B₀ です。
開いた箱（ゲート）では、波は箱を横切り、その k モードは入射波との差が平均で 2.2%（B_x）、
2.5%（B_z）です。x− に反射壁を置くと（ピストン）、流れが積み上がって垂直衝撃波
（衝撃波の系でのアルヴェン・マッハ数 4.4）ができ、波を運ぶプラズマの中へ
進みます。

この例は、エンジンの 3 つの機能を使います。乱流流入面（PIC-D26）、凍結された初期状態（PIC-D24: ベクトル
ポテンシャル、形を与えた速度、電子の変位による E）、再開用チェックポイント（PIC-D25。ピストンの設定が書き
出します）です。

## 物理

**冷たいプラズマの平行伝搬波。** B₀ = B₀ ŷ の中で静止した電子とイオンは、波 E e^{i(ky − ωt)} に冷たい応答
−iω v = (q/m)(E + v × B₀) で動きます。その電流で、(z, x) 面の円偏光ベクトルについてマクスウェル方程式が
閉じます。サイクロトロン共鳴より下の 2 つの根が、電子と同じ向きに回る R 波と、イオンと同じ向きに回る L 波です。
これらは教科書の関係式と一致します。

```math
\frac{k^2 c^2}{\omega^2} = 1 - \sum_s \frac{\omega_{ps}^2}{\omega(\omega \pm \Omega_s)} ,
\qquad \frac{\omega}{k v_A} \simeq 1 \pm \frac{k d_i}{2} \quad (k d_i \ll 1) .
```

\+ が R 波です。箱の系ではプラズマは −V₀ x̂ で動きます。k は流れに垂直なので、波の位相 k y − ωt は箱の系でも
同じです。電場は E = E_rest − v_d × B となり、運動による電場 −V₀ δB_z ŷ が加わります。

**流入面。** 流入面の表は、波の B、E と各粒子種の速度を、k·r − ωt + φ の cos と sin の成分として持ちます。
入ってくる粒子は、生まれた位置と時刻の波の速度を受け取ります。場は、流入面上の全場・散乱場境界から入ります。

**ピストン衝撃波。** 静止した壁が流れを止め、衝撃波は速度 V_sh で外へ進み、下流は静止します。衝撃波の系での
上流の速度は U₁ = V₀ + V_sh なので、r = n₂/n₁ = U₁/V_sh です。r は M_A = U₁/v_A の垂直 MHD 衝撃波の
圧縮比です（γ = 5/3）。

```math
(2-\gamma) r^2 + \left[\gamma(\beta+1) + (\gamma-1) M_A^2\right] r - (\gamma+1) M_A^2 = 0 ,
\qquad V_{sh} = \frac{V_0}{r - 1} .
```

下流の温度 T_e + T_i は運動量流束から決まります。プラズマに凍結した磁場なら、法線成分 δB_x は変わらず、
接線成分 δB_z は r 倍に圧縮されます。

| 量 | ゲート | ピストン |
|---|---|---|
| アルヴェン速度 v_A | 0.0243 c | 0.0243 c |
| 流れの速度 V₀ | 0.0485 c | 0.0728 c |
| 波の振動数 ω / (k v_A)（R 波） | 1.385 | 1.385 |
| プラズマ β | 0.40 | 0.40 |
| ジャンプ条件: r、V_sh、M_A | — | 3.16、0.0336 c、4.39 |

## 実験条件

規格化単位: c = ε₀ = 1、長さは d_e = c/ω_pe、時間は 1/ω_pe、各粒子種の密度 n₀ = 1。z 方向は 2 セルの
準 2 次元です。

- **ゲート（`gate`）**: x− はプラズマが出ていく開放面です。t = 0 で箱全体に波を置きます（B_x、B_z、E_x は
  y 方向のプロファイル、E_z は電子の z 方向の変位、速度は形を与えた摂動）。x+ 面はマーダー領域つきの `flux`
  面です。
- **ピストン（`piston`）**: x− は反射壁です。波に包絡線 h(x) を掛けて置きます。h は壁から 4 d_e 以内で 0、
  12 d_e で 1 になり、流入面の手前 9 d_e で 0 に戻ります。B はベクトルポテンシャル A_z = h a_x(y)、
  A_x = −h a_z(y) から作り（∇·B = 0 が厳密に成り立ちます）、E_x と E_z は電子の変位で作ります。流入面は
  t = 0 から波を運び込みます。4000 ステップごとに再開用チェックポイントを書きます。
- **ヌル run（`piston_null`）**: 波のないピストン（振幅 0 の表）。衝撃波自身の k モードを測ります。

| ケース | `gate` | `piston` | `piston_null` |
|---|---|---|---|
| **データ** | 新規実行 | 記録済み本番実行 | 記録済み本番実行 |
| **解法** | explicit | explicit | explicit |
| **格子数** | 256 × 128 × 2 | 384 × 128 × 2 | 384 × 128 × 2 |
| **計算領域 [c/ω_pe]** | 64 × 32 × 0.5 | 96 × 32 × 0.5 | 96 × 32 × 0.5 |
| **Δx [c/ω_pe]** | 0.25 | 0.25 | 0.25 |
| **Δt [1/ω_pe]** | 0.1 | 0.1 | 0.1 |
| **ステップ数** | 3,000 | 13,000 | 13,000 |
| **終了時刻 [1/ω_pe]** | 300 | 1300 | 1300 |
| **セルあたり粒子数** | 32 | 32 | 32 |
| **マクロ粒子数** | 4,194,278 | 6,291,962 | 6,291,959 |
| **粒子種** | e (q=-1, m=1): n=1, u=(-0.04856, 0, 0), θ=0.001, perturbation: ξ_z 0.000475 cos(y), u_x 0.00508 cos(y), u_z 0.00508 cos(y)<br>i (q=+1, m=16): n=1, u=(-0.04856, 0, 0), θ=6.25e-05, perturbation: u_x 0.00231 cos(y), u_z 0.00231 cos(y) | e (q=-1, m=1): n=1, u=(-0.07295, 0, 0), θ=0.001, perturbation: ξ_x 0.000475 cos(y) × table(x), ξ_z 0.000475 cos(y) × table(x), u_x 0.00508 cos(y) × table(x), u_z 0.00508 cos(y) × table(x)<br>i (q=+1, m=16): n=1, u=(-0.07295, 0, 0), θ=6.25e-05, perturbation: u_x 0.00231 cos(y) × table(x), u_z 0.00231 cos(y) × table(x) | e (q=-1, m=1): n=1, u=(-0.07295, 0, 0), θ=0.001<br>i (q=+1, m=16): n=1, u=(-0.07295, 0, 0), θ=6.25e-05 |
| **境界条件** | x: open/open + flux inflow, y: periodic, z: periodic | x: reflecting/open + flux inflow, y: periodic, z: periodic | x: reflecting/open + flux inflow, y: periodic, z: periodic |
| **外部場・初期場** | B0=(0, 0.1, 0), E0=(0, 0, 0.004851), Bx profile cos, Bz profile cos, Ex profile cos, inflow fluctuation at x+: 1 mode(s) | B0=(0, 0.1, 0), E0=(0, 0, 0.007276), Az potential cos(y) × table(x), Ax potential cos(y) × table(x), inflow fluctuation at x+: 1 mode(s) | B0=(0, 0.1, 0), E0=(0, 0, 0.007276), inflow fluctuation at x+: 1 mode(s) |
| **電流フィルタ** | 二項フィルタ 4 パス | 二項フィルタ 4 パス | 二項フィルタ 4 パス |
| **GPU 数** | 2 | 2 | 2 |
| **計算時間** | 30 s | 131 s | 117 s |

<details><summary>プランナーのパラメータ</summary>

| プランナーのパラメータ | `gate` | `piston` | `piston_null` |
|---|---|---|---|
| `mass_ratio` | 16 | 16 | 16 |
| `wpe_wce` | 10 | 10 | 10 |
| `theta_e` | 0.001 | 0.001 | 0.001 |
| `flow_mach` | 2 | 3 | 3 |
| `branch` | R | R | R |
| `amplitude` | 0.2 | 0.2 | 0.2 |
| `ly` | 32 | 32 | 32 |
| `lx` | 64 | 96 | 96 |
| `load` | uniform | envelope | envelope |
| `wall` | False | True | True |
| `ppc` | 32 | 32 | 32 |
| `t_end` | 300 | 1,300 | 1,300 |
| `wall_ramp` | — | 4 × 12 | 4 × 12 |
| `face_ramp` | — | 8 | 8 |
| `frames` | — | 65 | 65 |
| `profiles` | — | 130 | 130 |
| `spectra` | — | 26 | 26 |
| `wave` | — | — | False |

</details>

## アニメーション

ゲート: 開いた箱を流れに運ばれて横切る波。

![ゲート](images/alfven_inflow/gate.gif)

ピストン: 衝撃波が波の中へ進みます。

![ピストン](images/alfven_inflow/piston.gif)

- **左、z = 0 の面の B_z / B₀。**
- **中央、z = 0 の面のイオン密度。**
- **右、y と z で平均した電子とイオンの密度。**

## ゲート: 入射波との比較

![ゲート](images/alfven_inflow/gate-alfven_inflow.png)

終了時の B_z、各 x 列の k モードと入射波の比較、密度です。

| 量 | PIC | ゲート |
|---|---|---|
| B_x の列ごとの誤差の最大値（x > 10 d_e） | 9.8% | ≤ 12 % |
| B_x の列ごとの誤差の平均（10 < x < 60 d_e） | 2.2% | ≤ 4 % |
| B_z の列ごとの誤差の最大値 | 10.9% | ≤ 12 % |
| B_z の列ごとの誤差の平均 | 2.5% | ≤ 4 % |
| 2 d_e ごとの密度 | 1.0% 以内 | 10 % |
| ガウスの法則、max\|∇·E − ρ\| | 4e-15 | ≤ 1e-10 |
| max\|∇·B\| | 1e-14 | ≤ 1e-12 |
| 平均振幅比 B_x、B_z | 0.991、0.979 | 報告のみ |

基準は最初の run の前に決めました。列ごとの誤差が最大になるのは流入面のすぐ内側です。

## ピストン: 衝撃波と波

![ピストン](images/alfven_inflow/piston-alfven_piston.png)

終了時の B_z と衝撃波の位置（破線）、x–t 面のイオン密度と衝撃波の位置、衝撃波の前・遠い上流・後ろでの B_x と
B_z の k モード、電子のスペクトルです。これらは報告のみで、ゲートの基準ではありません。

| 量 | 波あり | ヌル run（波なし） | ジャンプ条件 |
|---|---|---|---|
| 衝撃波の速度（後半で当てはめ） | 0.0320 c | 0.0367 c | 0.0336 c |
| 下流の密度 n₂ / n₁ | 2.94 | 2.71 | 3.16 |
| 下流の B_y / B₀ | 2.94 | 2.72 | 3.16 |
| 下流の (T_e + T_i) / ジャンプ条件 | 1.02 | 0.99 | 1 |
| 下流の T_e、T_i [m_e c²] | 4.62e-03、2.38e-02 | 3.81e-03、2.38e-02 | 和 2.80e-02 |
| B_x モード 前 / 後ろ（波の振幅単位） | 0.97 / 2.40 | 0.014 / 0.62 | 凍結: 後ろ = 前 |
| B_z モード 前 / 後ろ（波の振幅単位） | 1.13 / 4.25 | 0.028 / 0.64 | 凍結: 後ろ = r × 前 |
| ガウスの法則、max\|∇·B\| | 1e-14、7e-14 | 9e-15、7e-14 | ≤ 1e-10、≤ 1e-12 |

モードの値は、両方の窓に列がある出力についての平均です。前は x_sh + 4 から x_sh + 20 d_e（反射イオンの
フットがある範囲）、後ろは 0.2 x_sh から x_sh − 4 d_e です。

## 補足

- **衝撃波の後ろの k モードは、凍結した磁場の値より大きくなります。** 衝撃波を横切って B_x は
  2.5 倍、B_z は 3.7 倍になります（凍結なら 1 倍と
  3.16 倍）。ヌル run では、衝撃波自身のその k の揺らぎが、波の振幅単位で
  平均で 0.62（B_x）と 0.64（B_z）、終了時に
  1.23 と 2.14 です（波ありでは
  2.55 と 5.23）。どちらも
  1 回の run で、この例では衝撃波自身のさざ波と、衝撃波を通った波とを分けられません。
- **衝撃波の速度と圧縮比は 2 つの run で異なります**（ジャンプ条件に対して波ありで
  0.951 倍、波なしで 1.090 倍）。どちらも
  1 回の run を 1 つの時刻で測った値です。
- **包絡線を流入面でも 0 にする理由。** エンジンは、非周期面に接するベクトルポテンシャルがその面で 0 でないと
  受け付けません（反射壁は法線方向の B を 0 にするため）。そのため流入面の手前 9 d_e は波なしで始まります。
  このプラズマは V₀ で押し流され、t ≈ 850 ごろ衝撃波に届き、その後は流入面から入った波が衝撃波に当たります。
- **ヌル run が表を持つ理由。** エンジンが壁に接する運動による電場 E₀ を許すのは、同じ軸の開放面が揺らぎの表を
  持つときだけです。ヌル run は振幅 0 の表を持ちます。
- 波の y 方向の運動による電場（−V₀ δB_z）は置いていません。その電荷 v₀ δv / c² を粒子が持たないためで、
  プラズマが自分でこの電場を作ります。

## 再現方法

```bash
python -m pypic.launch -n 2 examples/alfven_inflow/run.py \
    --config examples/alfven_inflow/configs/gate.yaml --out output/wiki/alfven_inflow/gate
python -m pypic.launch -n 2 examples/alfven_inflow/run.py --config examples/alfven_inflow/configs/piston.yaml
python -m pypic.launch -n 2 examples/alfven_inflow/run.py --config examples/alfven_inflow/configs/piston.yaml \
    --set wave=false --out output/alfven_inflow/piston_null
python examples/alfven_inflow/analyze.py output/alfven_inflow/piston --movie
```

## データの出所

| ケース | データ | シミュレーションのコミット | run id | 開始時刻 | GPU | 出力ディレクトリ | 記録済みエビデンス |
|---|---|---|---|---|---|---|---|
| `gate` | 新規実行 | `fefc23afd` | 20059244 | 2026-11-14T03:57:14+09:00 | 2 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/wiki/alfven_inflow/gate` | — |
| `piston` | 記録済み本番実行 | `ef4fc4f08` | d6f52e61 | 2026-11-14T03:50:59+09:00 | 2 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/alfven_inflow/piston` | `bench/results/2026-11-14-ef4fc4f08-example-alfven_inflow-piston-run-d6f52e61.json` |
| `piston_null` | 記録済み本番実行 | `ef4fc4f08` | b4f6699d | 2026-11-14T03:51:00+09:00 | 2 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/alfven_inflow/piston_null` | `bench/results/2026-11-14-ef4fc4f08-example-alfven_inflow-piston-run-b4f6699d.json` |

## 参考文献

- T. H. Stix, *Waves in Plasmas* (AIP, New York, 1992), chapter 2: 冷たいプラズマの R 波と L 波。
- E. R. Priest, *Solar Magnetohydrodynamics* (Reidel, Dordrecht, 1982): 垂直 MHD 衝撃波のジャンプ条件。

---
*この記事の数値・図・動画はコミット `fefc23afd` の解析コードで 2026-11-14 に生成しました。*

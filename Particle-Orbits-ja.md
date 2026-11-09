[English](Particle-Orbits) · **日本語** · ソース: [`examples/particle_orbits`](https://github.com/ytworks/pypic/tree/main/examples/particle_orbits)

# 与えられた場の中のテスト粒子軌道

粒子プッシャーは PIC コードの心臓部です。ここでは、相対論的な軌道が閉じた式で分かっている場の中でテスト電子を
動かします。テスト粒子は場を感じますが電流を割り付けないので、場は与えたとおりに保たれます。すべての軌道を
毎ステップ追跡し、厳密解と比べます。どのケースでも位置誤差の最大値は軌道の大きさの
0.32%（ジャイロ運動）以下で、Δt を半分にすると誤差は
3.76（平面波）〜 4.00 分の 1 になります。
スキームは 2 次精度です。

## 物理

| 設定 | 場 | 厳密解 |
|---|---|---|
| `gyration` | 一様な B_z、u⊥ = 0.1 … 10 | 角振動数 qB/(γm)、半径 u⊥m/(qB) の回転 |
| `exb` | E_y と B_z、E/B = 0.5 | E×B/B² でドリフトする案内中心のまわりのジャイロ運動。ドリフト系で厳密に解く |
| `hyperbolic` | 一様な E_x、静止から | u = qEt/m、x = (m/qE)(√(1 + (qEt/m)²) − 1) |
| `e_gt_b` | E_y > B_z（E/B > 1） | B/E で動く系での双曲線運動を実験室系に戻したもの |
| `plane_wave` | 真空中の平面波、a₀ = 2、Yee 格子の厳密な固有モード | 光面不変量 γ − u_x = 1: 8 の字軌道、ドリフト a₀²/(4 + a₀²) = 0.5 c |

解は `examples/particle_orbits/theory.py` にあり、それ自体を ODE の数値積分と 1e-11 の精度で照合しています。
相対論的ボリスプッシュは B による運動量の回転を厳密に行うので、純粋な磁場中では |u| が丸め誤差の範囲で
保存されます。

## 実験条件

規格化単位: c = 1、長さは c/ω、時間は 1/ω。ω は各ケースの特性周波数（サイクロトロン周波数または波の
周波数）です。各ケースでテスト電子 8 個、GPU 1 枚を使い、Δt と Δt/2 で 2 回ずつ計算します（平面波では Δx も
半分にします）。

| ケース | `gyration` | `exb` | `hyperbolic` | `e_gt_b` | `plane_wave` |
|---|---|---|---|---|---|
| **データ** | 新規実行 | 新規実行 | 新規実行 | 新規実行 | 新規実行 |
| **解法** | explicit | explicit | explicit | explicit | explicit |
| **格子数** | 8 × 8 × 8 | 8 × 8 × 8 | 8 × 8 × 8 | 8 × 8 × 8 | 128 × 4 × 4 |
| **計算領域 [c/ω_pe]** | 16 × 16 × 16 | 16 × 16 × 16 | 16 × 16 × 16 | 16 × 16 × 16 | 6.283 × 6.283 × 6.283 |
| **Δx [c/ω_pe]** | 2 | 2 | 2 | 2 | 0.04909 × 1.571 × 1.571 |
| **Δt [1/ω_pe]** | 0.05 | 0.05 | 0.07958 | 0.03183 | 0.02454 |
| **ステップ数** | 629 | 1,257 | 1,257 | 1,257 | 1,536 |
| **終了時刻 [1/ω_pe]** | 31.45 | 62.85 | 100 | 40.01 | 37.7 |
| **セルあたり粒子数** | 1 | 1 | 1 | 1 | 1 |
| **マクロ粒子数** | 8 | 8 | 8 | 8 | 8 |
| **粒子種** | electron (q=-1, m=1): 8 test particles | electron (q=-1, m=1): 8 test particles | electron (q=-1, m=1): 8 test particles | electron (q=-1, m=1): 8 test particles | electron (q=-1, m=1): 8 test particles |
| **境界条件** | x, y, z: periodic | x, y, z: periodic | x, y, z: periodic | x, y, z: periodic | x, y, z: periodic |
| **外部場・初期場** | B0=(0, 0, 1) | B0=(0, 0, 1), E0=(0, 0.5, 0) | E0=(0.2, 0, 0) | B0=(0, 0, 0.3), E0=(0, 0.5, 0) | plane_wave |
| **電流フィルタ** | なし | なし | なし | なし | なし |
| **GPU 数** | 1 | 1 | 1 | 1 | 1 |
| **計算時間** | 2 s | 4 s | 4 s | 4 s | 5 s |

<details><summary>プランナーのパラメータ</summary>

| プランナーのパラメータ | `gyration` | `exb` | `hyperbolic` | `e_gt_b` | `plane_wave` |
|---|---|---|---|---|---|
| `case` | gyration | exb | hyperbolic | e_gt_b | plane_wave |
| `B` | 1 | 1 | — | 0.3 | — |
| `periods` | 5 | 10 | 10 | 10 | 3 |
| `E` | — | 0.5 | 0.2 | 0.5 | — |
| `a0` | — | — | — | — | 2 |
| `n_particles` | — | — | — | — | 8 |
| `cells_per_wavelength` | — | — | — | — | 128 |

</details>

## アニメーション

![テスト粒子軌道](images/particle_orbits/orbits.gif)

各パネルでは、PIC の軌道（色付きの実線）を厳密な軌道（黒の破線）の上に描いていきます。両者は 1 % の何分の
1 という精度で一致するので、破線は PIC の線に隠れて見えません。

- **ジャイロ運動**: u⊥ = 2.7、5.2、10 の 3 個の電子。運動量が大きいほど半径が大きくなります。
- **E×B ドリフト**: x 方向にドリフトするサイクロイド。
- **双曲線運動**: 一定の E_x の下での x(t)。速度は c に近づいていきます。
- **E > B**: 電場が勝ち、電子は走り去ります。
- **平面波**: 平均ドリフトとともに動く系で見ると、軌道は古典的な 8 の字になります。

## 厳密解との比較

### 2 次の収束

![時間刻みに対する誤差](images/particle_orbits/convergence.png)

各ケースの Δt と Δt/2 での最大位置誤差（軌道の大きさで規格化）。破線は傾き 2 の目安線で、2 次精度の
スキームなら Δt を半分にすると誤差は 4 分の 1 になります。

| 設定 | Δt | Δt での最大誤差 | Δt/2 での最大誤差 | 比 | ゲート |
|---|---|---|---|---|---|
| `gyration` | 0.05 | 3.23e-03 | 8.08e-04 | 4.000 | 誤差 ≤ 2 %、比 3〜5 |
| `exb` | 0.05 | 2.03e-04 | 5.08e-05 | 4.000 | 誤差 ≤ 2 %、比 3〜5 |
| `hyperbolic` | 0.07958 | 5.55e-07 | 1.39e-07 | 4.000 | 誤差 ≤ 2 %、比 3〜5 |
| `e_gt_b` | 0.03183 | 4.05e-07 | 1.02e-07 | 3.992 | 誤差 ≤ 2 %、比 3〜5 |
| `plane_wave` | 0.02454 | 4.45e-04 | 1.18e-04 | 3.762 | 誤差 ≤ 2 %、比 3〜5 |

平面波のドリフト速度: 測定 0.4998 c、理論 0.5000 c。

### 各ケースの軌道と誤差

左: x–y 面の軌道。PIC（色）を厳密解（破線）に重ねたもの。右: |x_PIC − x_厳密| の時間変化。

![gyration](images/particle_orbits/gyration-orbits.png)
![E×B](images/particle_orbits/exb-orbits.png)
![hyperbolic](images/particle_orbits/hyperbolic-orbits.png)
![E > B](images/particle_orbits/e_gt_b-orbits.png)
![plane wave](images/particle_orbits/plane_wave-orbits.png)

## 補足

- **比が 2 ではなく 4 になる理由**: 陽解法は運動量を半ステップ過去に戻すところから始めるので、位置と運動量は
  最初から、リープフロッグ法の前提どおり Δt/2 ずれています。そのため全体の誤差が 2 次になります。
- **平面波**: 波は Yee 格子の固有モードなので、この run では Δt と一緒に Δx も細かくしています。その比
  （3.76）は空間と時間をあわせた収束を表し、4 より少し小さくなります。

## 再現方法

```bash
python -m pypic.launch -n 1 examples/particle_orbits/run.py --config examples/particle_orbits/configs/plane_wave.yaml \
    --out output/wiki/particle_orbits/plane_wave
python -m pypic.launch -n 1 examples/particle_orbits/run.py --config examples/particle_orbits/configs/plane_wave.yaml \
    --set dt_scale=0.5 --out output/wiki/particle_orbits/plane_wave_half
python examples/particle_orbits/analyze.py output/wiki/particle_orbits/plane_wave \
    --refined output/wiki/particle_orbits/plane_wave_half
```

## データの出所

| ケース | データ | シミュレーションのコミット | run id | 開始時刻 | GPU | 出力ディレクトリ | 記録済みエビデンス |
|---|---|---|---|---|---|---|---|
| `gyration` | 新規実行 | `a8caa8f69` | bb905789 | 2026-11-10T02:05:24+09:00 | 1 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/wiki/particle_orbits/gyration` | — |
| `gyration` (細分化実行（Δt/2）) | 新規実行 | `a8caa8f69` | 7eb1f5b3 | 2026-11-10T02:05:27+09:00 | 1 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/wiki/particle_orbits/gyration_half` | — |
| `exb` | 新規実行 | `a8caa8f69` | 332fc359 | 2026-11-10T02:05:32+09:00 | 1 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/wiki/particle_orbits/exb` | — |
| `exb` (細分化実行（Δt/2）) | 新規実行 | `a8caa8f69` | a746a62a | 2026-11-10T02:05:37+09:00 | 1 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/wiki/particle_orbits/exb_half` | — |
| `hyperbolic` | 新規実行 | `a8caa8f69` | 823a0810 | 2026-11-10T02:05:46+09:00 | 1 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/wiki/particle_orbits/hyperbolic` | — |
| `hyperbolic` (細分化実行（Δt/2）) | 新規実行 | `a8caa8f69` | 23578918 | 2026-11-10T02:05:51+09:00 | 1 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/wiki/particle_orbits/hyperbolic_half` | — |
| `e_gt_b` | 新規実行 | `a8caa8f69` | 78b16080 | 2026-11-10T02:06:01+09:00 | 1 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/wiki/particle_orbits/e_gt_b` | — |
| `e_gt_b` (細分化実行（Δt/2）) | 新規実行 | `a8caa8f69` | f26527e9 | 2026-11-10T02:06:06+09:00 | 1 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/wiki/particle_orbits/e_gt_b_half` | — |
| `plane_wave` | 新規実行 | `a8caa8f69` | eacd3577 | 2026-11-10T02:06:15+09:00 | 1 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/wiki/particle_orbits/plane_wave` | — |
| `plane_wave` (細分化実行（Δt/2）) | 新規実行 | `a8caa8f69` | e09fa084 | 2026-11-10T02:06:21+09:00 | 1 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/wiki/particle_orbits/plane_wave_half` | — |

## 参考文献

- J. P. Boris, "Relativistic plasma simulation — optimization of a hybrid code", Proc. 4th Conf. Num.
  Sim. Plasmas, 3 (1970).
- L. D. Landau and E. M. Lifshitz, *The Classical Theory of Fields*（一様な定常場と平面波の中の荷電粒子の運動）.

---
*この記事の数値・図・動画はコミット `4c2c58602` の解析コードで 2026-11-10 に生成しました。*

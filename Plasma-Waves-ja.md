[English](Plasma-Waves) · **日本語** · ソース: [`examples/plasma_waves`](https://github.com/ytworks/pypic/tree/main/examples/plasma_waves)

# 熱的プラズマ波: 雑音から読む分散関係

静止した一様なマクスウェル分布のプラズマは決して静かではありません。熱揺らぎがプラズマのあらゆる固有
モードを励起するので、場の時空間フーリエ変換 |F(k, ω)|² を取ると分散関係 ω(k) の枝が直接見えます。摂動は
一切与えず、シミュレーションを放置して得たスペクトルを線形理論に重ねます。ゲート対象の枝は、k についての
中央値で 0.05%（O モード）から
1.4%（ラングミュア波）の精度で一致します。

## 物理

| 設定 | 磁場 | 比較する枝（理論は `pypic.theory.waves`） |
|---|---|---|
| `unmagnetized` | なし | E_x: ラングミュア波。マクスウェル分布の誘電関数の運動論的な根（kλ_D ≪ 1 ではボーム–グロス ω² = ω_pe² + 3k²v_t²）。E_y, E_z: 光の波 ω² = ω_pe² + c²k²（Yee 格子とリープフロッグ時間積分の数値分散を含む） |
| `perpendicular` | B₀ ∥ z、k ⊥ B₀、ω_ce = 0.5 ω_pe | E_z: 正常波（O モード）。E_y: 異常波（X モード）の上側・下側の枝。E_x: サイクロトロン高調波の間の電子バーンスタイン波 |
| `parallel` | B₀ ∥ x、k ∥ B₀、ω_ce = 1.5 ω_pe | E_y, E_z: ホイッスラー波、R 波、L 波。E_x: ラングミュア波 |
| `ion_acoustic` | なし、m_i/m_e = 25、T_e/T_i = 50 | E_x: イオン音波。電子とイオンのランダウ減衰を含む運動論的な根 |

冷たい磁化プラズマの枝はスティックスの誘電テンソルから求まります。たとえば X モードは次を満たします。

```math
n^2 = \frac{c^2k^2}{\omega^2} = \frac{(\omega^2-\omega_{pe}^2)^2 - \omega^2\omega_{ce}^2}
{\omega^2(\omega^2 - \omega_{uh}^2)}, \qquad \omega_{uh}^2 = \omega_{pe}^2 + \omega_{ce}^2 ,
```

電子バーンスタイン波は、熱的ラーマー半径 ρ_e = v_te/ω_ce を使った垂直方向の熱い（静電的な）誘電関数の根です。

```math
1 = \frac{2\omega_{pe}^2}{\omega_{ce}^2}\sum_{n=1}^{\infty}
\frac{n^2\, e^{-\lambda} I_n(\lambda)/\lambda}{\omega^2/\omega_{ce}^2 - n^2},
\qquad \lambda = k^2\rho_e^2 .
```

λ → 0 で、第 1 バンドは高域混成周波数 ω_uh に、その他のバンドは高調波 nω_ce に近づきます。

## 実験条件

規格化単位: c = ε₀ = 1、長さは c/ω_pe、時間は 1/ω_pe、θ = T/(m c²)。計算領域は k ∥ x の準 1 次元で
Δx = λ_De、ラインアウトは横方向 8 × 8 セルで平均しています。周波数分解能は Δω = 2π/t_end =
0.0209 ω_pe（t_end = 300）です。

| ケース | `unmagnetized` | `perpendicular` | `parallel` | `ion_acoustic` |
|---|---|---|---|---|
| **データ** | 新規実行 | 新規実行 | 新規実行 | 新規実行 |
| **解法** | explicit | explicit | explicit | explicit |
| **格子数** | 512 × 8 × 8 | 512 × 8 × 8 | 512 × 8 × 8 | 512 × 8 × 8 |
| **計算領域 [c/ω_pe]** | 51.2 × 0.8 × 0.8 | 16.19 × 0.253 × 0.253 | 16.19 × 0.253 × 0.253 | 51.2 × 0.8 × 0.8 |
| **Δx [c/ω_pe]** | 0.1 | 0.03162 | 0.03162 | 0.1 |
| **Δt [1/ω_pe]** | 0.05485 | 0.01734 | 0.01734 | 0.05485 |
| **ステップ数** | 5,470 | 17,297 | 17,297 | 27,349 |
| **終了時刻 [1/ω_pe]** | 300 | 300 | 300 | 1500 |
| **セルあたり粒子数** | 64 | 64 | 64 | 64 |
| **マクロ粒子数** | 4,194,304 | 4,194,304 | 4,194,304 | 4,194,304 |
| **粒子種** | electron (q=-1, m=1): n=1, θ=0.01<br>ion (q=+1, m=1836.15): n=1, θ=5.45e-08 | electron (q=-1, m=1): n=1, θ=0.001<br>ion (q=+1, m=1836.15): n=1, θ=5.45e-09 | electron (q=-1, m=1): n=1, θ=0.001<br>ion (q=+1, m=1836.15): n=1, θ=5.45e-09 | electron (q=-1, m=1): n=1, θ=0.01<br>ion (q=+1, m=25): n=1, θ=8e-06 |
| **境界条件** | x, y, z: periodic | x, y, z: periodic | x, y, z: periodic | x, y, z: periodic |
| **外部場・初期場** | なし | B0=(0, 0, 0.5) | B0=(1.5, 0, 0) | なし |
| **電流フィルタ** | なし | なし | なし | なし |
| **GPU 数** | 4 | 4 | 4 | 4 |
| **計算時間** | 35 s | 96 s | 99 s | 167 s |

<details><summary>プランナーのパラメータ</summary>

| プランナーのパラメータ | `unmagnetized` | `perpendicular` | `parallel` | `ion_acoustic` |
|---|---|---|---|---|
| `geometry` | unmagnetized | perpendicular | parallel | ion_acoustic |
| `theta_e` | 0.01 | 0.001 | 0.001 | 0.01 |
| `mass_ratio` | 1836 | 1836 | 1836 | 25 |
| `nx` | 512 | 512 | 512 | 512 |
| `n_transverse` | 8 | 8 | 8 | 8 |
| `ppc` | 64 | 64 | 64 | 64 |
| `t_end` | 300 | 300 | 300 | 1,500 |
| `k_window` | 3 | 8 | 3 | 10 |
| `wce` | — | 0.5 | 1.5 | — |
| `k_bernstein_max` | — | 40 | — | — |
| `Ti_over_Te` | — | — | — | 0.02 |

</details>

## アニメーション

![熱雑音からのプラズマ波](images/plasma_waves/unmagnetized.gif)

`unmagnetized`。**上段**: 時間とともに描かれる E_x(x, t) と E_y(x, t)。縦波の E_x はゆっくりしたラングミュア
波の波束が入り混じっています。横波の E_y では、光の波がほぼ c で領域を両方向に横切ります（x–t 面で ±45° の
かすかな筋）。**左下**: その時刻のラインアウト。**右下**: エネルギー。運動エネルギーは一定です。場は
ゼロから始まり、数プラズマ周期のうちに熱揺らぎのレベルまで立ち上がった後、ゆっくり増え続けますが、
運動エネルギーより 2 桁以上小さいままです。

## 線形理論との比較

### 理論曲線を重ねた ω–k スペクトル

色はスペクトルパワーの log₁₀、破線と点線が線形理論です。パワーの尾根はすべて理論曲線の上にあります。

![unmagnetized](images/plasma_waves/unmagnetized-omega_k.png)

`unmagnetized`: E_x のラングミュア波、E_y と E_z の光の波。

![perpendicular](images/plasma_waves/perpendicular-omega_k.png)

`perpendicular`: O モード（E_z）、X モードの上側・下側の枝（E_y）、高調波 nω_ce の間のバーンスタイン
バンド（E_x、kρ_e ≈ 3 まで）。

![parallel](images/plasma_waves/parallel-omega_k.png)

`parallel`: ホイッスラー波、R 波、L 波（E_y, E_z）、ラングミュア波（E_x）。

![ion acoustic](images/plasma_waves/ion_acoustic-omega_k.png)

`ion_acoustic`: 低周波のイオン音波の枝。

### 各枝の誤差

![各枝の誤差の中央値](images/plasma_waves/branch_errors.png)

各 k で、理論周波数の ±15 % の範囲でスペクトルのピークを探します。枝が合格となる条件は、k 点の半分以上で
ピークが見つかり、見つかった点の 90 % 以上が理論から max(3 %, 2Δω/ω) 以内にあることです。塗りつぶしの
マーカーはゲート対象の枝、白抜きは報告のみの枝です。

| 設定 | 枝 | 検出 / k 点 | 誤差の中央値 | 最大誤差 | 許容内の割合 | ゲート |
|---|---|---|---|---|---|---|
| `unmagnetized` | E_x: ラングミュア波（運動論） | 24 / 24 | 1.39% | 2.20% | 100% | 対象 |
| `unmagnetized` | E_y: 電磁波（Yee） | 24 / 24 | 0.34% | 1.20% | 100% | 対象 |
| `unmagnetized` | E_z: 電磁波（Yee） | 24 / 24 | 0.32% | 1.18% | 100% | 対象 |
| `perpendicular` | E_z: O モード | 20 / 20 | 0.05% | 0.18% | 100% | 対象 |
| `perpendicular` | E_y: X モード上側 | 20 / 20 | 0.07% | 0.18% | 100% | 対象 |
| `perpendicular` | E_y: X モード下側 | 20 / 20 | 4.65% | 8.88% | 45% | 報告のみ |
| `perpendicular` | E_x: バーンスタイン 1 | 83 / 91 | 0.46% | 1.94% | 100% | 対象 |
| `perpendicular` | E_x: バーンスタイン 2 | 91 / 91 | 0.70% | 1.96% | 100% | 対象 |
| `perpendicular` | E_x: バーンスタイン 3 | 73 / 91 | 0.74% | 1.17% | 100% | 対象 |
| `perpendicular` | E_x: バーンスタイン 4 | 37 / 91 | 0.71% | 3.34% | 97% | 報告のみ |
| `parallel` | E_y: ホイッスラー波 | 6 / 6 | 0.36% | 1.42% | 100% | — |
| `parallel` | E_y: R 波 | 5 / 5 | 0.10% | 0.18% | 100% | — |
| `parallel` | E_y: L 波 | 5 / 5 | 0.01% | 0.07% | 100% | — |
| `parallel` | E_x: ラングミュア波（運動論） | 7 / 7 | 0.17% | 0.19% | 100% | — |
| `ion_acoustic` | E_x: イオン音波（運動論） | 59 / 68 | 3.45% | 9.28% | 90% | — |

「ゲート」は GPU ゲートの run を指します。ゲート設定は `unmagnetized` と `perpendicular` だけで
（`scripts/gpu_gates.py`）、`parallel` と `ion_acoustic` は報告のみです。`parallel` の E_z の行は E_y と
同じ内容なので、上の図にだけ載せています。

ガウスの法則は 1.9e-12（`unmagnetized`）と 1.7e-12
（`perpendicular`）、∇·B は 9.1e-13 の精度で成り立っています。

## 補足

- **X モード下側の枝**（報告のみ）: 高域混成共鳴に近づく枝で、そこでは冷たいプラズマ理論に対する熱的補正が
  小さくなくなるため、表示はしますがゲート対象にはしていません。
- **バーンスタイン第 4 バンド**（報告のみ）: この k 範囲では熱雑音による励起が弱く、ピークが見つかる点が
  半分に届きません。
- **イオン音波**（報告のみ）: この枝は強くランダウ減衰するので、スペクトルのピークが周波数分解能
  （Δω = 0.0042 ω_pe）に比べて幅広くなります。誤差の中央値は
  3.4% で、3 % の許容内にある点は
  90%（必要なのは 90 %）
  なので、この設定は解析の基準を満たしていません。
- **磁化ケースで θ_e = 10⁻³ とする理由**: θ_e = 10⁻² では相対論的な質量増加（⟨γ⟩ − 1 ≈ 1.5 θ_e）が
  サイクロトロン高調波をずらし、バーンスタインバンドが非相対論の理論より 1.5〜4 % 低く出ます。
- **出力間隔**: ラインアウトは解析範囲の最高周波数のナイキストレートで書き出し、各区間で時間平均します。
  これが高 k の電磁雑音に対するエイリアシング防止フィルタになります。

## 再現方法

```bash
python -m pypic.launch -n 4 examples/plasma_waves/run.py --config examples/plasma_waves/configs/unmagnetized.yaml \
    --out output/wiki/plasma_waves/unmagnetized
python examples/plasma_waves/analyze.py output/wiki/plasma_waves/unmagnetized --movie
```

## データの出所

| ケース | データ | シミュレーションのコミット | run id | 開始時刻 | GPU | 出力ディレクトリ | 記録済みエビデンス |
|---|---|---|---|---|---|---|---|
| `unmagnetized` | 新規実行 | `a8caa8f69` | 22186fc9 | 2026-11-10T02:00:01+09:00 | 4 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/wiki/plasma_waves/unmagnetized` | — |
| `perpendicular` | 新規実行 | `a8caa8f69` | 3f66198a | 2026-11-10T02:00:39+09:00 | 4 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/wiki/plasma_waves/perpendicular` | — |
| `parallel` | 新規実行 | `a8caa8f69` | 18f46532 | 2026-11-10T02:08:10+09:00 | 4 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/wiki/plasma_waves/parallel` | — |
| `ion_acoustic` | 新規実行 | `a8caa8f69` | ac4405de | 2026-11-10T02:05:19+09:00 | 4 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/wiki/plasma_waves/ion_acoustic` | — |

## 参考文献

- B. D. Fried and S. D. Conte, *The Plasma Dispersion Function* (Academic Press, 1961).
- T. H. Stix, *Waves in Plasmas* (AIP, 1992).
- I. B. Bernstein, "Waves in a plasma in a magnetic field", Phys. Rev. 109, 10 (1958).

---
*この記事の数値・図・動画はコミット `a80002056` の解析コードで 2026-11-10 に生成しました。*

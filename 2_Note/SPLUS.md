# A5.3　為什麼提高名義慣量會產生相位超前？

在 A5.2 中，我們已經證明，提高名義慣量 `Jn`，可以加快外部擾動的抵消速度，但也會降低馬達對基礎力矩命令的低頻響應。

除此之外，還有一個非常值得利用的特性。

**即使沒有額外設計相位超前補償器（Phase Lead Compensator），單純提高 ServoPLUS 的名義慣量，就能使馬達的命令響應產生相位超前。**

這個特性，有機會改善原本控制迴路的穩定裕度。

但為什麼讓馬達表現得比較重，反而能夠產生相位超前？

我們先從實際的力矩變化開始理解。

## 一、相位超前是如何產生的？

沿用 A5.2 的系統參數，這次將基礎力矩命令從階躍訊號改為正弦波。

| 參數 | 設定值 |
|---|---:|
| 實際慣量 `J` | 0.010 kg·m² |
| 名義慣量 `Jn` | 0.015 kg·m² |
| 慣量比 `Jn/J` | 1.5 |
| DOB 觀測頻寬 | 150 Hz |
| 基礎力矩命令振幅 | 1 N·m |
| 正弦波頻率 | 150 Hz |
| 外部擾動 | 0 N·m |

先假設電流迴路能立即追隨命令，且沒有額外的濾波器、延遲與飽和。

### 1. 先觀察力矩波形

以下互動圖可以調整名義慣量與正弦命令頻率。建議先維持預設值，觀察上方力矩波形在 `0 ms` 附近的變化。

請特別注意三條曲線：

- **灰色虛線：** 控制器原本輸出的基礎力矩命令。
- **橘色點線：** ServoPLUS 估測出的擾動力矩。
- **藍色實線：** 扣除擾動補償後，實際送給馬達的總力矩命令。

我們已經知道，當 `Jn > J` 時，ServoPLUS 會產生抵抗加速度變化的補償力矩。

但是，擾動觀測器需要時間才能建立估測值。

因此，當基礎力矩命令持續變化時，**估測出的擾動力矩會落後於基礎力矩命令。**

### 2. 為什麼補償訊號落後，最後反而產生超前？

觀察圖中 `0 ms` 的位置。

此時基礎力矩命令剛好由負轉正，瞬間數值為零。

但是，因為擾動估測器的反應需要時間，估測力矩仍然保留著前一段負向運動所產生的負值。

此時：

- 基礎力矩命令：`0 N·m`
- 擾動估測力矩：`−0.154 N·m`

ServoPLUS 的補償方式為：

$$
u_{\mathrm{total}}
=
u_{\mathrm{base}}-d_{\mathrm{raw}}
$$

代入數值：

$$
\begin{aligned}
u_{\mathrm{total}}
&=0-(-0.154)\\
&=+0.154\ \mathrm{N\cdot m}
\end{aligned}
$$

也就是說，當原本的基礎力矩命令才剛準備往正方向施加力矩時，馬達實際上已經收到正向的力矩了。

因此，馬達總力矩比原本的基礎力矩更早通過零點。

在這個例子中，提前了約 `209.4 µs`。

換算為相位：

$$
\begin{aligned}
\phi
&=360^\circ f\Delta t\\
&=360^\circ\times150\times209.4\times10^{-6}\\
&\approx11.31^\circ
\end{aligned}
$$

**這就是 ServoPLUS 產生相位超前的物理本質：從原始命令中，扣除一個具有相位落後的估測訊號。**

ServoPLUS 並沒有預測未來的命令，而是利用已經累積的擾動估測值，改變目前施加在馬達上的力矩。

## 二、從轉移函數證明相位超前

回到 [A5.2 的式（16）](<D:/1_Data/43_jackieLLM-competitor-agent/wiki/exports/acs-servoboost-design-notes/acs-servoboost-design-notes.html#sp-source-a5-2-6>)。

基礎力矩命令到馬達加速度的轉移函數為：

$$
G_{\mathrm{cmd}}(s)
=
\frac{1}{J}
\frac{s+\omega_{\mathrm{DOB}}}
{s+\frac{J_n}{J}\omega_{\mathrm{DOB}}}
\tag{20}
$$

為了方便比較，先定義：

$$
\begin{aligned}
\alpha&=\frac{J_n}{J}\\
\omega_{\mathrm{dist}}&=\alpha\omega_{\mathrm{DOB}}
\end{aligned}
$$

其中：

- `α`：名義慣量與實際慣量的比值。
- `ω_DOB`：設定的觀測角頻率。
- `ω_dist`：實際擾動抑制角頻率。

當沒有 ServoPLUS 時，原本的剛體模型為：

$$
G_{\mathrm{original}}(s)=\frac{1}{J}
$$

因此，將開啟 ServoPLUS 後的響應除以原本的響應，就能單獨觀察 ServoPLUS 對增益與相位產生的影響：

$$
\begin{aligned}
R(s)
&=\frac{G_{\mathrm{cmd}}(s)}
{G_{\mathrm{original}}(s)}\\
&=\frac{
\displaystyle\frac{1}{J}
\frac{s+\omega_{\mathrm{DOB}}}{s+\omega_{\mathrm{dist}}}
}{
\displaystyle\frac{1}{J}
}\\
&=\boxed{\frac{s+\omega_{\mathrm{DOB}}}
{s+\omega_{\mathrm{dist}}}}
\end{aligned}
\tag{21}
$$

這就是互動波德圖（Bode Plot）所呈現的轉移函數。

### 1. ServoPLUS 產生了一個零點與一個極點

由式（21）可以直接得到：

$$
\begin{aligned}
s_{\mathrm{zero}}&=-\omega_{\mathrm{DOB}}\\
s_{\mathrm{pole}}&=-\omega_{\mathrm{dist}}
\end{aligned}
$$

代入目前的設定：

$$
\begin{aligned}
f_{\mathrm{zero}}&=150\ \mathrm{Hz}\\
f_{\mathrm{pole}}&=1.5\times150\\
&=225\ \mathrm{Hz}
\end{aligned}
$$

零點與極點分別對頻率響應產生以下影響：

| 特性 | 零點 | 極點 |
|---|---|---|
| 增益斜率變化 | +20 dB/dec | −20 dB/dec |
| 相位變化 | 趨近 +90° | 趨近 −90° |
| 本例轉折頻率 | 150 Hz | 225 Hz |

由於零點的轉折頻率低於極點，隨著頻率提高，零點所提供的正相位會先大於極點所造成的負相位。

兩者相加後，就會產生相位超前。

### 2. 數學上如何證明？

將 `s = jω` 代入式（21）：

$$
R(j\omega)
=
\frac{\omega_{\mathrm{DOB}}+j\omega}
{\omega_{\mathrm{dist}}+j\omega}
$$

複數相除時，兩者的相位角相減，因此：

$$
\boxed{
\phi(\omega)
=
\tan^{-1}\left(\frac{\omega}{\omega_{\mathrm{DOB}}}\right)
-
\tan^{-1}\left(\frac{\omega}{\omega_{\mathrm{dist}}}\right)
}
\tag{22}
$$

當 `Jn > J` 時：

$$
\omega_{\mathrm{dist}}>\omega_{\mathrm{DOB}}
$$

因此，對於任何有限的正頻率：

$$
\frac{\omega}{\omega_{\mathrm{DOB}}}
>
\frac{\omega}{\omega_{\mathrm{dist}}}
$$

由於反正切函數在這個範圍內單調遞增，所以：

$$
\tan^{-1}\left(\frac{\omega}{\omega_{\mathrm{DOB}}}\right)
>
\tan^{-1}\left(\frac{\omega}{\omega_{\mathrm{dist}}}\right)
$$

兩者相減後：

$$
\boxed{\phi(\omega)>0}
$$

這就證明了，在目前的理想模型下，提高名義慣量確實能夠產生相位超前。

以 150 Hz 為例：

$$
\begin{aligned}
\phi
&=\tan^{-1}\left(\frac{150}{150}\right)
-\tan^{-1}\left(\frac{150}{225}\right)\\
&=45^\circ-33.69^\circ\\
&=\boxed{11.31^\circ}
\end{aligned}
$$

這個結果與前面從時域波形計算出的相位差完全相同。

## 三、為什麼相位超前的同時，增益會下降？

從式（21）計算轉移函數的幅值。

複數相除時，兩者的幅值相除：

$$
\begin{aligned}
|R(j\omega)|
&=\frac{|\omega_{\mathrm{DOB}}+j\omega|}
{|\omega_{\mathrm{dist}}+j\omega|}\\
&=\boxed{
\frac{\sqrt{\omega_{\mathrm{DOB}}^2+\omega^2}}
{\sqrt{\omega_{\mathrm{dist}}^2+\omega^2}}
}
\end{aligned}
\tag{23}
$$

由於 `Jn > J`，分母永遠大於分子，因此在有限頻率下：

$$
|R(j\omega)|<1
$$

但是，增益下降的程度會隨著頻率而改變。

**低頻時**

ServoPLUS 有足夠的時間建立補償力矩，馬達表現得像具有名義慣量：

$$
\begin{aligned}
|R(0)|
&=\frac{\omega_{\mathrm{DOB}}}
{\omega_{\mathrm{dist}}}\\
&=\frac{J}{J_n}\\
&=\frac{1}{1.5}=0.6667
\end{aligned}
$$

換算為分貝：

$$
20\log_{10}(0.6667)\approx-3.52\ \mathrm{dB}
$$

**高頻時**

命令變化太快，ServoPLUS 來不及建立補償力矩：

$$
\lim_{\omega\to\infty}|R(j\omega)|=1
$$

因此，增益逐漸恢復至原本的 0 dB。

**這就是前面提到的「降低低頻增益，逐漸恢復高頻增益，並在過渡頻帶產生相位超前」的意思。**

回到互動圖，將慣量比維持在 `1.5`，依序切換不同命令頻率，就可以觀察到這個過程。

## 四、最大相位超前出現在哪個頻率？

對工程設計而言，我們除了需要知道能產生相位超前，還需要知道：

- 最大可以取得多少相位超前？
- 最大相位超前出現在哪個頻率？
- 能否將它安排在控制迴路需要的頻率附近？

從式（22）開始：

$$
\phi(\omega)
=
\tan^{-1}\left(\frac{\omega}{\omega_{\mathrm{DOB}}}\right)
-
\tan^{-1}\left(\frac{\omega}{\omega_{\mathrm{dist}}}\right)
$$

將相位對頻率微分，找出相位不再增加、即將開始下降的位置。

利用反正切函數的微分公式：

$$
\frac{d}{d\omega}
\tan^{-1}\left(\frac{\omega}{\omega_{\mathrm{DOB}}}\right)
=
\frac{\omega_{\mathrm{DOB}}}
{\omega_{\mathrm{DOB}}^2+\omega^2}
$$

因此：

$$
\frac{d\phi}{d\omega}
=
\frac{\omega_{\mathrm{DOB}}}
{\omega_{\mathrm{DOB}}^2+\omega^2}
-
\frac{\omega_{\mathrm{dist}}}
{\omega_{\mathrm{dist}}^2+\omega^2}
$$

令微分結果等於零：

$$
\frac{\omega_{\mathrm{DOB}}}
{\omega_{\mathrm{DOB}}^2+\omega^2}
=
\frac{\omega_{\mathrm{dist}}}
{\omega_{\mathrm{dist}}^2+\omega^2}
$$

交叉相乘並整理：

$$
\begin{aligned}
\omega_{\mathrm{DOB}}
(\omega_{\mathrm{dist}}^2+\omega^2)
&=
\omega_{\mathrm{dist}}
(\omega_{\mathrm{DOB}}^2+\omega^2)\\
\omega_{\mathrm{DOB}}\omega_{\mathrm{dist}}^2
-\omega_{\mathrm{dist}}\omega_{\mathrm{DOB}}^2
&=
(\omega_{\mathrm{dist}}-\omega_{\mathrm{DOB}})\omega^2\\
\omega_{\mathrm{DOB}}\omega_{\mathrm{dist}}
(\omega_{\mathrm{dist}}-\omega_{\mathrm{DOB}})
&=
(\omega_{\mathrm{dist}}-\omega_{\mathrm{DOB}})\omega^2
\end{aligned}
$$

當 `Jn > J` 時，兩個角頻率不同，可以消去共同項：

$$
\omega^2
=
\omega_{\mathrm{DOB}}\omega_{\mathrm{dist}}
$$

在此頻率之前，相位微分為正；之後為負，因此這裡就是最大值。

$$
\boxed{
f_{\mathrm{peak}}
=
\sqrt{f_{\mathrm{DOB}}f_{\mathrm{dist}}}
=
f_{\mathrm{DOB}}\sqrt{\frac{J_n}{J}}
}
\tag{24}
$$

代入目前的參數：

$$
\begin{aligned}
f_{\mathrm{peak}}
&=150\sqrt{1.5}\\
&=\boxed{183.71\ \mathrm{Hz}}
\end{aligned}
$$

最大相位超前出現在零點與極點的幾何平均頻率。

### 最大相位超前量

將式（24）代回式（22）：

$$
\begin{aligned}
\phi_{\mathrm{max}}
&=\tan^{-1}(\sqrt{\alpha})
-\tan^{-1}\left(\frac{1}{\sqrt{\alpha}}\right)
\end{aligned}
$$

利用兩角差的正弦公式：

$$
\begin{aligned}
\sin\phi_{\mathrm{max}}
&=
\frac{\sqrt{\alpha}}{\sqrt{1+\alpha}}
\frac{\sqrt{\alpha}}{\sqrt{1+\alpha}}
-
\frac{1}{\sqrt{1+\alpha}}
\frac{1}{\sqrt{1+\alpha}}\\
&=\frac{\alpha-1}{\alpha+1}
\end{aligned}
$$

因此：

$$
\boxed{
\phi_{\mathrm{max}}
=
\sin^{-1}\left(\frac{\alpha-1}{\alpha+1}\right)
}
\tag{25}
$$

代入慣量比 `1.5`：

$$
\begin{aligned}
\phi_{\mathrm{max}}
&=\sin^{-1}\left(\frac{1.5-1}{1.5+1}\right)\\
&=\sin^{-1}(0.2)\\
&=\boxed{11.54^\circ}
\end{aligned}
$$

這裡得到一個非常重要的設計結論：

**名義慣量比決定最大相位超前量，而觀測頻寬可以調整這個相位超前出現的位置。**

不過，改變慣量比也會同時移動最大相位超前的頻率，因此兩個參數仍然需要配合設計。

## 五、ServoPLUS 如何利用這個特性？

假設目前速度迴路的增益交越頻率為 200 Hz，且希望在這個頻率附近增加約 10° 的相位。

那麼，我們可以反過來設計 ServoPLUS 的參數。

### 第一步：決定名義慣量比

由式（25）反推：

$$
\begin{aligned}
\sin\phi_{\mathrm{max}}
&=\frac{\alpha-1}{\alpha+1}\\
\alpha\sin\phi_{\mathrm{max}}+\sin\phi_{\mathrm{max}}
&=\alpha-1\\
\alpha(1-\sin\phi_{\mathrm{max}})
&=1+\sin\phi_{\mathrm{max}}
\end{aligned}
$$

因此：

$$
\boxed{
\frac{J_n}{J}
=
\frac{1+\sin\phi_{\mathrm{max}}}
{1-\sin\phi_{\mathrm{max}}}
}
\tag{26}
$$

代入希望取得的 10°：

$$
\alpha
=
\frac{1+\sin10^\circ}
{1-\sin10^\circ}
\approx1.42
$$

### 第二步：決定觀測頻寬

希望最大相位超前出現在 200 Hz，由式（24）反推：

$$
\begin{aligned}
f_{\mathrm{DOB}}
&=\frac{f_{\mathrm{peak}}}{\sqrt{\alpha}}\\
&=\frac{200}{\sqrt{1.42}}\\
&\approx168\ \mathrm{Hz}
\end{aligned}
$$

因此，理想模型下的初始設計為：

- 名義慣量：`Jn ≈ 1.42 J`
- DOB 觀測頻寬：`168 Hz`
- 最大相位超前：約 `10°`
- 最大相位超前頻率：約 `200 Hz`

### 第三步：確認需要付出的增益代價

將最大相位超前頻率代入式（23）：

$$
\begin{aligned}
|R(j\omega_{\mathrm{peak}})|
&=
\sqrt{
\frac{\omega_{\mathrm{DOB}}^2+
\omega_{\mathrm{DOB}}\omega_{\mathrm{dist}}}
{\omega_{\mathrm{dist}}^2+
\omega_{\mathrm{DOB}}\omega_{\mathrm{dist}}}
}\\
&=\sqrt{
\frac{\omega_{\mathrm{DOB}}}
{\omega_{\mathrm{dist}}}
}\\
&=\boxed{\frac{1}{\sqrt{\alpha}}}
\end{aligned}
\tag{27}
$$

因此，在 200 Hz 附近：

$$
20\log_{10}\left(\frac{1}{\sqrt{1.42}}\right)
\approx-1.52\ \mathrm{dB}
$$

也就是說，我們雖然取得了約 10° 的相位超前，但同時也降低了約 1.52 dB 的迴路增益。

若希望維持原本的速度迴路交越頻率，在其他條件不變、速度控制器只有比例增益的情況下，理論上應將速度比例增益乘上：

$$
\boxed{
\sqrt{\alpha}\approx1.19
}
$$

請注意，這裡應乘上的是 `1.19`，而非直接乘上慣量比 `1.42`。

原因是我們希望補回的是 **200 Hz 交越頻率附近的增益，而非直流增益**。

## 六、本節核心結論

名義慣量的調整，使 ServoPLUS 同時具備擾動抑制與頻率響應整形的能力。

| 設計參數 | 主要影響 |
|---|---|
| 名義慣量比 `Jn/J` | 相位超前量、命令增益、擾動抑制頻寬 |
| 觀測頻寬 `f_DOB` | 相位超前出現的頻率、擾動抑制頻寬 |
| 速度比例增益 `Kv` | 控制迴路增益與交越頻率 |

然而，**取得相位超前，不代表一定能取得相同數值的相位裕度改善。**

因為實際機台還存在電流迴路、數位延遲、ServoPLUS 輸出濾波器與機械共振。這些因素都會改變上述頻率響應。

尤其是我們目前實機遇到的 **200～500 Hz 多個機械共振點**，正好可能落在希望利用相位超前改善性能的頻帶內。

這也是下一節 A5.4 必須進一步分析的問題。

---

以上是我建議的 **A5.3 完整章稿**。

其中，我認為最值得保留的是第一節的時域解釋，以及第五節的反向設計算例。前者讓我們理解相位超前從哪裡來，後者讓這項數學特性真正具備工程設計的用途。

目前先不回寫，等你確認內容與理解程度。
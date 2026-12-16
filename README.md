# 哪些信息值得保留？

[Zenodo · 10.5281/zenodo.25304877](https://doi.org/10.5281/zenodo.25304877) · [Kaizhe Zhang on ORCID](https://orcid.org/0009-0007-5676-122X) · [Mingkang Zhao on ORCID](https://orcid.org/0009-0003-4485-8092)

张楷哲、赵明康　｜　数学与天体物理研究札记　｜　公开版

一项观测足够回答眼前的问题，以后有人换个问法，原来的记录还够用吗？这组短文从三个角度讨论这一问题。每篇都有独立的假设、结论和证明。

想先了解历史问题，可读 01 和 02。要看与第四篇紧密相关却有不同前提的例子，可先读 07、34、41 和 45。想了解真实仪器怎样改变研究设计，可从 42 的排期问题入手，随后看 43 的多重选择问题。

[中文导读](Reader.pdf) 前三张索引按主题导航。每页右上的“英文稿与证明”指向GitHub 上的相应稿件。离线阅读请用下表。中英文题名分别链接到中文提要和完整英文稿。

每篇有独立的 main.tex。用 Tectonic 编译，或进入对应目录运行两次 pdflatex main.tex。交付的 PDF 由同版 Tectonic 复编校对，其他引擎的换行和页数可能有细微差别。中文导读使用 XeLaTeX 或 Tectonic，需要等线、楷体、Georgia 和 Arial，源码也提供替代字体。换字库时请重新核对分页和链接。

01 和 02 的独立 Lean 证据另存。其余札记附书面证明。整套共 45 篇，英文稿共 347 页。

## 记录与信息

| 编号 | 中文提要 | 英文短文及证明 | 页数 | 源稿 |
|---|---|---|---:|---|
| 01 | [每个对比量都近似正态，整份光子记录也能换成高斯数据吗？](papers/01-LeCam1985/Reading.zh.md) | [A bounded counterexample to Le Cam's conjecture on strong Gaussian approximation](papers/01-LeCam1985/Note.pdf) | 6 | [TeX](papers/01-LeCam1985/main.tex) |
| 02 | [光源突然熄灭，怎样选出最好的公共拟合模板？](papers/02-Wiener2002/Reading.zh.md) | [Exact integral bounds for the real Wiener spiral](papers/02-Wiener2002/Note.pdf) | 7 | [TeX](papers/02-Wiener2002/main.tex) |
| 07 | [长期错误率下降得一样快，当次观测仍有差别吗？](papers/07-PoolingCosts/Reading.zh.md) | [When pooling Poisson counts preserves the error exponent but costs detection power](papers/07-PoolingCosts/Note.pdf) | 7 | [TeX](papers/07-PoolingCosts/main.tex) |
| 08 | [每个光子只发一位，探测器还要记住多少信息？](papers/08-MemoryExponents/Reading.zh.md) | [How much private memory preserves the Chernoff exponent with one message per observation?](papers/08-MemoryExponents/Note.pdf) | 7 | [TeX](papers/08-MemoryExponents/main.tex) |
| 09 | [只存整数计数，会错过多少信号？](papers/09-OmittedLikelihood/Reading.zh.md) | [What a detection threshold reveals about an omitted likelihood correction](papers/09-OmittedLikelihood/Note.pdf) | 7 | [TeX](papers/09-OmittedLikelihood/main.tex) |
| 10 | [只有两张汇总表，还能看出颜色和形状的关联吗？](papers/10-HistogramPairs/Reading.zh.md) | [Testing association from one pair of histograms](papers/10-HistogramPairs/Note.pdf) | 9 | [TeX](papers/10-HistogramPairs/main.tex) |
| 11 | [要保住九成微弱信号信息，一次读数要分几档？](papers/11-InformationDistillation/Reading.zh.md) | [One logarithm suffices for information distillation with a fixed input alphabet](papers/11-InformationDistillation/Note.pdf) | 6 | [TeX](papers/11-InformationDistillation/main.tex) |
| 15 | [逐枚压缩后，能否把光子计数补回来？](papers/15-PhotonLabels/Reading.zh.md) | [Reconstructing photon counts from compressed labels under a uniform Fisher information bound](papers/15-PhotonLabels/Note.pdf) | 9 | [TeX](papers/15-PhotonLabels/main.tex) |
| 22 | [只存余数，什么时候还和保留全记录一样有用？](papers/22-UniformRemainders/Reading.zh.md) | [When remainders preserve the power of a test for a uniform signal](papers/22-UniformRemainders/Note.pdf) | 9 | [TeX](papers/22-UniformRemainders/main.tex) |
| 25 | [一次判别成功，能说明探测器还能用来做别的测量吗？](papers/25-PoissonThinning/Reading.zh.md) | [One vertex of a Poisson power curve certifies exact thinning](papers/25-PoissonThinning/Note.pdf) | 9 | [TeX](papers/25-PoissonThinning/main.tex) |
| 26 | [极少出现的读数，为什么能占掉一半以上的编码位置？](papers/26-RareTails/Reading.zh.md) | [How many quantization centers can a rare tail absorb? An exact calculation for scalar Bregman loss](papers/26-RareTails/Note.pdf) | 7 | [TeX](papers/26-RareTails/main.tex) |
| 27 | [一次到达只能报一位，知道时间或记住上一枚有多大用？](papers/27-OneBitArrivals/Reading.zh.md) | [One bit per arrival when the final count is unknown](papers/27-OneBitArrivals/Note.pdf) | 11 | [TeX](papers/27-OneBitArrivals/main.tex) |
| 28 | [需要多少次观测，才能完整模拟另一台仪器？](papers/28-BinarySimulation/Reading.zh.md) | [Exact simulation of repeated binary experiments with bounded log likelihood ratios](papers/28-BinarySimulation/Note.pdf) | 10 | [TeX](papers/28-BinarySimulation/main.tex) |
| 37 | [第一次能模拟，何时才能次次都能模拟？](papers/37-PermanentSimulation/Reading.zh.md) | [When does exact simulation become permanent? Erased labels and a noisy sample of the same size](papers/37-PermanentSimulation/Note.pdf) | 10 | [TeX](papers/37-PermanentSimulation/main.tex) |
| 44 | [知道怎样反解光谱，为什么还原不了原始计数？](papers/44-Reconstruction/Reading.zh.md) | [Reconstructing Poisson counts from a compressed spectrum How many spectra fit within the noise of one report?](papers/44-Reconstruction/Note.pdf) | 7 | [TeX](papers/44-Reconstruction/main.tex) |

## 观测与决策

| 编号 | 中文提要 | 英文短文及证明 | 页数 | 源稿 |
|---|---|---|---:|---|
| 06 | [一次读数能给出平均值有限的振幅上限吗？](papers/06-UpperLimits/Reading.zh.md) | [When does a scale upper limit from one observation have a finite mean?](papers/06-UpperLimits/Note.pdf) | 7 | [TeX](papers/06-UpperLimits/main.tex) |
| 13 | [区分两条曲线，究竟要测几个位置？](papers/13-NonlinearSettings/Reading.zh.md) | [How many settings does a nonlinear discrimination experiment need?](papers/13-NonlinearSettings/Note.pdf) | 11 | [TeX](papers/13-NonlinearSettings/main.tex) |
| 19 | [两台仪器的相位都不准，还能知道信号群体怎样漂移吗？](papers/19-PhaseDrift/Reading.zh.md) | [Measuring a distribution of phase drifts with uncalibrated instruments](papers/19-PhaseDrift/Note.pdf) | 8 | [TeX](papers/19-PhaseDrift/main.tex) |
| 23 | [一次故障能改多列，为什么还要保留行号？](papers/23-RowLabels/Reading.zh.md) | [Why keep the row labels when one fault can affect several channels?](papers/23-RowLabels/Note.pdf) | 10 | [TeX](papers/23-RowLabels/main.tex) |
| 24 | [样本被改写后，为什么删掉两端还要保留中间档？](papers/24-SampleReplacement/Reading.zh.md) | [Optimal testing after sample replacements Why trim both tails, and when do ties matter?](papers/24-SampleReplacement/Note.pdf) | 8 | [TeX](papers/24-SampleReplacement/main.tex) |
| 30 | [筛掉挤在一起的脉冲后，能留下多少有效事件？](papers/30-IsolatedPulses/Reading.zh.md) | [When do isolated pulses obey Poisson upper bounds? A variance criterion and a sharp rate threshold](papers/30-IsolatedPulses/Note.pdf) | 7 | [TeX](papers/30-IsolatedPulses/main.tex) |
| 31 | [自适应观测中，哪些信息权重可信？](papers/31-AdaptiveWeights/Reading.zh.md) | [Which Information Weights Survive Adaptive Reporting?](papers/31-AdaptiveWeights/Note.pdf) | 6 | [TeX](papers/31-AdaptiveWeights/main.tex) |
| 33 | [总计数率和似然比的几个统计量，能告诉我们该观测多久吗？](papers/33-MatchedCumulants/Reading.zh.md) | [How much exposure do matched likelihood cumulants predict? A pair of Poisson experiments with different detection limits](papers/33-MatchedCumulants/Note.pdf) | 8 | [TeX](papers/33-MatchedCumulants/main.tex) |
| 34 | [一枚光子只报一位，观测到一半换个问题有多大用？](papers/34-SwitchOrDraw/Reading.zh.md) | [One Switch or One Public Draw? A Three-Channel Test with One Bit per Photon](papers/34-SwitchOrDraw/Note.pdf) | 9 | [TeX](papers/34-SwitchOrDraw/main.tex) |
| 39 | [做完一次检验，平均要收集多少个光子？](papers/39-SequentialPhotons/Reading.zh.md) | [How many photons must a sequential test collect? A bounded excess over the information lower bound for two convex classes of mark distributions](papers/39-SequentialPhotons/Note.pdf) | 13 | [TeX](papers/39-SequentialPhotons/main.tex) |
| 40 | [四个候选光谱只能保留三个，合并计数会多漏掉多少真答案？](papers/40-PoissonLists/Reading.zh.md) | [The geometry of missed labels in Poisson list testing](papers/40-PoissonLists/Note.pdf) | 8 | [TeX](papers/40-PoissonLists/main.tex) |
| 41 | [只读一个光子总数，多备一种滤光设置能省多少曝光？](papers/41-FilterSettings/Reading.zh.md) | [How one more filter setting saves a logarithmic factor in exposure A two-band Poisson test with one public draw and one count](papers/41-FilterSettings/Note.pdf) | 9 | [TeX](papers/41-FilterSettings/main.tex) |
| 42 | [两台引力波探测器怎样分配观测时刻？](papers/42-DetectorSchedule/Reading.zh.md) | [When should two gravitational-wave detectors observe? Protecting the weakest response with eight site visits](papers/42-DetectorSchedule/Note.pdf) | 6 | [TeX](papers/42-DetectorSchedule/main.tex) |
| 43 | [四个读数里挑最小的一个，要付出多大代价？](papers/43-QuietFilters/Reading.zh.md) | [Selecting the quietest of nearly identical filters under a common background](papers/43-QuietFilters/Note.pdf) | 7 | [TeX](papers/43-QuietFilters/main.tex) |
| 45 | [为什么只看余数会漏掉一种判断信号的办法？](papers/45-QuotientTests/Reading.zh.md) | [Why the quotient matters when testing by remainders One Poisson sum at unknown brightness](papers/45-QuotientTests/Note.pdf) | 9 | [TeX](papers/45-QuotientTests/main.tex) |

## 结构与边界

| 编号 | 中文提要 | 英文短文及证明 | 页数 | 源稿 |
|---|---|---|---:|---|
| 03 | [三份参考分布能逼近多少种一维分布？](papers/03-SignedWidths/Reading.zh.md) | [Signed Wasserstein widths on the line vanish in dimension two](papers/03-SignedWidths/Note.pdf) | 7 | [TeX](papers/03-SignedWidths/main.tex) |
| 04 | [平滑测量能把两组谱线的差异压低到什么程度？](papers/04-RioInequality/Reading.zh.md) | [Sharp constants and support thresholds in Rio's inequality on the line](papers/04-RioInequality/Note.pdf) | 7 | [TeX](papers/04-RioInequality/main.tex) |
| 05 | [各方向被选中的平均权重相同，两次事件多常用到同一组模式？](papers/05-SubspaceCollisions/Reading.zh.md) | [How often can two events use the same subspace? A sharp bound under isotropic mean power](papers/05-SubspaceCollisions/Note.pdf) | 7 | [TeX](papers/05-SubspaceCollisions/main.tex) |
| 12 | [按总分余数筛选，两批记录最少要差几条？](papers/12-ModularFilters/Reading.zh.md) | [How many records can a modular filter change?](papers/12-ModularFilters/Note.pdf) | 6 | [TeX](papers/12-ModularFilters/main.tex) |
| 14 | [只有三种读数，怎样给平均值的波动定一个可靠的界？](papers/14-ThreePointBounds/Reading.zh.md) | [The optimal sub-Gaussian bound for three equally spaced outcomes](papers/14-ThreePointBounds/Note.pdf) | 6 | [TeX](papers/14-ThreePointBounds/main.tex) |
| 16 | [看完读数再挑一组，怎样才算容易抵消？](papers/16-MatroidQuantiles/Reading.zh.md) | [A matroid criterion for the smallest possible quantile of a selected sum](papers/16-MatroidQuantiles/Note.pdf) | 5 | [TeX](papers/16-MatroidQuantiles/main.tex) |
| 17 | [端点有质量时，指数界会把小概率高估多少？](papers/17-EndpointAtoms/Reading.zh.md) | [A reverse Chernoff bound for sums with atoms at their upper endpoints](papers/17-EndpointAtoms/Note.pdf) | 6 | [TeX](papers/17-EndpointAtoms/main.tex) |
| 18 | [没有信号，还是信号恰好抵消了？](papers/18-BurstCancellation/Reading.zh.md) | [How often can independent bursts cancel? Sharp point probabilities for infinitely divisible vectors](papers/18-BurstCancellation/Note.pdf) | 6 | [TeX](papers/18-BurstCancellation/main.tex) |
| 20 | [只知道单个光源的亮度范围，能推断总亮度有多复杂吗？](papers/20-RepeatedSums/Reading.zh.md) | [Four dimensions of a compact set and its repeated sum](papers/20-RepeatedSums/Note.pdf) | 6 | [TeX](papers/20-RepeatedSums/main.tex) |
| 21 | [一个小集合，能放下多少种图样？](papers/21-FinitePatterns/Reading.zh.md) | [How small can a compact set containing every finite pattern be? Sharp packing and Hausdorff dimensions for a fixed number of points](papers/21-FinitePatterns/Note.pdf) | 7 | [TeX](papers/21-FinitePatterns/main.tex) |
| 29 | [高斯展宽后，谱线移动到多远，熵的弯曲方向才可能改变？](papers/29-EntropyCurvature/Reading.zh.md) | [A sharp diameter threshold for entropy curvature under Gaussian broadening](papers/29-EntropyCurvature/Note.pdf) | 7 | [TeX](papers/29-EntropyCurvature/main.tex) |
| 32 | [把一条衰减曲线拟合到指定精度，需要几次多项式？](papers/32-ExponentialDecay/Reading.zh.md) | [The degree needed to approximate exponential decay on a long interval](papers/32-ExponentialDecay/Note.pdf) | 7 | [TeX](papers/32-ExponentialDecay/main.tex) |
| 35 | [仅凭平面上的二次矩，能把一个点的亮度上限算准吗？](papers/35-PlanarMoments/Reading.zh.md) | [Four contacts and sharp bounds on point masses from planar moments](papers/35-PlanarMoments/Note.pdf) | 8 | [TeX](papers/35-PlanarMoments/main.tex) |
| 36 | [仪器读数有一点误差，最多还能容下多强的一条谱线？](papers/36-SpectralLineMass/Reading.zh.md) | [How much of a spectral line can fit the data? Power laws for a fixed instrument at small measurement error](papers/36-SpectralLineMass/Note.pdf) | 8 | [TeX](papers/36-SpectralLineMass/main.tex) |
| 38 | [在观测记录开始之前，至少已有多少双星并合？](papers/38-MergerHistory/Reading.zh.md) | [How many mergers must have occurred before the record began? Sharp bounds from several limits on long delays](papers/38-MergerHistory/Note.pdf) | 7 | [TeX](papers/38-MergerHistory/main.tex) |


## Authors and materials

Kaizhe Zhang ([ORCID](https://orcid.org/0009-0007-5676-122X)) and Mingkang Zhao ([ORCID](https://orcid.org/0009-0003-4485-8092))

Original material © 2026 Kaizhe Zhang and Mingkang Zhao, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Third-party materials, software, templates and data retain their original terms.

[Collection](Notes-Collection.zip) · [Lean verification and replay receipt for notes 01 and 02](Notes-Historical-Lean.zip) · [Spectral decision preprint](https://github.com/xarryzero/photon-sums-preprint)

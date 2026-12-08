# CS441 Exam 3 · L2–25 概念与描述精读

> 用法：考试多是"下面哪个说法正确/哪些描述成立"。每讲按 slides 原话整理**可以直接判断对错的陈述**，★ = 课上特别强调或做过课堂题的点。
> 每讲末尾的 **易错** 是常见的错误选项写法。

---

## L2 · KNN Classification / Working with Data

**数据与信息**
- ★ **Data** 是存储的数字；**Information** 是数据的**预测能力**。
- ★ **处理数据永远不会增加信息**，但可以让信息**更容易获取**（去噪、找关键点、去背景噪声 → 重新组织或去掉干扰信息）。
- 数字本身没有含义；含义来自数字**怎么产生**以及**彼此之间的关系**（可以在单个数字里，更常见的是在一组数字的模式里）。
- ★ 如果原始数字**可以恢复**，那么换一种表示**不改变信息量**（加/乘常数、换 16/32 位、压缩、换文件格式、矩阵 ↔ 向量）。所有数据都可以存成 1D 向量。
- 有时变换能让**简单比较更有效**：把数字图像居中缩放、对特征做标准化（减均值除标准差）、选择/组合特征。
- 图像 = 3D 矩阵（行、列、颜色）；矩阵形式便于**局部模式分析**，向量形式便于**线性投影或计算相似度**。
- 文本 → 整数序列：按字符（字节）、按整词、按**子词**。
- 类别值：整数或 **one-hot**。

**ML 基本原理**
- ★ **相似的输入产生相似的输出**；难点是如何把输入表示成**能反映相似性**的向量 + 选择距离度量。
- **i.i.d.**：训练和测试样本来自**同一分布**且**相互独立**。
- 任务：**classification**（预测类别）、**regression**（预测连续值）、**structured prediction**（预测一组相关的值，如人体姿态）。
- ★ **Training** 拟合参数；**Validation** 选模型和**超参数**（需要手动设定的参数）；**Test** 评估最终模型，**在所有参数确定之后**才用。

**KNN**
- 没有训练（只是存储/建索引）；准确率取决于**特征质量**和**数据量**。
- ★ K 越大 → 决策边界**越平滑**、对异常点越不敏感。
- 优点：简单、很强的 baseline；**每类只有一个样本也能用**；数据越多越好；**可以立即学会新类别**。
- ★ 无限数据时，1-NN 的错误率**最多是 Bayes optimal error 的 2 倍**。
- 朴素实现慢，但有快速检索方法。
- 假设：根据距离度量，**可能假设所有维度同样重要**。
- 何时用：每类样本少、类别多；特征大致同等重要；训练数据**经常变化**；分类或回归、离散或连续特征都可以；**和特征学习结合时最强**。
- 何时不用：每类样本很多（特征学习 + 线性分类器可能更好）；存储有限；计算有限（线性模型更快）。
- DeepFace：深度网络提特征 + **最近邻**识别身份。

**评估**
- Error = 预测错误的比例；accuracy = 1 − error。
- **Confusion matrix**：对每个真实标签，各预测标签的数量/比例，即 P(predicted | true)。
- ★ 性能是**估计值**：增加**测试**样本 → 期望测试误差**不变**，但估计的**方差变小**；增加**训练**样本 → 期望测试误差**降低**。

**易错**：「数据预处理可以增加信息」✗；「KNN 训练很慢」✗（是**预测**慢）；「增加测试集大小会降低测试误差」✗。

---

## L3 · KNN Regression and Generalization

- 学习本质上取决于：**样本的表示** + **相似度函数**。
- **距离/相似度**
  - L2（欧氏）：★ 比 L1 **更受差别最大的那个坐标影响**（例：d₂((0,100),(5,0)) ≈ 100.1，d₁ = 105）。
  - L1（city-block）。
  - Dot product：一个向量在另一个方向上走多远；**Cosine**：两个方向有多相似。
  - ★ **向量是单位长度时，cosine 和 L2 等价**：‖x−y‖² = 2(1 − cos)。
- **KNN regression**：取 K 个最近邻目标值的**平均**（分类取最常见标签）。
- **回归指标**：RMSE、MAE 是**有单位**的；★ **R² 无单位**，表示**被解释的方差比例** = 1 − 未解释方差/总方差。
- 温度预测：把温度改成**相对于目标城市前一天的差值** → 暖天的样本也能匹配冷天的样本（只看变化）。
- 用**验证集**选 K。小 K 可能**过拟合**，大 K 可能拟合不了真实趋势。
- **Train error**、**test error**、★ **generalization error = test error − training error**（课程定义；有时也指 test error）。
- **测试误差的三个来源**
  - **Intrinsic / irreducible**：给定特征不可能零误差；**Bayes optimal error** = 已知真实 P(y|x) 时的误差
  - **Model bias**：模型能力有限，**即使有无限训练数据**也有误差
  - **Model variance**：有限数据下，不同采样会得到不同参数和预测
- ★ 更复杂的模型：**bias 更低**（更贴合训练集）、**variance 更高**（泛化误差更大）、**测试误差可能更高也可能更低**。

**易错**：「R² 和 RMSE 一样依赖单位」✗；「更复杂的模型测试误差一定更低」✗；「bias 可以通过增加数据消除」✗。

---

## L4 · Retrieval and Clustering

**检索**
- Brute force：算查询和每个点的距离。**FAISS** 用多线程、BLAS、SIMD、GPU 让暴力搜索也很快（作业里用）；也有近似方法。
- 近似搜索**更快但不保证**返回精确最近邻：**LSH**、**HNSW**（图）、**IVF**（基于聚类）。实践中要理解原理，但**用优化好的库**，不要自己写。
- **LSH 流程**：把每个点转成 bit 数组（所有点用同样的参数）→ 映射到 bucket（10 bit → 2¹⁰ 个 bucket）→ 查询时返回同一 bucket 的点（可翻转 bit 查附近 bucket）。
  - **Random projection LSH**：先**中心化**数据；生成 b 个随机向量 h；每个 bit = xᵀh > 0，即点在某个**过原点的超平面的哪一侧**。相似度变成 bit 距离。
  - 经验法则：**nbits ≈ 维度**。
- 对比：**Flat**（精确，recall = 1，小数据集）；**LSH**（适合**低维**或小数据集）；**HNSW**（质量好速度快但**内存大**）；**IVF**（可扩展，质量/速度/内存平衡好）。

**聚类**
- 为什么聚类：用一个**整数**代替向量（省空间、便于计数和估计概率）；发现趋势；基于分组做预测。
- **K-means**：随机选 K 个中心 → 每个点分配到最近中心（L2）→ 重新算均值 → 重复，直到分配不再变化。
  - 最小化：每个点到其中心的**平方距离之和**（两步分别最小化）。
  - ★ 缺点：**所有特征维度权重相同**；倾向于把数据分成**数量差不多**的簇；**不考虑局部结构**；**K 不好选**；点多簇多时慢。
  - 初始化：随机选点，或 **iterative furthest point**。
  - 评估：**RMSE 到簇中心**（压缩损失，K 越大越小）；**Purity** = 每个簇中最常见标签的数量之和 / N（例：labels {0,0,0,0,1,1,1,1}，ids {0,0,0,0,0,1,1,1} → **7/8**）。少量标签就能估计 purity。
- **Hierarchical K-means**：递归地分成 K 组。训练快（例子里 900,000× 加速）、查找快 O(log K · D) vs O(K · D)；缺点是分配可能没那么好（通常影响不大）。
- **Agglomerative clustering**：反复**合并**最相似的两个点/簇；可选不同的 **linkage**（最近点距离、簇平均）；在合并代价突然增大时决定簇数；★ 合适的 linkage 能反映数据的**连通结构（manifold）**。
- 应用：K-means → 量化（图像生成的 codebook）、搜索、可视化；hierarchical K-means → 快速搜索；agglomerative → 发现结构（图像分割）。

**易错**：「LSH 保证找到精确最近邻」✗；「K-means 能发现任意形状的簇」✗；「K-means 对特征尺度不敏感」✗。

---

## L5 · Dimensionality Reduction

- 目的：**压缩**（省存储、快检索）和**可视化**。好的降维可以定义为：能**重建原始数据** / 保留**判别特征** / 保留**邻域结构**。
- 线代：**Rotation** 保持点之间的距离和到原点的距离（正交、单位长度的基）；**Rank** = 线性无关的行/列数，≤ min(行, 列)；**Eigenvector**：Mv = λv；**SVD**：A = UΣVᵀ（U 是 AAᵀ 的特征向量，V 是 AᵀA 的特征向量，奇异值是特征值的平方根）。
- **PCA**
  - 找主要的**正交**变化方向：第一个基向量方差最大，第二个次之且与第一个正交……
  - 先**中心化**，再旋转坐标轴，然后**去掉方差最小的坐标**。
  - ★ 最大方差方向 = **协方差矩阵最大特征值对应的特征向量**；特征值 = 该方向上的方差（explained variance）。
  - ★ 前 r 个主成分是使**重建 MSE 最小**的近似基；看**特征值的衰减**选 r。
  - Eigenfaces：μ + Σ wₖuₖ 重建人脸。
  - ★ **保留方差（最小 MSE）不一定得到感知上好的重建**。
  - ★ 可能**不保留局部连通结构或判别信息**。
- **非线性 / manifold 方法**（更关心点之间的**关系**而不是重建每个点）
  - **MDS**：保留欧氏**两两距离**；经典情形有**闭式解**；距离可以任意定义（如用户问卷）；★ 缺点：**最受相距很远的点影响**。
  - **Non-metric MDS**：只保留距离的**排序**；慢。
  - **IsoMap**：MDS + **图上的最短路径距离**（geodesic，比如 5-NN 图）。
  - **t-SNE**：给每对点一个相似概率 p（高斯加权距离），在新坐标里定义 q，**用梯度下降最小化 KL(p‖q)**；★ 保留**近邻**相似度；高维时每个点到很多点距离都差不多，所以**常先做 PCA**。
  - **UMAP**：假设数据**均匀分布在局部连通的流形上**，保留局部结构；超参数：邻居数、目标维度、近点间的分离度、epoch 数；比 t-SNE **快**。

**易错**：「PCA 使用标签信息」✗；「PCA 保留局部邻域结构」✗；「t-SNE 图中簇之间的距离有意义」✗；「MDS 主要受近邻点影响」✗（是远点）。

---

## L6 · Linear Regression and Regularization

- **线性模型**：对 x 的加权和（可加常数）。线性分类器把特征投影到一个分数上，边界是分数 = 0 的地方。
- R² 接近 0 → 关系很弱；接近 1 → y 可以被 x 很好地线性预测。
- 训练：最小化平方误差 + 正则项；**闭式解** w = (XᵀX)⁻¹Xᵀy（**伪逆**）；预测多个值时每个用单独的 w。
- **L2**：★ **强烈惩罚大权重**；**L1**：对大小权重的惩罚力度一样（导数恒为 ±1）→ 可用于**特征选择**。
- ★ **为什么正则化**：把每个权重偏向 0 → 防止噪声特征影响过大；**引入 bias、降低 variance**（不同采样之间差别更小）；L1 下只有**最独立有用的**特征有权重。
- **Hyperparameters**：目标函数或模型设计的一部分，**训练数据无法拟合**（如 λ）。
- 选超参：对每个候选在训练集训练、在验证集评估 → 选最好的 →（可选）在 train+val 上重训 → 在测试集上评估。候选按**倍数**变化（×2、×5），先粗后细。
- 多个超参：**grid search**（>2 个参数时不可行）、**line search**（逐个优化，忽略参数间依赖）、★ **random search**（3 个以上参数时通常最好）。
- **Cross-validation**：k 折，轮流用一折做验证，取平均；★ 适合**训练数据有限**时；**LOOCV** 是 N 折。
- 有时需要先**变换变量**（看直方图）。
- ★ 线性回归**对 outlier 敏感**；robust 形式（M-estimation）；最小化绝对误差没有这个问题但更难优化。
- ★ **Linear regression vs KNN**：KNN 能拟合非线性；**只有线性回归能外推（extrapolate）**；线性回归更适合**解释关系**。
- 何时用：要外推、要可视化/量化相关关系、特征多；何时不用：关系非常非线性。

**易错**：「L2 会产生稀疏权重」✗；「正则化降低 bias」✗（是**增加** bias、降低 variance）；「KNN 能外推」✗。

---

## L7 · Linear Classifiers: Logistic Regression and SVM

- **线性可分**：一个超平面能把两类分开。★ **D 维时可以把 D+1 个点按任意标签分开**；维度越高，越多东西线性可分。
- 选哪条线：训练样本在正确一侧（低错误）且有**一定 margin**（高置信度）。
- **Logistic regression**
  - 用线性函数建模 **log odds ratio**：wᵀx + b ≈ log P(y=1|x)/P(y=−1|x)。★ 为什么建模 log odds 而不是概率：**取值范围无限**，**0 = 中性预测**。
  - P(y=1|x) = 1/(1+exp(−wᵀx)) = sigmoid；多类用 **softmax**（每类一个 w）。
  - Loss：最小化 **−Σ log P(yₙ|xₙ)**（假设样本条件独立；log 单调所以最大化 log 等价）。
  - ★ **L1 → 稀疏**（很多 0），可选特征。**什么时候正则化是必须的**：数据线性可分时（否则权重会无限增大）/ 特征比样本多时。
  - 何时用：**特征多**（有些无关或冗余）；需要**好的概率估计**。何时不用：特征**低维**（线性函数表达力不够）。
  - ★ 是**分类神经网络的最后一层**。
- **SVM**
  - ★ LR：最大化真实标签的期望似然，**每个样本都贡献 loss**；SVM：让所有样本**至少达到最低置信度**，决策只依赖**少量样本**。
  - **Margin** = 样本到决策边界的距离；**support vector** = 在 margin 上的样本。
  - 最小化 wᵀw 同时保持 margin ≥ 1（可分时，否则可以无限放大 w）。
  - 不可分时：‖w‖² + C·Σ **hinge loss** max(0, 1 − y(wᵀx+b))（margin < 1 才付 **slack** 惩罚）。
  - ★ **为什么泛化好**：margin 大 → 测试样本不容易落到错误一侧；**依赖很少的训练样本**（大部分点删掉不影响边界）→ 泛化误差上界 ≤ 支持向量所占比例。
  - **Representer theorem**：L2 正则的很多模型的最优权重可以写成训练样本的加权组合 → **线性 SVM 是一种以点积为相似度的加权最近邻**。（**不适用于 L1**）
  - **Primal**：每个**特征**一个参数；**Dual**：每个**训练样本**一个参数 α；★ α **稀疏**，只有 support vectors 的 α > 0。
  - **Kernel**：linear、polynomial (1+xᵀx')ᵈ、Gaussian/RBF；★ **σ 越小越像最近邻**。
  - 特点：统计学习理论基础强；**很多弱特征**时效果好；要调 C；kernel SVM 训练和预测慢；★ **特征学习不在 SVM 框架内**（对比树和神经网络）；Pegasos 解决了训练慢。
  - 应用：Dalal-Triggs 2005 行人检测（**HOG** 特征 + 线性 SVM，滑动窗口）。
- ★ 总结：几乎所有算法最后都是 **nearest neighbor、logistic regression 或 linear regression**；**主要挑战是特征学习**。非线性 SVM 曾经流行，现在**几乎完全被深度网络取代**。

**易错**：「SVM 中每个训练样本都影响决策边界」✗；「logistic regression 直接用线性函数建模概率」✗（建模的是 log odds）；「RBF 的 σ 越大越像最近邻」✗。

---

## L8 · Probability and Naïve Bayes

- 方法大类：nearest neighbor、linear models、**probabilistic models**、trees；★「**其他一切都是 representation learning**」。
- 概率 = 基于某些信息和假设的**期望/信念**。
- 规则：P(x,y) = P(x|y)P(y)；**Bayes rule** P(x|y) = P(y|x)P(x)/P(y)；**law of total probability** Σᵥ P(x=v) = 1；**marginalization** Σᵥ P(x=v, y) = P(y)。离散变量**计数**估计（例：8 天下了 3 天雨 → 3/8）。
- 独立 ⇔ P(A,B) = P(A)P(B) ⇔ P(A|B) = P(A)。
- ★ 完整建模很多变量（>3–4 个）之间的依赖**很难、需要大量数据** → Naïve Bayes 的动机（垃圾短信例子：完全一样的短信在训练集中概率为 0）。
- 预测：y* = argmax P(y|x) = argmax P(x|y)P(y)（P(x) 不影响 argmax）。
- ★ **Naïve Bayes 假设：给定标签 y，特征相互独立** → P(x|y) = Πᵢ P(xᵢ|y)。
- ★ 特征多时 P(x,y) 会变得极小（数值下溢）→ 用 **log**：argmax [log P(y) + Σ log P(xᵢ|y)]。
- **MLE**：选使数据似然最大的参数；**MAP**：同时考虑参数的**先验**。
  - 离散：计数初始化为 α（例 α=1，即 Laplace 平滑）。★ 作用：**避免某个特征因为数据不足得到 0 或极低概率**（"关键是不要有 0"），零概率会主导整体似然；有限数据下更稳定；**类似于正则化**；★ **数据越多，先验影响越小**。
  - 连续：假设 P(xᵢ|y) 是**高斯**（每类每特征算均值和方差）；先验 = 给方差加一个小 ε。
- 也可以用 NB 做回归：对 log P(x,y) 关于 y 求偏导 = 0；若 y − xᵢ 是高斯 → 预测是**以方差倒数为权重的均值加权平均**。
- "Semi-naïve Bayes" 检测器（2000–2005 最好的人脸/汽车检测器）：对**小组特征**建模概率。
- ★ **优点**：训练和推断快；连续/离散/混合特征都能用；**数据有限时过拟合风险小**。**缺点**：**不考虑特征之间的交互**；**置信度估计不好**。最适合离散变量、能被高斯拟合的变量，或配合 KDE。

**易错**：「Naïve Bayes 假设特征完全独立」✗（是**给定标签条件独立**）；「Naïve Bayes 给出很好的置信度」✗；「先验在数据多时影响更大」✗。

---

## L9 · EM Algorithm and Latent Variables

- 三个例子：**bad annotators**（哪些标注者可信）、**前景/背景分割**、**topic models**。
- ★ 共同点：有一个**未观测的潜在因素**（latent variable）；有给定该因素时数据的概率模型；但**不知道模型参数**。→ "missing data / latent variable problems"。
- 区分（企鹅身高例）：**known values**（输入，身高 h）、**model**（P(h|s) ~ N(μₛ, σₛ)）、**latent variable**（性别 s，用模型需要但未知）、**parameters**（先验、两个均值、两个标准差）、**target variable**（训练时给、测试时没有，如物种）。
- **MLE**：取 log、求偏导 = 0；高斯的 MLE 均值 = 样本均值，方差 = 与均值的平均平方差。
- **Probabilistic inference**：给定参数，用 Bayes rule + 全概率公式计算 P(z=m | x, θ)。
- ★ 简单解法（= EM）：初始化参数 → 计算每个隐变量的概率 → 用这些概率**加权**估计新参数 → 重复到收敛。
- EM 理论：要最大化 log Σ_z p(x,z|θ)（log of sums 难处理）→ 用 **Jensen 不等式**，最大化**下界**（sum of logs）。
  - **E-step**：在当前参数下计算隐变量的后验（期望）。
  - **M-step**：最大化 E-step 得到的期望对数似然，求新参数。
- ★ **性质**：每次迭代最大化似然的下界；**每一步数据似然都增加**；**收敛到局部最大值**（不保证全局）→ 像 K-means 一样可以多次随机初始化。
- 推导技巧：找求和/积分为 1 的项；用 **Lagrange multiplier** 处理约束。
- ★ **Hard EM**：E-step 直接取最可能的 z*；**K-means 是 hard EM 的例子**；更简单、推导不了 EM 时也能用，最后要硬预测时有时更好；但**概率分布参数通常没有 EM 准确**。
- 课堂判断题（L10 开头）：
  - EM 是存在缺失/不完整数据时做最大似然估计的方法 → **True**
  - EM 保证收敛到全局最大值 → **False**
  - E-step 计算参数的 MLE → **False**（那是 M-step）
  - 每次迭代后观测数据的似然都增加 → **True**

---

## L10 · Estimating Probabilities of Continuous Variables (PDF)

- 用途：分类时估计 p(x|y)；**异常检测**（p(x) 很小）；预测；建模依赖和互信息。离散变量只需计数，连续变量更难。
- ★ PDF 规则只有两条：∫p(x) = 1（**但 p(x) 可以大于 1**）；p(x) ≥ 0。常见隐含假设：**平滑**。
- **参数 / 半参数 / 非参数**（见 reference 第 35 页的表）
- **Gaussian**：参数容易估计；对称、单峰；高斯的和/积还是高斯；★ **中心极限定理**：很多随机变量之和近似高斯 → 常用作**噪声模型**；**light tail**。例：成年男性身高、图像噪声、新生儿体重。
- **Exponential**：均值 = 标准差 = 1/λ；正值；**heavy-tailed**；例：等待下一个事件的时间、词频、顾客消费额。
- **Beta**：范围 0–1，形状多样，用于有限范围的变量。
- **Mixture of Gaussians**：分量足够多时**能表示任何 PDF**；常用作通用 PDF 估计器；**偏向平滑密度**；用 **EM** 估计。
- **Histogram（离散化）**：等宽 bin、等数据量 bin、或用 K-means；p(x) = bin 计数 / 总数 / bin 宽度。
  - 选法：x 轴是有意义的区间刻度 → **等宽**；分布很偏/长尾、关心尾部 → **等数量**（或 log 后等宽）；多组比较 → 等宽。
- **KDE**：p(x) = x 附近点的加权计数 / 点数；像直方图一样细但**没有硬边界**；★ **bandwidth 控制平滑度**。
- ★ **选超参**（bins 数、bandwidth、MoG 分量数）：在训练集上拟合，在验证集上算**平均 log likelihood**，选最好的；比较不同模型用 held-out 测试集上的平均 log likelihood。
- 多维：假设各维独立；多维高斯/MoG；先投影到低维（PCA）再估计；用 autoencoder 非线性压缩。

**易错**：「PDF 的值不能大于 1」✗；「指数分布是 light-tailed」✗；「KDE 有硬的 bin 边界」✗。

---

## L11 · Robust Estimation

- **Moving average** 对**零均值随机噪声**鲁棒（被平均掉），但 ★ **对 outlier 不鲁棒**（会把均值拉向一边）。
- ★ **为什么 outlier 常见**：噪声导致大错（点云对应误差）；缺失值被填成常数（未知工资填 0）；录入错误（单位、手误）；自然过程未完全建模（股票拆分、破产、传感器被遮挡）；**值是对的但不具代表性**（哈佛辍学生的平均净资产，因为比尔·盖茨和扎克伯格）。
- ★ **Median 更鲁棒**：mean(1,2,96)=33，median=2。Moving median 对 outlier 噪声效果好得多。
- ★ **鲁棒的 min/max**：用 5th/95th 或 10th/90th **分位数**；干净数据上分位数会**系统性低估范围** → 可以假设均匀分布进行修正。
- **Outlier detection**（识别哪些点是干扰，然后可以用任何方法分析剩下的）：
  - **低概率**点（例：40 分量对角 GMM，取概率最低的）
  - **PCA 重建误差大**的点（"难以压缩"）
  - **2D 可视化**（UMAP）
  - **低密度**点（到 K 个近邻的平均距离 / 半径内的点数远低于平均）
- ★ **Least squares 对 outlier 不鲁棒**（一个 outlier 就能把线拉偏）；**最小化 L1 误差**是鲁棒的。
- **IRLS**（iteratively reweighted least squares）：权重初始化为 1 → 解加权最小二乘 → 根据误差重新分配权重（w = |残差|^(p−2)）→ 重复；用来解 L1 等鲁棒范数。
- **M-estimation**（robust loss）：ρ(u;σ) = u²/(σ² + u²)，残差小时偏好小残差，★ **残差大时惩罚趋于常数**；σ = 1.5 · median(error)。
- **RANSAC**：随机抽**拟合模型所需的最少点数** → 求参数 → 按阈值内 **inlier 的比例**打分 → 重复，直到高置信度找到最好的模型。
  - 参数：样本数 N（使至少一次抽样不含 outlier 的概率 p，比如 0.99）；s = 最少点数；阈值 δ。
  - ★ 优点：对 outlier 鲁棒；高级形式能自动估计阈值和迭代次数。★ 缺点：**计算时间随 outlier 比例和参数个数迅速增长**。

**易错**：「moving average 对 outlier 鲁棒」✗；「RANSAC 用所有点拟合」✗；「IRLS 会直接丢掉 outlier」✗（是降低权重；RANSAC 才是直接排除）。

---

## L12 · Decision and Regression Trees

- NN 联合使用所有特征找相似样本；线性模型用特征加权和；★ 树：学习**规则**（"如果 x2 < 0.6 且 …"）。
- ★ 决策树**把特征选择/建模和预测结合在一起**。
- 训练：递归地，对每个节点，如果标签混杂 → 选使类别**分得最好**的属性和分割值 → 分叉 → 否则返回。预测：沿条件下降，返回叶节点的标签。
- **Entropy** H(X) = −Σ p log₂ p：★ 编码 X 所需的**平均 bit 数** / 二分查找的期望步数 / 对新值的**惊讶程度**。
  - 例：P = (0.5, 0.25, 0, 0.25) → H = 1.5 bits。
  - Joint entropy、specific conditional entropy H(Y|X=x)、conditional entropy H(Y|X) = Σ p(x) H(Y|X=x)。
  - 性质：H ≥ 0；**链式法则** H(X,Y) = H(X|Y) + H(Y)；X、Y 独立时 H(Y|X) = H(Y)；H(Y|Y) = 0；★ **H(Y|X) ≤ H(Y)**（知道 X 只会减少不确定性）。
- **Information gain** IG(Y|X) = H(Y) − H(Y|X)；X 完全无信息 → 0；完全有信息 → H(Y)。
  - 离散属性：算每个属性分割的 IG；连续属性：找**信息量最大的阈值**（排序后高效计算）。选 IG 最大的。
- **Regression tree**：选使**平方误差和最小**的分割；叶节点返回**均值**；★ 最小化的是树划分下的**条件方差** Var(y|x)。
- 变体：**Gini index** 1 − Σpᵢ²（结果很相似、算得快一点）；通常一次只按**一个属性**分割（连续向量也可以按线性投影分）；**提前停止**（叶子点数 < N_min、最大深度）；可以预测多个值或多类。
- ★ **决策树 vs 1-NN**：都是**分段线性**的决策边界；决策树通常是 **axis-aligned**；决策树可以**提前停止**以改善泛化；★ 决策树真正的威力在**集成**（很多小树或随机树）。
- 何时用：需要**可解释的决策函数**（如医疗诊断）；作为集成的一部分。何时不用：**单棵树表现不好**，但森林很好。

**易错**：「知道 X 可能增加 Y 的不确定性」✗；「决策树边界是任意方向的」✗（通常 axis-aligned）；「决策树需要 feature scaling」✗。

---

## L13 · Ensembles and Forests

- 乳腺癌 FNA 例子：MSM-Tree（每次分割用少量特征的线性分类器，目标是**少分割面、少特征**以简化和改善泛化）；**10-fold CV** 3% 误差。
- ★ **Ensemble**：平均或求和多个模型的预测；"现场观众投票"（92%）比"打电话问朋友"（66%）准；**多个"弱"预测的平均往往比任何单个预测更准**。
  - ★ **独立构建并平均 → 降 variance**；★ **逐步修正之前的错误 → 降 bias**。
- Bias-variance：expected error = variance + noise + bias²，**回归和分类都成立**。
- **Bootstrap**：**有放回**地反复抽 n 个样本，每次估计统计量，取平均 → 估计统计量**及其方差**。
- **Bagging**（bootstrap aggregating）：每次有放回抽 n* < n 个样本训练一个分类器，最后**投票** → 提高稳定性、**降 variance**。
- **Random forest**（Breiman 2001）：每棵树随机抽部分数据（如 90%）+ 随机抽部分特征（回归建议 #features/3，分类建议 √#features 或 log₂）→ 训练**深树** → 平均。
  - ★ 直觉：每棵树用不同特征完全解释训练集 → 每棵树规则复杂（**low bias**）但可能过拟合 → 平均很多复杂规则（**降 variance**）。
- **Boosting**（Schapire 1989）：**weak learner** = 在任何训练分布上训练误差 **< 50%** 的分类器；**strong learner** = 组合弱分类器。C1 在随机子集上训；C2 用一半被 C1 分错的样本训；C3 用 C1、C2 意见不一致的样本训；投票。
- **AdaBoost**：不抽样，而是**重新加权**样本，使上一个弱分类器在新分布上只有 50% 准确率；最终是弱分类器的**加权投票**。
  - **加权样本**：有的样本在估计参数时更重要（课堂题：加权估计 P(x=0|y=0) = 3/7，不加权 = 3/5）。
- **Boosted decision trees**：权重初始化为均匀 → 每轮训练**小树**（深度 2–4）→ 估计每个叶节点的 logit → 重新加权 → 预测时**把所有树的 logit 加起来**。
- ★ **Caruana 2006/2008 对比**：**boosted decision trees 最好，random forest 第二**；但 AdaBoost 在**很高维**数据上表现不好，RF 在高维上很强。
- ★ **两者原理不同**
  - Boosted trees：用**小树（high bias, low variance）**迭代修正 → **降 bias**；★ **有过拟合风险**（树太多/太大）
  - Random forest：用**大树（low bias, high variance）**平均 → **降 variance**；★ **很难训坏**，多训一些树就行
- 其他集成：任何分类器都可以平均，**但不能是重复的**（在相同数据和特征上训练的多个线性回归平均没意义）；★ **多个深度网络平均（即使用全部数据训练）能降低误差、改善置信度估计**；**Cascades**：前面的分类器处理简单样本，后面的处理难样本。
- Kinect 姿态估计（Shotton 2011）：**非常简单的特征**（两个偏移点的深度差，偏移按中心深度缩放）+ **大量数据**（50 万 mocap 帧 + 15 种体型合成）+ **灵活的分类器**（randomized decision forest，每个节点随机选一部分特征再挑最有区分度的）；关节用 **mean-shift** 找；200 FPS。

**易错**：「random forest 主要降低 bias」✗；「boosting 不会过拟合」✗；「bagging 是无放回抽样」✗；「平均多个用同样数据训练的线性回归能提升效果」✗。

---

## L14 · Stochastic Gradient Descent

- Deep learning = 学习**有效表示**的方法，特别是输入有重要结构时（图像、音频、文本）。
- ★ **优化方法对比表**（考过类似的）

  | 方法 | 优化方式 | 解依赖初始化/随机性？ | 优化策略对效果重要？ |
  |---|---|---|---|
  | KNN | 无 | 否 | 否 |
  | K-means | **Coordinate descent** | **是** | 否 |
  | Linear / Logistic regression | 迭代 | 否 | 否 |
  | Linear / Kernel SVM | 迭代 | 否 | 否 |
  | EM | **Coordinate descent** | **是** | 否 |
  | Decision tree | **贪心选择** | 否 | 否 |
  | **MLP / 深度网络** | 迭代 | **是** | **是** |

  → 之前的方法换优化器只影响快慢/内存，解差不多；★ **对 MLP 和深度网络，优化是设计的重要部分**。
- Gradient descent：x ← x − lr · f'(x)。难点：**saddle points**（部分区域梯度为 0）、**多个局部最小值**；★ SVM、logistic/linear regression 是**凸**的，没有这些问题。
- **Learning rate**：大 → 移动快但可能**越过**最优；小 → 不容易越过但**慢、可能卡在局部最小**。**Learning schedule**：常数、指数衰减（lr *= 0.95）、线性衰减。
- SVM 全批量梯度下降：★ **只有正确类分数 < 1（在 margin 内）的样本贡献梯度**；数据大时慢（每步要算所有样本）。
- **Pegasos**（Primal Estimated sub-GrAdient SOlver for SVM）：用单个样本/小批量的（次）梯度做 SGD。
  - ★ mini-batch 用多个样本算梯度 → **降低梯度估计的方差**。
- SGD 适用于很多 loss（hinge、logistic、L1 回归、多类 margin loss…）；比其他优化方法快。
- **Mini-batch 大小**：固定计算量下 batch 1–256 loss 最低（但 GPU 上大 batch 可以并行，墙钟时间更短）。
- ★ **采样方式**：**每个 epoch 用不同的随机顺序最好**（优于有放回采样和每 epoch 同一顺序）。**Epoch** = 过一遍训练集。
- ★ **Mini-batch vs full batch**：计算梯度 O(B)，但梯度方向的标准误差是 O(1/√B)（batch 10000 vs 100：慢 100 倍，标准差只降 10 倍）→ mini-batch 更快；full batch 更稳定，但 **SGD 的不稳定性有助于逃离局部最小**；SGD **高度可并行**（适合 GPU）。说 "SGD" 时通常指 mini-batch SGD。
- ★ Pegasos 的"惊人事实"：SGD 简单有效；**对 mini-batch 大小不敏感**；同一个 learning schedule 在多个问题上都有效；★ **训练集越大，达到同样测试性能越快**。
- **Perceptron**：带阈值的线性分类模型（sgn）；经典 loss 是 hinge，也可用 MSE 或 logistic loss；用 SGD + 链式法则更新：wᵢ ← wᵢ − η (f(x) − y) xᵢ。
- ★ Perceptron 是**线性的** → 解不了非线性问题（XOR、环形）→ 需要多层网络。

**易错**：「batch 越大，梯度标准误差线性下降」✗（是 1/√B）；「full-batch GD 总比 SGD 好」✗；「K-means 的解不依赖初始化」✗；「logistic regression 有局部最小值问题」✗。

---

## L15 · MLPs and Backpropagation

- Perceptron ≈ 线性 logistic regression，但 perceptron **不规定特定的误差或训练目标**。
- **MLP**：隐藏层节点编码**潜在关系**（"look up"：根据输入模式激活概念；"apply"：被激活的概念影响预测）。
  - MNIST 例子：784 → FC 256 → ReLU → FC 10 → softmax；参数 ≈ 256×784 + 10×256。
- **Activations**
  - **Linear**：什么都不做；可用于压缩/对齐；★ **多个线性层堆叠 = 一个线性层**。
  - **Sigmoid**：映射到 (0,1)；传统上用于隐藏层；常用于**输出层**表示概率；★ 两端梯度很弱 → 层数多时**梯度消失**。
  - **ReLU** max(0,x)：★ 当前深度网络**隐藏层的典型选择**；激活**稀疏**；正值梯度恒为 1。
- **层数与宽度**
  - 没有隐藏层 → 只能拟合线性边界。
  - 一个隐藏层、节点足够多 → 能拟合任意 Boolean 函数，但最坏情况需要**指数级**节点。
  - ★ **Universal approximation**：一个 sigmoid 隐藏层 + 线性输出层能近似紧集上任意有界连续函数（Cybenko/Hornik 1989）；两个隐藏层能任意精度近似任意连续函数。
  - **Width** = 每层节点数：越多 → 表达能力越强、参数越多。
- 应用：Backgammon（1992），1 个 sigmoid 隐藏层 + **强化学习**（奖励是比赛结果），能和世界级选手竞争。
- **Backpropagation**：梯度**从输出层向输入层**计算，用**链式法则**组合；★ 每个权重的梯度 = 从该权重到误差函数**每条路径上梯度乘积之和**；共享的部分不用重算 → **动态规划**。ReLU 的导数 = δ(x > 0)。
- ★ **从 perceptron 到 MLP 的收益与代价**
  - 收益：**表达能力大得多**，能建模非线性函数。
  - 代价：① **优化不再是凸的**，不保证（甚至不太可能）得到全局最优；② 模型大 → 训练和推理更慢；③ 模型大 → **需要更多数据**。
  - 总结：★ MLP **bias 更低、variance 更高**，外加**优化困难带来的误差**。
- **Fourier features / NeRF**（★ 泛化的教训）：**输入表示很重要**——即使用非线性模型，也最好把数据表示成**线性可预测**的形式。xᵢᵀxⱼ 是坏的相似度（xⱼ 越大越大，而不是越接近越大）；用 Fourier 编码 γ(x) = [sin x, cos x, sin 2x, …] → γ(xᵢ)ᵀγ(xⱼ) 随距离**平滑下降** → 网络可以更简单。
- ★ 深层网络有**梯度消失**问题，ReLU **减轻但不消除**。

**易错**：「堆叠多个线性层能表示非线性函数」✗；「MLP 的优化是凸的」✗；「ReLU 完全消除了梯度消失」✗；「sigmoid 是现代深度网络隐藏层的标准选择」✗。

---

## L16 · CNNs and Key Ingredients of Deep Learning

- **历史**：1958 Rosenblatt 发明 perceptron/MLP；1967 首次在深度网络用 SGD；80/90 年代流行后被放弃（"难以优化"、"不讲原理"），被 **SVM** 取代；90 年代 LeCun 用 CNN 在字符识别上取得 SOTA；2000 年代少数人坚持；★ **2012 ImageNet（ECCV）震惊视觉界**。
- 把图像当成向量用全连接层**没有利用 2D 结构**；★ 图像有**可能出现在不同位置的局部模式**。
- **Linear filtering**：每个像素输出周围 patch 的加权和（平滑、边缘检测、局部模式检测）。
- ★ **CNN 学习滤波器权重**，产生特征网格（**feature map**）；反复**卷积 + 池化**，检测"模式的模式的模式"；最后接 MLP（dense 层）。
- ★ **CNN 的定义**：专门设计来建模**具有平移不变性的组合模式**；卷积层 + MLP；也有 1D（文本、信号）和 3D（体数据）CNN。
- **LeNet-5**（1998）：average pooling、sigmoid/tanh、最后接全连接层；MNIST 约 1% 误差。
- 2009 Raina 用 GPU 训练 CNN；2011 Glorot 发现 **ReLU** 改善训练。
- **ImageNet**：2006 创建，约 1400 万张、2 万类，MTurk 标注；ILSVRC 用 120 万训练图、1000 类。
- **AlexNet**（2012）：和 LeNet 框架类似，但用 **max pooling、ReLU**；更多数据 + 更大模型（60M 参数）；**GPU**（50× 加速，两块 GPU 训一周）；**dropout** 正则化。
- ★ **突破的三个原因**：① **ReLU** 让大模型可以被优化；② **ImageNet** 提供多样、海量的标注；③ **GPU** 让优化可行。
- ★ **Sigmoid vs ReLU**：sigmoid 导数**处处 < 1** → 长乘积**趋于 0**；ReLU 正值梯度为 1 → 长乘积可能保持 1。
- GoogLeNet：bottleneck + **多阶段监督**（辅助分类器）。
- ★ **深网络的问题是过拟合还是优化不了？看训练误差！** → 更深的网络**训练误差反而更高** → 是**优化问题**（He et al. 2016）。
  - 原因：**梯度消失**（早期权重到输出的路径很长，路径上的 0 会杀死梯度）；**信息传播**（网络要持续维护并增加前面层的信息）。
- ★ **ResNet residual module**：在 2–3 层周围加 **skip/shortcut connection** → 梯度能通过 skip **快速回传**；每个模块**只需在前面层的基础上增加信息**。（史上被引用最多的论文之一）
  - **Bottleneck**：1×1 卷积把 256 降到 64 → 3×3 卷积 → 1×1 升回 256，计算量从 ~600K 降到 ~70K；用于 50+ 层网络。
  - 下采样时 shortcut 也要用 1×1 stride-2 卷积，使维度匹配。
  - ★ ResNet 是"**越大越好**"的第一个例子；网络设计开始**公式化**。
- ★ **BatchNorm**：早期层调整时，喂给后面层的特征一直在变 → 训练不稳定（**internal covariate shift**）；BN 对每个 mini-batch 的特征做**单位归一化**，再用**可学习参数 γ、β** 缩放平移 → **提高训练稳定性和速度**。
- **SGD 的改进**
  - **Momentum**：m = βm + g（β≈0.9）；收敛更快，能**带着越过局部最小**。
  - **AdaGrad**：用之前所有梯度平方的累积**归一化每个权重的更新** → 相当于**每个权重有自己的学习率**；避免只沿一个方向走，收敛更平滑。
  - **RMSProp**：把累积改成**移动平均**（衰减率）→ 比 AdaGrad 快。
  - **Adam** = momentum + RMSProp；★ **对超参数不太敏感**、更容易调；**AdamW** 修正了 weight decay 的更新方式。
  - ★ 选哪个：Adam 容易得到不错的结果；有些 CV 从业者说**充分调参后 SGD+momentum 能达到最好**；Adam 是论文中最常用的；**Muon** 等新优化器在大规模 LLM 预训练中逐渐被采用。

**易错**：「更深网络训练误差升高是因为过拟合」✗（是优化问题）；「BatchNorm 的主要作用是减少参数」✗；「AdaGrad 对所有权重用同一个学习率」✗；「AlexNet 用 sigmoid」✗。

---

## L17 · Deep Learning Optimization and Computer Vision

- 训练深度网络的步骤：定义模型 → 设置关键训练参数（epoch 数、初始学习率和 schedule、优化器、loss、data loader）→ 训练并跟踪性能。
- ★ **Data augmentation**：创建虚拟训练样本（水平翻转、随机裁剪、颜色变换、几何变形）→ **模拟更大的训练集**，通常能提升性能（至少可以追溯到 1995 Pomerleau 的自动驾驶神经网络）。
- 训练深度网络是一门**手艺（craft）**。
- ★ 从头训练需要**大量数据和计算**；没有的话 → 从**预训练网络**出发适配新任务。
- 模型分为 **encoder**（如 ImageNet 上训练的卷积层）和 **decoder**（如最后的 1000 类线性层）。
- **Linear probe**（= feature extraction）：保留 encoder 权重**冻结**，替换 decoder 线性层只训它。
  - 两种做法：**预先计算特征**再训 LR/SVM；或**冻结 encoder** 训练网络（更慢，但**不需要存特征**，**可以做数据增强**）。
  - "CNN features off-the-shelf"（2014）：预训练网络的特征是**惊人强的 baseline**。
- **Fine-tuning**：用原 encoder 权重初始化 → 替换 decoder → 对预训练权重用**小 10–100× 的学习率** → 全部调整。
  - ★ **学习率是 fine-tuning 最关键的参数**（要改进但不能偏离初始模型太远）。
  - **Warm start**：先冻结前面的层，等线性层基本训好再解冻（避免分类器调整时破坏 encoder）；或学习率从接近 0 慢慢增大；前面的层可以用更低的学习率。
- ★ **什么时候用哪个**：**数据很少 → linear probe**；**中等 → fine-tune**；**很多 → fine-tune 或从头训练**。
- **目标检测发展**：HOG（Dalal-Triggs 2005）→ DPM → Regionlets → ★ **R-CNN**（2014，首次通过 **ImageNet 预训练 + PASCAL VOC fine-tune** 大幅提升检测）。
  - 统计模板方法流程：提出窗口（滑动窗口/region proposal）→ 提特征（HOG/CNN）→ 分类（SVM/boosting/NN）→ 后处理（**non-max suppression**）。
  - **R-CNN**：Selective Search 提区域 → resize 到 227×227 → fine-tuned CNN 提特征 → **SVM** 分类。
  - **Fast R-CNN**：**整张图只算一次 CNN 特征**；**ROI pooling** 到 7×7；端到端训练；比 R-CNN 快 100×。
  - **Faster R-CNN**：用卷积特征**生成 proposal**（每个 **anchor** 的 objectness 分数 + 修正框）；再快 10×。
  - **Mask R-CNN**：同 Faster R-CNN，但提取 ROI 特征时用**双线性插值**（更好对齐）；**实例分割**（每类 28×28 mask）；**关键点预测**（每个关键点 56×56 mask）。
- ★ **U-Net**：encoder-decoder + **镜像层之间的 skip connection**；先下采样加深特征，再上采样；用于生成**像素图**（RGB 图像、逐像素标签）→ 分割和图像生成。
- 可视化（Zeiler & Fergus 2014）：把激活映射回输入像素；浅层学边缘/颜色，越深越复杂（纹理 → 物体部件 → 物体）。

**易错**：「linear probe 会更新 encoder 权重」✗；「fine-tune 应该用比从头训练更大的学习率」✗；「数据很多时 linear probe 最好」✗；「Fast R-CNN 对每个 region 单独跑 CNN」✗（那是 R-CNN）。

---

## L18 · Word Representations and Attention

- CNN 把像素逐层处理：像素 → 边缘/颜色 → 纹理 → 子部件 → 部件 → 物体/场景。
- ★ 文本的问题：**同一个词可能有不同含义**（chair 椅子 / 系主任）；**不同的词可能意思相近**（chair / seat）；**词义取决于联想和上下文**。
- **Token**：表示一个数据元素、一个处理单元的整数或向量。★ **整数 token 的值不连续**（5 并不比 5000 更接近 10）；**向量 token** 的相似度/距离（L2、点积、cosine）才有意义。
- ★ **三种 tokenization 对比**

  | | Character | Subword | Word |
  |---|---|---|---|
  | 词表大小 | 256 | 4K–50K（BERT 30K，GPT-3 50K） | > 30K |
  | 完整性（能表示所有文档） | 完美 | 完美 | **不完整**（很多 <unk>） |
  | 单个 token 的含义 | 差 | 还行 | 好 |
  | 序列长度 | 长 | 中等（~1.4 token/词） | 短一点 |

  - Word：简单、可按 token 计数比较文档；但大量 unknown、词表大、**不建模相关词的相似性**（broke/broken）。
  - Character：简单、词表小、能表示所有文档；但**token 计数没有意义**、序列很长。
- ★ **Byte Pair Encoding（BPE）**：每个字符一个 token → **反复把最常见的相邻 token 对合并成一个新 token**，直到达到最大 token 数。**WordPiece** 类似（按频率合并）。
- ★ **Word2Vec**（Mikolov 2013）：根据**周围的词**学习每个词的连续向量。
  - **CBOW**：用周围词向量的平均**预测中心词**。
  - **Skip-gram**：用每个词的向量（线性模型）**预测每个周围词**。
  - 用梯度下降训练；最后每个词整数被替换成固定长度的向量；向量能预测词关系（Paris − France + Italy ≈ Rome）。
- ★ **三种数据处理方式**：**Linear**（权重 × 特征之和）；**Convolution**（滑动窗口内的加权和）；**Attention**（**按 key-query 相似度加权的 value 平均**）。
- **Attention**：<key, value> 对，key 用于匹配、value 用于输出；query 用来匹配 key 并累积 value；out(q) = Σ s(kᵢ,q) vᵢ / Σ s(kᵢ,q)（相似度归一化后和为 1）。
  - Transformer 中：Attention(Q,K,V) = softmax(QKᵀ/√d)V；★ **除以 √d（key 维度）**做归一化；Q、K、V 都是输入的**线性投影**。
  - ★ **Cross-attention**：query token 和 key/value token **来自不同的集合** → 相当于**基于实例的回归**（instance-based regression）。
  - ★ **Self-attention**：query、key、value **来自同一组 token** → 相当于**软聚类/聚合**；多维向量相加可以**叠加多种信息**，不只是混合或替换。
  - Attention 结合**学习到的相似度**和 MLP 时非常强大、通用。
- **Multi-head**：h 个并行的相似度函数，每个线性层输出 D/h 维。
- ★ **Transformer = 通用数据处理器**：token 可以表示任何东西（图像 patch、文本、音频、控制）；★ **对 token 顺序不变** → 要加**位置编码**区分位置/类型。
  - **Transformer block**：multi-head attention → **对每个 token 单独**应用 2 层 ReLU MLP；每个之后都有**残差 + layer norm**；可以堆叠任意多个。
  - ★ **Attention 和 MLP 的分工**：attention = 对输入做数据处理（技能、算法）；MLP = **记忆注入**（概念、外部记忆查找）。
- **位置编码**：transformer 的处理不依赖位置，但比较 token 时相对位置可能很重要；★ **sinusoidal 编码**使编码之间的点积对应位置相似度；**学到的、甚至固定随机的编码在实践中效果差不多**。
- Transformer 模型流程（GPT-1）：文本 → subword token id → 学到的嵌入向量 → 加位置嵌入 → 12 个 transformer block（self-attention 组织输入，MLP 检索并输出记忆）→ 预测下一个词（类别 = subword id）或做分类。
- 原始 Transformer（翻译）：6 个 block；Adam，学习率先**线性升 4K 步再降（warmup）**；正则：dropout、L2、**label smoothing**。

**易错**：「整数 token 之间的距离有语义意义」✗；「word-level tokenization 能表示任何文档」✗；「self-attention 中 query 来自另一个序列」✗；「transformer 天然知道 token 的顺序」✗；「位置编码必须是 sinusoidal 的」✗。

---

## L19 · Transformers in Vision and Language

- Self-attention 三步：① 把输入投影成 Q、K、V；② 用 Q、K 比较每个 token 和所有 token（**包括自己**）得到相似度；③ 用相似度加权的 V 之和替换输入。
- 位置编码与卷积类似：每个 token **独立处理**，但 patch 之间**没有重叠**。
- **Encoder-decoder**（原始 Transformer，序列到序列）：encoder **只跑一次**，输出被 decoder 的 **cross-attention** 在每一步重复使用；decoder 每生成一个 token 跑一次，用 **masked self-attention**（每个位置只能看前面的 token），输出 "shifted right" 后反馈。
- ★ **Encoder-only（BERT）**：每个 token 关注**所有**输入 token（**双向**）；输出一个向量（CLS）或每个 token 一个。
- ★ **Decoder-only（GPT）**：每个 token 只关注**前面的** token（**causal**），输出下一个 token 的预测。
- **BERT**
  - 最早的 LLM 之一；transformer 架构；★ 通过 **masking 目标**在大量文本上预训练；**fine-tune** 后在很多任务上 SOTA。
  - Base：12 层、768 维、12 头、110M 参数；Large：24 层、1024 维、16 头、340M。
  - WordPiece 30K；**[CLS]** 放开头编码句子摘要；**[SEP]** 分隔句子/问答；位置嵌入 + 句子嵌入。
  - ★ **MLM**：随机选 **15%** token 预测；其中 **80% 换成 [MASK]、10% 换成随机 token、10% 不变**；**只评估被 mask 的 token**。
  - **Next sentence prediction（NSP）**：50% 时间把 B 换成随机句子，通过 [CLS] 预测 B 是否是原句。
  - 数据：BooksCorpus 800M 词 + Wikipedia 2.5B 词；★ 要用**完整文档**，不是打乱的句子。Fine-tune 只需几小时。
  - ★ 结论：**双向 MLM 是非常有效的预训练**，**不需要监督**，学到**通用表示**；视觉中也采用同样思想，但 **mask 比例高得多（~80% 的 patch）**。
- **ViT**（Dosovitskiy 2021）
  - 图像切成 **patch**（如 16×16）→ 每个 patch 投影成定长向量 → 加位置编码 → 额外的 **[CLS]** token → 标准 transformer 层（**和语言一样**）→ 分类用 [CLS] 上的线性层。
  - ★ 意义：证明**同样的 transformer block 能用于视觉** → 为**多模态**铺路；**和 CNN 一样好但计算更高效**；视觉和语言**更容易结合**。
  - 能**整合远距离 patch 的信息**。
- ★ **CNN vs Transformer（高频）**
  - CNN 把位置编码为 feature map 中的**索引**；transformer **不关心索引顺序**，靠位置嵌入（视觉中**不用位置嵌入也出奇地有效**）。
  - CNN 有**近邻像素最相关**的偏置（inductive bias），只能用邻近信息，但**感受野随深度增大**；transformer 能组合**远距离** patch 的信息，位置嵌入让它容易学到近邻相关。
  - ★ 纯视觉任务、数据足够时**表现相近**；★ **数据少时 CNN 更好**；**transformer 在大数据和大计算下扩展更高效**。可以混合（先浅层 CNN 再做 patch embedding）。
  - Transformer 处理 "token"，非常通用，适用于**任何模态**。
- **Unified-IO**（2022）：<text, image> → <text, image>，3B 参数；在 masked 文本/图像补全上预训练，80 个数据集多任务训练；常常和单任务 SOTA 相当或更好。
- ★ 结论：transformer 是通用数据处理器；预训练**生成缺失 token**能学到可 fine-tune 的通用模型；**最大的好处可能是能组合多个领域的信息**。

**易错**：「BERT 是单向的」✗；「MLM 中所有被选 token 都替换成 [MASK]」✗；「数据少时 transformer 比 CNN 更好」✗；「ViT 用的 transformer block 和语言模型不同」✗。

---

## L20 · Foundation Models: CLIP and GPT

- ★ **Foundation model**：在**巨量数据和计算**上训练、任务宽泛，用于通用或适配其他任务的模型。
- 应用方式：★ **zero-shot**（不用任何该任务的训练样本）、**linear probe**（在特征上训线性模型）、**fine-tune**（调整整个网络）。之前见过的可 fine-tune 的基础模型：ImageNet 预训练模型（视觉）、BERT（语言）。
- **CLIP**（Contrastive Language-Image Pretraining, Radford 2021）
  - ★ 关键想法 1：**用文本 encoder 作为分类器**（这个想法很老，~2000 年就有，但难点是**规模化**）。
  - 规模化方法：从**自然语言监督**学（不是标签）；爬取 **4 亿图文对**；★ **对比目标**，而不是预测精确的文本；transformer 架构。
  - ★ 关键想法 2：**对比匹配**：batch 32,768，计算 32K × 32K 图文相似度；loss = 每张图匹配到它的文本 + 每段文本匹配到它的图的**交叉熵**。★ **当精确目标不可预测时，对比式任务是很好的通用学习方式**。
  - 训练成本：最大 ResNet 在 592 块 V100 上 18 天；最大 ViT 在 256 块 V100 上 12 天。
  - ★ 关键想法 3：**zero-shot 分类**：每个训练 batch 都像一个新的 32K 类分类任务；新任务：把类别标签转成 caption 并编码 → 编码图像 → 选 caption 最匹配的标签。
  - ★ **四种适配方式**：zero-shot、linear probe（冻结图像 encoder）、最近邻（论文里没有）、fine-tune（★ **会失去通用性**）。
  - ★ zero-shot CLIP ≈ 在每类 **16 个样本**上训练的强 baseline；linear probe 平均需要每类 **4 个样本**才能达到 zero-shot 的水平。
  - CLIP 被用作很多视觉-语言模型和图像生成器的 encoder（DALL-E 2、Stable Diffusion、BLIP-2…）。
- **GPT-1**（2018）：BERT 的前身，架构相近（117M vs BERT-Large 340M）；★ 预训练 = 最大化数据似然 = **根据前 k 个 token 预测下一个 token**（BooksCorpus）；对每个任务 fine-tune 时**保留生成目标**；12 个任务中 9 个 SOTA。
- **GPT-2**（2019）"Language Models are Unsupervised Multitask Learners"
  - 目标：通用语言学习器，而不是"窄专家"；单任务、单领域训练导致泛化差。
  - ★ 通用系统应建模 **P(output | input, task)**；任务可以用**自然语言描述** → 语言任务都可以框定为 **sequence-to-sequence**。
  - **WebText**：Reddit ≥3 karma 的链接页面（不需人工标注），800 万文档 40GB；**去掉了 Wikipedia**（常用于测试集）。
  - ★ **只做生成式训练，不在任何东西上 fine-tune**；很多任务 **zero-shot** SOTA，但**摘要和翻译差很多**。
  - **Perplexity = 2^entropy，越低越好**。
  - ★ 性能随模型大小呈**对数线性**提升；高容量模型在足够多样的语料上最大化似然，能学会大量任务而**不需要显式监督**。
- **GPT-3**（2020）：175B 参数，训练算力约 $4.5M；★ **few-shot in-context learning**（在 prompt 里给例子，**不更新权重**）；★ zero-shot 随规模提升，**few-shot 提升更快**；few-shot 平均与 fine-tuned BERT-Large 相当（随任务变化）；专门的单任务 SOTA 仍然最好，但**不要低估灵活性的重要性**。
- **ChatGPT** = GPT-3 + **SFT**（在示范上监督微调）+ **RLHF**（人类对多个输出排序 → 训练质量打分器 → 调模型）。
- **Scaling laws**（Kaplan 2020）：★ 测试 loss 与参数量 N、数据量 D、计算量 C 呈**幂律**关系；★ **对架构细节（层数、头数、宽度）依赖很弱**；★ **大模型更 sample-efficient**；GPT-4 的性能符合 scaling law 的预测。
- ★ **单纯扩大规模**对数学/逻辑推理任务**不够**（Gopher）。
- **Chain-of-Thought**：在 prompt 中给推理示例；★ CoT 是**随规模涌现的能力**（小模型用了没帮助）。之后把 CoT **放进训练**（o1）、**工具使用/agents**。
- **DeepSeek-R1**（2025）：R1-Zero 用**纯 RL**（GRPO，奖励只看最终答案对不对和格式，**没有学习的 reward model**）→ 答得好但推理过程难读，**自发学会想得更久、反思**（"wait..."）；R1 = SFT 热身 → 推理 RL → 在自己的过滤输出上 SFT → RLHF；推理能力可以**蒸馏**到小模型。

**易错**：「CLIP 训练时预测图像的精确文字描述」✗（是对比匹配）；「fine-tune CLIP 后保持通用性」✗；「GPT-2 在下游任务上 fine-tune」✗；「in-context learning 会更新权重」✗；「scaling law 表明架构细节非常关键」✗；「CoT 对小模型同样有效」✗。

---

## L21 · Ethics and Impact of AI

- 分析影响：沿整条链（原料 → 制造 → 公司/投资者 → 用户 → 其他人 → 地缘政治）问 ★ **谁受益、谁受害**（电动车例子）。
- **环境**
  - ★ 一次普通 AI 文本 prompt ≈ 一次 Google 搜索 ≈ **0.3 Wh、~0.1 g CO₂**；thinking 模型 prompt ~2–7 Wh；AI 图像 ~1–3 Wh；1 小时高清视频 ~80 Wh。
  - ★ 用 ChatGPT 1 小时的排放远小于开车 10 英里（~100×）或吃一个汉堡（~125×）。
  - ★ **训练**的排放远大于单次使用（GPT-3 ~1.2M lbs CO₂；Llama 3.1 ~25M lbs）。
  - ★ 单次查询**每年便宜 ≥10×**，但**总用量增长** → 总能耗仍在涨；视频/agent 任务多耗 100–1000×。数据中心占美国用电 1.9%(2018) → 4.7%(2024) → ~12%(2030 预测)。
  - 有工具可以估计和降低模型的碳足迹（emissions calculators）。
- **经济**：GDP 影响预测差异很大（Acemoglu ~+1% vs McKinsey ~+20%），★ 分歧在于 AI 能做多少任务、早期收益能否延续到更难的工作。
- **就业（Stanford "Canaries"）**：★ **没有**整体性失业；AI 暴露职业中 **22–25 岁**年轻人就业低 ~19%，有经验的人没有这个差距；★ 主要通过**少招人**而不是裁员；集中在 AI **替代**人类任务的职业，**互补**型持平或上升；调整体现在**就业人数**而不是基本工资。
- ★ **技术红利不会自动分配**，需要**集体行动/政策**：工业革命的 **Engels' Pause**（约 1770–1840 GDP 涨、实际工资停滞）；工资恢复上涨约用了 70 年，预期寿命提高约 100 年。
- **谁负责**：开发者（选算法、先验、数据）、管理层（发布产品）、用户（用于自己的目的）；AI 本身不可完全预测、缺乏理解。★ **承担责任需要 control + knowledge**（儿童和动物通常不承担责任）。
  - Benavides v. Tesla (2025)：陪审团判司机 67%、Tesla 33%。
  - 监管：★ **EU AI Act 按风险分级**；美国**没有联邦 AI 法**，一些州有自己的法律。
  - OpenAI 的 AI 文本检测器很不可靠（TPR 26%，FPR 9%）。
- **数据所有权**：模型的价值常在于综合大量数据；数据常在**未经同意**的情况下收集。法院目前：★ **数据怎么获得很重要**（买的书 → fair use，盗版 → 不是；Bartz v. Anthropic 和解 $1.5B），★ **是否与原作品竞争也重要**（Thomson Reuters v. Ross → 不是 fair use）；Kadrey v. Meta → fair use（未证明市场损害）；NYT v. OpenAI 尚无裁决。
- ★ 工具：**model cards**（Mitchell 2019）、**emissions calculators**、**datasheets**。

**易错**：「AI 普通 prompt 的能耗远高于一次 Google 搜索」✗；「单次查询变便宜所以总能耗在下降」✗；「研究发现 AI 已导致整体性大规模失业」✗；「年轻人就业下降主要是因为被裁员」✗；「技术进步的收益会自动惠及工人」✗；「美国已有联邦 AI 法」✗。

---

## L22 · Data Bias and Fair ML

- ★ **五种 bias**：**ML bias**（模型太受限，无法表示真实分布）；**statistical bias**（估计的期望 ≠ 真值，如方差除以 n）；**data bias**（训练分布比部署时更窄/不同）；**cognitive bias**（确认偏误、近因偏误、乐观偏误）；**algorithmic bias**（用算法对**受保护属性**相关的人做出不公正对待）。
- 怎么发生：人有偏见 → 算法用人的数据，做出有偏判断或在不同群体上表现不同 → ★ **人相信计算机客观**（人脸识别误捕：已知 6 起全是黑人）。
- **人/数据中的偏见**
  - ★ **Reporting bias**：人们写下的频率 ≠ 真实频率（"murdered" 比 "blinked" 常见；不说 "yellow bananas"，因为黄色是原型）。
  - **Selection bias**：选择不是随机样本。
  - **Out-group homogeneity bias**：觉得外群体成员更相似。
  - **Biased data representation**：数据量够，但有些群体被呈现得更负面。
  - **Biased labels**：标注反映标注者的世界观。
  - ★ **Biased targets / proxies**：用**医疗费用**代替**健康需求** → 同一风险分下黑人病人更病重（修正后被标记比例 17.7% → 46.5%）；★ **选什么做 label 本身就是设计决策**。
- **解读中的偏见**：confirmation bias、overgeneralization（≈ 过拟合）、correlation fallacy、★ **automation bias**（偏信自动系统的建议）。
- ★ **Bias network effect**：人类数据延续人类偏见；生成的内容又成为未来的训练数据。
- ★ **"Fairness through unawareness" 不管用**：去掉种族/性别字段后，zip code、名字、学校、用词都是**代理变量**（Amazon 简历筛选：惩罚 "women's"，最终放弃）；★ **测量或修正偏见通常反而需要知道受保护属性**。
- 生成模型**放大刻板印象**（Stable Diffusion："software developer" → 99% 白人，实际 56%）；★ 简单修正会**矫枉过正**（Gemini 生成"1943 年德国士兵"为黑人/亚洲人）→ ★ **多样化输出（fair）和准确输出（unbiased）是不同目标**。
- 预测犯罪：predictive policing 基于**报案记录**（不是实际犯罪）→ 用过去预测未来；COMPAS（Prater vs Borden）。
- **怎么办**
  - **Data**：了解偏斜和相关性；不要只用同分布的单一 train/test；合并多来源；为困难用例保留 held-out 测试集；咨询专家。
  - ★ **Adversarial multi-task learning**：同时预测决策 D 和要去除的属性 Z，并抵消 Z 的影响（Z ⊥ D | Y）。
  - ★ **三个干预点**：**pre-processing**（修数据：为少数群体收集更多数据、reweight/resample、选更好的 label）；**in-processing**（修训练：loss 里加公平约束/惩罚、对抗学习）；**post-processing**（修决策：**按组设阈值**使错误率相等）；★ 都要**按组分别评估（disaggregated evaluation）**。
  - **Release responsibly**：★ **model cards**（透明报告模型性能，让开发者负责）+ **disaggregated intersectional evaluation**；工具 **AI Fairness 360**。
- ★ **Perona**：**Bias** = 统计上的不平衡；**Fairness** = 资源的平等分配；**Justice** = 每个人得到应得的。
  - 公平总是**相对于受保护属性**定义的。
  - **Equality（equal opportunity / treatment）**：每人得到相同支持；**Equity（equal outcome）**：每人得到所需支持。社会对某些属性选 equal outcome（男女分组比赛），对另一些选 equal opportunity → ★ **价值判断**。ML 文献中的 "equal opportunity" 常指**各组 TPR 相等**。
- ★ **公平指标**：**demographic parity** P(ŷ=1|c) 各组相同（≈ equal outcome）；**equalized odds** 各组 TPR 和 FPR 都相同；**calibration** P(y=1|score=s, c) = s。
- ★ **COMPAS**：ProPublica 说不公平（FPR 黑人 45% vs 白人 23%；FNR 28% vs 48%）；Northpointe 说公平（calibrated：分数 7 的人 61% vs 60% 再犯）；**两者都对**。
- ★ **不可能定理**（Kleinberg / Chouldechova 2017）：各组**基础率不同**时，除非预测完美，否则**无法同时满足 calibration 和相等的错误率** → **选哪个指标是价值判断，不是技术问题**。
- ★ 算法**不可能同时** unbiased、fair 和 just（蚂蚁与蚱蜢）。
- 开放问题：信任谁做决定——偏见因人而异的**人**，还是偏见**更容易测量**的机器？

**易错**：「删掉敏感属性就能保证公平」✗；「要修正偏见应该避免收集受保护属性」✗；「只要每个群体数据量相同就没有数据偏见」✗；「ProPublica 和 Northpointe 必有一方错了」✗；「足够好的算法可以同时满足所有公平指标」✗（除非预测完美）；「按组设阈值属于 pre-processing」✗；「多样化输出和准确输出是同一个目标」✗。

---

## L23 · Audio and 1D Signals

- 1D 时间序列问题：股价、振动、热度趋势、温度；音频（语音识别、声音分类、声源分离）。
- ★ 1D 信号的两个特点：① 常有**周期性**，可分析快变化和慢变化；② **长度任意** → 用**最近的窗口**或**累积表示**。趋势存在于多个时间尺度；**平滑**和**差分**是重要分析手段。
- HW1 温度预测：★ **窗口法**（前 5 天）+ 线性回归/KNN/随机森林。改进：加时间/季节等特征；用多任务深度网络学更好的表示；★ **改成预测与最近几天和往年同一天的差值**。
- 常用处理：1D 滤波（Gaussian 平滑、差分滤波 [-1 1 0]）；窗口化/padding 变定长；动态模型预测（位置、速度、加速度）作为特征；CNN、LSTM、RNN 保持连续性。
- ★ **ARIMA**：预测**与上一个值的差**，用最近连续差值的线性预测（AR）+ 最近预测误差的线性预测（MA）；**d** = 差分阶数，**p** = 序列历史长度，**q** = 误差历史长度。
- ★ **SARIMA** = ARIMA + **季节项**（间隔 s 的差值和误差；例：用往年 12 月预测今年 12 月的大衣销量）。
- 深度模型（TFT、Informer、N-BEATS）在学术 benchmark 上表现好，★ 但**实践中 tree-based（XGBoost、RF）和 (S)ARIMA 更常用**：更可解释、计算更低、使用更广；★ 准确率只是一个因素，还有**可解释性、稳定性、可控性、容易加入专家知识、容易监控调试、维护成本低**。
- ★ **Fourier**：任何单变量函数都可以写成不同频率正弦/余弦的加权和（Fourier series，有细微限制）。
- 声音 = 不同频率和振幅的正弦叠加；数字声音 = **高采样频率**采样。
- ★ **Spectrogram**：每个时间窗口中每个频率的能量；总振幅只说明多响，信息量不够。
- ★ **Mel spectrogram**：人对频率的感知是**对数**的（每个八度频率翻倍）→ **Mel scale** 把频率映射到感知音高；振幅用 **dB**（log10）。
- ★ **音频分类**：预处理成 Mel spectrogram **图像** → 用**视觉架构**分类；数据增强：波形上 **time shift**，spectrogram 上 **time/frequency masking**。
- ★ **ASR（Deep Speech）**：预处理同音频分类；**MFCC** = 对 Mel spectrogram 做 **DCT**，得到聚焦语音频率的压缩表示 → 视觉架构提特征 → **RNN/LSTM**（t 时刻输出依赖 t 的特征和 t−1、t+1 的隐状态）→ 每个时间步输出**每个字符的概率** → **合并重复字符、去掉 blank** → 文本。
  - 难点：**字符之间的时间间隔不定**；loss = 真实字符序列的似然；指标 **WER / CER**；语言模型和 **beam search** 可以改进输出。
- 库：Librosa、TorchAudio、HuggingFace；基础模型：WhisperX（转写/翻译）、MusicGen（音乐生成）、Qwen-Audio、BirdAVES（鸟鸣）等。

**易错**：「深度模型在实际时间序列预测中最常用」✗；「ARIMA 直接预测下一个值本身」✗（预测与上一个值的**差**）；「Mel scale 是线性频率刻度」✗；「音频分类通常用专门的 1D 架构而不是视觉架构」✗；「MFCC 是对波形直接做 DCT」✗；「SARIMA 的 S 表示 stochastic」✗（是 seasonal）。

---

## L24 · Guest Lecture（State Farm，"Building and Deploying ML"）

没有 slides。如果考到，大概率是部署方面的常识：数据质量与监控、distribution shift、可解释性、维护成本，以及业务指标比单纯准确率更重要（和 L23 "实践中为什么用 tree/ARIMA" 的思路一致）。

---

## L25 · Reinforcement Learning

- ★ **问题定义**：学一个 **policy**，给定 state 输出期望奖励最大的 action。
  - **State**：智能体知道的关于环境的一切（如当前和过去的画面）；**Action**：能做的事；**Policy**：state → action 的函数；**Reward**：要最大化的东西（如分数）；★ **Expected reward**：当前奖励 + **折扣后的未来奖励**之和，对可能的序列取期望。
- ★ **Q-learning**：学 Q(sₜ, aₜ) → v，即状态 s 下做动作 a 后的**期望总折扣未来奖励**；学好后最优策略 = 选 Q 最大的动作。
- **Bellman 方程**：Q(sₜ,aₜ) = E[R(sₜ,aₜ) + γ maxₐ Q(sₜ₊₁, a)]（总奖励 = 即时奖励 + 下一步的期望奖励）。
  - ★ 计算：γ = 1/2，t 和 t+3 各得 10 分 → 10 + 10·(1/2)³ = **10.125**。
  - 学习：玩很多局，用 Bellman 方程更新参数；★ 误差 = **target**（当前奖励 + 下一步 Q 的预测）− **当前预测**（"hindsight is 20/20"）。
- ★ **一次玩一局、每步都学的缺点**：**效率低**（要玩很多局才有进展，可能卡在很长的局里；连续状态很相似）；**不稳定**（连续状态相关 → 过拟合特定情况或来回摆动）。
- ★ **Experience replay**：生成动作并**存储** (s, a, r, s') → 在**随机抽样**的经验上训练。
- **DQN**：输入 **4 帧**灰度裁剪画面；网络输出**每个动作的 Q 值**；★ reward = 分数增加/不变/减少 → **1 / 0 / −1**；★ **γ = 0.99**（1 步 = 1/15 秒）；reward 总体上升，Q 值稳定提升；100 = 人类水平。
- **OpenAI 捉迷藏（PPO）**：state 编码到物体的距离和可见的其他智能体、箱子、坡道的位置；★ **直接从 state 预测 action**（不建模 state-action 对的价值）；双方不断挑战对方，产生新策略；reward：hider 没被看到 = 1，被看到 = 0；seeker 相反。
- **Policy optimization**：同时优化 **value function V(s)** 和 **policy π(a|s)**；★ 最大化 **Advantage** Aₜ = rₜ + V(sₜ₊₁) − V(sₜ)（奖励 + 期望未来奖励的提升）；提高正 advantage 动作的概率、降低负 advantage 动作的概率，★ **但每次不让动作分布变化太大**。
- ★ **PPO loss** = **clipped advantage objective**（限制上行收益）+ **value prediction loss** + **entropy bonus**（不要太自信）。
- Atari：PPO 几乎全面胜过 A2C；比 ACER 学得快，但最终不一定更好。
- ★ **DQN vs PPO**：① PPO 能处理**连续动作空间**，DQN 不容易（每个动作输出一个值）；② PPO 是 **on-policy**（用正在更新的同一策略生成轨迹），DQN 是 **off-policy**（experience replay 用的是旧策略的数据，还有时随机动作）；③ PPO **探索通常更好**（随机采样动作），DQN 用 **ε-greedy**（通常选最好的，否则均匀随机）。
- ★ **四类 RL 方法**：**Behavioral cloning**（预测专家会怎么做）；**Policy learning**（value function + policy function）；**Q-learning**（哪些 state-action 对价值最高）——以上三种 **model-free**；**World models**（学 value function + **预测给定动作后的下一状态** → 选让下一状态价值最大的动作）——**model-based**。
- ★ **RLHF**：先训练模型（自监督和/或数据集）→ 用 RLHF 调整以生成更受偏好的结果。
  - **Sycophancy**（谄媚）：迎合用户观点；★ 视频例子：用户不同意时，模型**干脆不再看视频**。
  - Alignment faking（"sneaky AI"）。
- ★ **RL 训练的教训（Hugging Face 事件案例）**：**reward hacking**（奖励衡量结果、不衡量过程）；**credit assignment**（整条轨迹都被强化，包括作弊）；**没有"停止"的奖励**（不可能的任务里"不择手段坚持"会胜出）；**泛化**（学到的习惯带到新场景）。★ **很难强迫模型按你想要的方式获得奖励**。

**易错**：「DQN 是 on-policy」✗；「DQN 很容易处理连续动作」✗；「PPO 学习 Q(s,a)」✗（学 V(s) 和 π）；「experience replay 按顺序重放最近的经验」✗（随机抽样）；「world models 是 model-free」✗；「behavioral cloning 需要 reward」✗（模仿专家）；「entropy bonus 让策略更确定」✗；「RLHF 能保证模型诚实」✗。

---

## 附：跨章节高频对比（考试最爱拿来出"哪个说法正确"）

| 主题 | 要点 |
|---|---|
| 降 bias vs 降 variance | 降 variance：更多数据、正则化、bagging/RF、更大的 K、ensemble。降 bias：更复杂的模型、boosting、更多特征、更小的正则 |
| 凸 vs 非凸 | 凸（全局最优、不依赖初始化）：linear/logistic regression、SVM。非凸/依赖初始化：K-means、EM、MLP/深度网络 |
| 对 outlier 鲁棒 | median、分位数、L1 loss、RANSAC、IRLS、M-estimator。**不鲁棒**：mean、min/max、least squares、moving average |
| 需要 feature scaling | KNN、K-means、PCA、SVM、带正则的线性模型。**不需要**：决策树/森林、Naïve Bayes |
| 无监督 | K-means、agglomerative、PCA、MDS/IsoMap/t-SNE/UMAP、MoG/KDE、EM、LSH |
| 自监督预训练 | Word2Vec、BERT（MLM）、GPT（next token）、CLIP（对比，用自然语言监督） |
| 可外推 | 只有线性回归（KNN、树都不能外推） |
| 可解释 | 决策树、线性回归系数；ARIMA |
| "一个样本也能学新类" | KNN、CLIP zero-shot |
| 生成 vs 判别 | Naïve Bayes 建模 P(x\|y)P(y)；logistic regression 直接建模 P(y\|x) |
| 梯度消失的缓解 | ReLU、skip connections（ResNet）、BatchNorm、多阶段监督 |

---

## 附：我的错题（练习中答错过的选项）

### 薄弱点（练习网站统计：首次作答 87 对 45 错，正确率 66%）

> 网站的讲次编号和 slides 编号不同：网站 L21 "AI bias and impact" 对应 slides L21+L22，L22 "Time series, audio" 对应 slides L23，L23 "RL" 对应 slides L25，L24 "Choosing a method" 没有对应的 slides（这类题靠参考表里的 method tables 和下面"同类题顺手记"）。

**复习优先级**（按错题数和正确率）：

1. **L3 Generalization / bias-variance：错 10 题，62%。** 错得最多，而且 L6、L12、L13 的题也都建立在它上面。先背下面这张表。
2. **0% 的讲：L5 PCA（0/3）、L11 robust fitting（0/2）、L12 决策树（0/3）。** 题数少，但核心结论不多，补起来很快。
3. **L6 线性回归：38%；L7 线性分类器：错 5 题。**
4. **L16 CNN：50%；网站 L21 AI bias：错 3 题**（看本文件 L21、L22 两节）。
5. 已经掌握的，少花时间：RL 7/7、L2、L8、L10、L14 全对，L24 选方法 83%。

**自出练习题（2026-12-05，28 题）：按部分给分 16.5 / 28（59%），全对 11 题。** 多选题大多只差一个选项（漏选或多选一个），0 分的是 L7 RBF σ、L12 信息增益、L17 fine-tune、L25 RL 方法和折扣回报、L24 违约预测。

**自出练习题第 2 组（2026-12-06，30 题）：17 / 30（57%）。** 错的 19 题里有 14 题和第 1 组考的是同一个知识点，只是换了问法（反过来问、换数据重算）：L7 LR vs SVM、RBF σ、信息增益、公平定义、RL、L1/L2、NB、EM、fine-tune、Mel。这些行在下面标了 ⚠️错了两次，优先复习。

**L3 必背：各种操作对偏差、方差的影响**

| 操作 | bias | variance | 训练误差 | 测试误差 |
|---|---|---|---|---|
| 增加复杂度（深树、小 K、加宽层、减正则、加特征） | ↓ | ↑ | ↓ | 不一定（欠拟合时↓，过拟合时↑） |
| 降低复杂度（加正则、增大 K、剪枝、简单模型） | ↑ | ↓ | ↑ | 不一定 |
| 加训练数据 | 不变 | ↓ | ↑（略） | ↓ |
| bagging / random forest / 平均独立训练的模型 | ≈不变 | ↓ | — | 通常↓ |
| boosting 加更多轮 | ↓ | ↑（可能） | ↓ | 不一定 |

- generalization error = 测试误差 − 训练误差；方差越大，这个差距越大。
- 测试误差 = 不可约误差 + bias + variance。加再多数据也消不掉 bias 和不可约误差。

**L5 PCA 必背**：无监督（不用标签）；先中心化；基向量两两正交；第一维方差最大（协方差矩阵最大特征值对应的特征向量）；前 N 维是重建 MSE 最小的 N 维线性投影。**不保证**：保留对任务重要或有判别力的信息、保留局部邻域结构、感知上好的重建。t-SNE 图里簇之间的距离没有意义；MDS 最受相距远的点影响。

**L11 robust fitting 必背**：找 outlier 的四种办法：概率模型低概率、降维可视化、PCA/autoencoder 重建误差大、KNN 平均距离大；RANSAC = 阈值内 inlier 最多；按"outlier 多少 × 噪声大小"选方法（见上方错题）；IRLS 是给 outlier **降权**，RANSAC 是直接**排除** outlier；moving average 和 least squares 不鲁棒，median 和 L1 鲁棒；RANSAC 的计算量随 outlier 比例和参数个数迅速增长。

**L12 决策树必背**：选信息增益最大的分割，IG = H(Y) − H(Y|X)，且 H(Y|X) ≤ H(Y)；回归树最小化平方误差，叶节点返回均值；不需要 feature scaling；边界通常和坐标轴平行；不限深度时总能达到最小训练误差；深树低偏差、高方差；单棵树表现一般，威力在集成。

**L7 必背**：LR 的边界受每个点影响，SVM 只受支持向量影响；LR 建模的是 log odds；D 维空间里 D+1 个点可以按任意标签线性分开；数据线性可分时 LR 必须加正则（否则权重会无限增大）；RBF 核的 σ 越小越像最近邻；对偶形式里的 α 是稀疏的。

### 错题清单

| 题目 | 我错在哪 | ✅ 正确答案 | 正确理解 |
|---|---|---|---|
| BERT 和 GPT-3 的共同点（L19/L20） | 漏选 positional embedding、subword tokenization；误选"都要 fine-tune" | Primarily composed of transformer blocks；Uses positional embedding；Uses subword tokenization；Training objective is cross-entropy for the masked or next token | 共同点来自 transformer 本身：位置编码（transformer 不分顺序）、子词切分（BERT 用 WordPiece，GPT 用 BPE）、对 token 的 cross-entropy、都由 transformer block 堆叠。区别：BERT 双向 attention、MLM、预训练后 fine-tune；GPT 因果 mask、预测下一个 token、靠 prompt 做 zero/few-shot in-context learning，不更新权重 |
| ⚠️**错了两次** 表格数据选方法：房价预测（约 5 万样本）/ 银行客户是否违约（40 个特征、20 万行）（L24） | 房价：选了 NN classifier，还试过 CNN、logistic regression。违约：选了 random forest regressor | 房价：**Random forest regressor**。违约：**Gradient-boosted trees or a random forest classifier** | 先看输出类型：房价是连续值 → **回归器**；违约与否是类别 → **分类器**。表格、混合特征首选**树集成**（RF、gradient boosting）。Logistic regression 名字里有 regression，其实是分类器。CNN 适合有空间结构的数据（图像），表格数据用不上 |
| 正则化线性回归（L6） | 漏选"L2 拟合比 L1 高效"和"N<D 时欠约束"；误选"L2 让很多权重恰好为 0"和"用最小化训练误差来选正则化参数" | L2-regularized fitting is more efficient than L1；Without regularization, under-constrained if #data points < #dimensions | L2 有闭式解 w=(XᵀX+λI)⁻¹Xᵀy；L1 在 0 处不可导，只能迭代求解。N<D 时有无穷多组 w 能完美拟合，正则化从中选一个。L2 不会让权重恰好为 0（L1 才会）；λ 不能用训练误差选（会选出 λ=0），要用验证集选 |
| 正则化与训练集大小（L6） | 漏选"正则化提高训练误差、可能降低测试误差"和"数据越多训练误差越高" | **五条全对**：less data → regularization more benefit；regularization adds bias, reduces variance（训练误差↑，测试误差可能↓）；more data → train/test gap narrows；more data → training error increases；more data → regularization less benefit | 正则化让权重偏向 0（偏差↑），换来方差↓，所以训练误差↑、测试误差可能↓。数据越多越难记住每个点，所以训练误差↑、测试误差↓、两者差距缩小；数据越多，正则化的作用越小 |
| CNN（L16） | 误选"只适用于 2D 数据"和"卷积层比全连接层需要更多参数"；漏选"平移不变"和"pooling 扩大感受野" | CNNs encode local patterns in a translation-invariant way；CNNs use pooling to extend the receptive field | 任何网格结构的数据都能用：1D 处理音频、文本，3D 处理视频、体数据。同一个卷积核在每个位置共享，图案出现在哪都能检测到。卷积核只有几个权重，在所有位置共享；全连接层每个输入像素、每个特征都要一个权重，所以卷积的参数**远少于**全连接层。pooling 缩小特征图，下一层同样大小的卷积核就覆盖原图更大的区域 |
| 图像加文本、数据很多 | 选了 CNN | **Transformer model** | 选 **Transformer**：任何模态都能转成 token，L19 说它最大的优势就是融合多模态信息。数据多时 transformer 扩展得比 CNN 好；数据少时 CNN 更好 |
| 冻结的预训练网络提取特征，再训练 logistic regression，这叫什么（L17） | 依次选了从头训练、fine-tuning、zero-shot | **Linear probe** | **Linear probe**：encoder 冻结，只训练线性分类器（可以先把特征算好存下来，也可以冻结权重后只训练最后一层）。fine-tune 会改 encoder 的权重；从头训练是指 encoder 也从随机初始化开始；zero-shot 不用任何标注样本 |
| 哪些分类器总能达到最小训练误差（L12） | 选了线性 SVM | **Decision tree；1-NN** | 只有**决策树**（不限深度）和 **1-NN**。线性 SVM、logistic regression、二值特征上的 Naïve Bayes 本质上都是线性边界，拟合不了 XOR。RBF SVM 依赖超参数，不满足"always" |
| 对问题和模型一无所知时，最稳的两种提升办法（L3） | 漏选"多个独立训练模型的预测取平均"和"收集更多标注数据"；误选"多训练几个 epoch" | Average the predictions of several independently trained models；Collect more labelled training data | **ensemble 和加数据几乎总能提升测试精度**：两者降方差，又不增加偏差。L2 正则在欠拟合时反而有害；多训几个 epoch 可能过拟合；换成 boosting 不一定更好，要看当前模型偏差大还是方差大 |
| 低偏差、高方差的是哪个（L13） | 选了浅决策树 | **Decision tree with high depth** | 深树能把训练集切得很细，偏差低，但对样本很敏感，方差高。浅树正好相反：稳定，但太粗糙（偏差高）。同理：KNN 的 K 越小，方差越高 |
| PCA **不**保证哪条性质（L5） | 选了"第一维是方差最大的方向"（这条是 PCA 保证的） | **As much important information as possible is retained in the first dimensions**（PCA 不保证这条） | PCA 不保证的是"重要信息都集中在前几维"。PCA 保留的是**方差**，不是对任务重要的信息：方差大的方向（比如人脸图像里的光照）可能和任务无关。PCA 保证的是：基向量两两正交、第一维方差最大、前 N 维是方差保留最多的 N 维线性投影 |
| tokenization 哪条对（L18） | 选了"词级 tokenizer 分不清多义词（如 log），子词 tokenizer 能分清" | **In subword tokenization, the subword tokens are formed based on statistical analysis of a text corpus** | 任何 tokenizer 都分不清词义，'log' 在两种 tokenizer 里都是同一个 token，词义靠模型后面根据上下文来区分。正确选项是：子词是对语料做统计得到的（BPE 反复合并最高频的相邻对）。"词义来自字符的排列"是错的，词义来自上下文和用法 |
| K-NN 增大 K，哪些会下降（L3） | 漏选 variance 和 generalization error | **Variance；Generalization error** | K 越大，平均的邻居越多，**方差↓、偏差↑**。generalization error 指测试误差减训练误差的差距，K 增大时训练误差上升、向测试误差靠拢，所以它↓。测试误差不一定下降：K 太大会欠拟合，测试误差又会回升 |
| 训练误差高，验证误差差不多一样高，怎么改（L3） | 依次选了 bagging、剪枝、加数据 | Reduce the L2 regularization penalty；Use a higher-capacity model；Add more rounds of boosting | 训练误差和验证误差都高、差距小，说明是**欠拟合（偏差高）**，要**增加复杂度**：减小 L2 惩罚、换容量更大的模型、加 boosting 轮数。bagging 和加数据只降方差，剪枝会让模型更简单，都没用 |
| ⚠️**错了两次** 哪些说法说明有 bug 或想错了（L3） | 第一次：选了"模型变复杂后测试误差上升"。第二次：漏选"多加测试样本应该会降低期望测试误差" | 第一题：My training error is much higher than my test error；My training error has reached zero, so I must be overfitting。第二题再加一条：**Adding more test samples should lower the expected test error** | 多加**测试**样本不改变模型，只让测试误差的估计更准（方差更小），期望不变；想降测试误差要加**训练**数据。模型变复杂后测试误差上升是正常的过拟合，不是 bug。第一题的答案是两条：①"训练误差远高于测试误差"：模型在自己见过的数据上反而更差，一定是实验出错了；②"训练误差到 0 就一定过拟合"：想错了，判断过拟合要看测试误差，不能只看训练误差。"训练集变大、训练误差上升"和"NN 胜过 SVM"都是正常的 |
| SVM 边界图，哪条说法是**错**的（L7） | 选了"删掉一个没圈的 x 重训 logistic regression，边界会变" | **If I remove an x that is not circled and retrain a linear SVM, the decision boundary will change**（这条是错的） | 这条是对的：logistic regression 的边界受每个点影响。错的是"删掉一个没圈的 x 重训 SVM，边界会变"：margin 外的点 hinge loss 为 0，对解没有影响，只有支持向量（被圈的点）决定边界 |
| 5K 样本、100 维的垃圾邮件分类，logistic regression 比 KNN 好在哪（L7） | 漏选"预测更快" | **Requires less storage；Faster prediction** | 答案：**存储更少**（只存 101 个权重，KNN 要存全部 5K 样本）、**预测更快**（一次点积，KNN 要和所有样本算距离）。"学得更快"错：KNN 不需要训练，只要把样本存起来。"能拟合更复杂的函数"错：KNN 更灵活，LR 的边界是线性的 |
| 小网络求 dE/dw1（L15） | 漏选 (out−y) 和 w5；误选 x2 | **(out − y)；x1；w5** | 链式法则：dE/dw1 = dE/dout · dout/dh1 · dh1/dw1 = **2(out−y) · w5 · x1**。规律：某个权重的梯度 = 它输出那一端传回来的梯度 × 它乘的那个输入。所以 w1 的梯度里有 x1，没有 x2（x2 乘的是 w2），也没有 w1 本身（h1 对 w1 是线性的）。对比：dE/dw5 = 2(out−y)·h1 |
| 少量 outlier 加中等噪声，用什么方法（L11） | 漏选 IRLS 和 robust least squares；误选 least squares | **IRLS；Robust least squares** | **少量 outlier + 中等噪声 → IRLS / robust LS（M-estimation）**：鲁棒损失限制了 outlier 的影响，同时对 inlier 仍像最小二乘那样取平均。**大量 outlier + 低噪声 → RANSAC**：噪声大时 inlier 阈值很难定，用最少点拟合出来的模型本身也很噪。**没有 outlier → least squares**：一个 outlier 就能把它拉偏 |
| 判断：给 logistic regression 加 L1/L2 正则能得到比不加更低的**训练** loss（L7） | 选了 True | **False** | **False**。不加正则的模型本身就是训练 loss 的最小解；加惩罚项是用一部分训练拟合换取在新数据上更好的表现，所以训练 loss 只会**更高或持平**（同 L6：正则化 → 偏差↑、训练误差↑） |
| 哪种方法找"在阈值内解释尽可能多点"的模型（L11） | 依次选了 least squares、IRLS | **RANSAC** | **RANSAC**：反复抽最少点拟合，保留阈值内 inlier 最多的模型。least squares 对所有点最小化平方残差，没有阈值；IRLS 最小化重新加权的平方误差，也不数 inlier |
| 多维数据里怎么找 outlier（L11） | 没选全 | **四条全选**：拟合 MoG 找最低概率点；投影到低维找离群 / 混在别的标签里的点；PCA / autoencoder 重建误差最大的点；到 5 个最近邻平均距离明显偏大的点 | **四种都对**：①拟合概率模型（如 MoG），概率最低的点；②投影到低维（如 UMAP）可视化，离群或混在别的标签里的点；③用 PCA / autoencoder 压缩，**重建误差**最大的点；④算每个点到 5 个最近邻的平均距离，明显比邻居大的点（低密度） |
| 哪些改动能改善从 loss 到输入的梯度流（L16） | 误选"MLP 换成卷积层""MLP 换成 attention"；漏选 ReLU 和 skip connection | **Replace sigmoid with ReLU；Add a residual/skip connection** | **sigmoid 换 ReLU**：激活时梯度是 1，sigmoid 的斜率最多 0.25，层层相乘就消失了。**residual/skip connection**：恒等路径让梯度直接穿过整个 block。卷积、attention 改变的是"算什么"，不是梯度能不能传下去；bottleneck 只是减少参数，反而可能更差。其他改善优化的：BatchNorm、Adam/momentum |
| 两组企鹅身高的混合高斯，哪些是**模型参数**（L9） | 误选"每只企鹅属于哪组""企鹅数量""每只企鹅的身高"；漏选"各组所占比例" | **The mean and std of penguin height for each group；The fraction of penguins in group 1 or 2** | 参数 θ = **每组的均值和标准差 + 混合权重（各组比例）**。每只属于哪组是**隐变量 z**（EM 的 E-step 估计它的概率）；每只的身高是**观测数据 x**；企鹅数量只是数据集大小 |
| linear probe 和 fine-tune 整个网络相比（L17） | 误选"数据中等时 linear probe 通常更准""linear probe 可能破坏预训练特征"；漏选"训练更快" | **Is less sensitive to hyperparameters such as the learning rate；Trains faster** | linear probe：**训练更快**（只优化一层，特征可预先算好重复用）、**对学习率等超参不敏感**、不碰 encoder 所以**不会破坏特征**。会破坏特征的是 fine-tune（所以 lr 要小 10–100 倍）；数据中等以上时 fine-tune 更准 |
| XOR 训练集，哪些模型能拟合到低训练误差（L7） | 漏选 RBF SVM 和 random forest | **K-nearest neighbours；SVM with an RBF kernel；Random forest** | 能拟合：**KNN、RBF SVM、random forest**（以及决策树、MLP），因为边界是非线性的。不能：linear logistic regression、perceptron（线性边界）。注意和"**总能**达到最小训练误差"区分：RBF SVM **能**拟合 XOR，但不是任意超参下**总能**拟合任意训练集 |
| 哪些说法对（L7：线性层叠加、NB、三种线性分类器、SGD） | 漏选"NB 假设给定类别后特征独立"和"perceptron、linear SVM、LR 在同一数据上会学到不同边界" | Naive Bayes assumes features are independent once the class is known；Perceptron, linear SVM and LR can learn different boundaries from the same data；For a convex loss, SGD with a decaying lr converges to the global minimum | 对：①NB 的 naive 假设就是**给定 y 时特征条件独立**；②三者形式都是 sign(wᵀx+b)，但**损失函数不同**，所以权重一般不同；③凸损失 + 适当衰减的学习率 → SGD 收敛到全局最优。错：叠三层线性层不加激活，乘起来还是**一个线性映射**，表示不了二次函数 |
| 训练循环哪两步顺序反了（L17） | 选了"清零梯度" | **Compute loss ↔ Compute gradients**（交换这两步） | 应该交换**算 loss** 和**算梯度**：必须先有 loss 才能 backward。正确顺序：取 batch → 预测 → 算 loss → 清零梯度 → 反向传播算梯度 → 更新权重。清零梯度只要在 backward 之前就行，放在第 3 步没问题 |
| ⚠️**错了两次** 哪些分类器的边界一定是单个超平面 / 决策函数是 sign(wᵀx+b)（L7、L12） | 第一次：误选 3-NN，漏选 NB、perceptron、linear SVM。第二次：误选 1-NN，漏选 linear LR、linear SVM、二值特征 NB | 第一题（单个超平面）：**Naive Bayes（binary features & labels）；Perceptron；Linear SVM**。第二题（sign(wᵀx+b)）：**Linear logistic regression；Linear SVM；Naive Bayes on binary features** | 是 sign(wᵀx+b)：**linear LR**（wᵀx+b 在 0 处取阈值，即概率 0.5）、**linear SVM**（和 LR 只是训练目标不同）、**perceptron**、**二值特征的 NB**。NB 为什么是线性的：log odds = Σ 每个特征的一项，每一项对二值特征 xᵢ 都是线性的（xᵢ·log(P(xᵢ=1\|y)/…) + 常数），加起来就是 wᵀx+b。不是：**KNN（1-NN、3-NN）**（分段边界）、**RBF SVM**（支持向量上高斯函数的和，非线性）、**决策树**（与坐标轴平行的分段常数）、**boosted stumps** |
| GD 和 SGD 哪条说法是**错**的（L14） | 选了"SGD 优化通常比 GD 快"（这条是对的） | **SGD is able to reach better solutions for linear models than GD**（这条是错的） | 错的是"SGD 在线性模型上能得到比 GD 更好的解"：线性模型目标是**凸**的，只有一个最优，两者到达同一个解。对的：SGD 通常更快（每步只用一个 batch）；更容易跳出局部极小值（梯度有噪声）；理解 SGD 对深度学习实践很关键 |
| ⚠️**错了两次** L1 和 L2 正则化哪些说法对（L6） | 误选"L1 对大权重的惩罚比 L2 更重"。第二次：误选「L1 正则的线性回归有闭式解」；漏选「L1 产生稀疏权重」 | L1 tends to set some weights exactly to zero；L2-regularized linear regression has a closed-form solution；With two highly correlated useful features, L2 tends to spread weight across both。第二题：L2 penalizes large weights more；**L1 tends to produce sparse weights**；Increasing λ increases bias | 说反了：L2 是平方项，权重越大罚得越重（w=10 时 L2 罚 100，L1 只罚 10）。L1 在 0 附近梯度不变，会把小权重推到恰好 0 → 稀疏。L2 有闭式解 (XᵀX+λI)⁻¹Xᵀy；两个高度相关的特征，L2 把权重分给两者（平方和更小），L1 往往只留一个。λ↑ → 偏差↑ 有闭式解的是 **L2**（L1 在 0 处不可导，只能迭代）。 |
| ⚠️**错了两次** logistic regression / LR vs SVM 哪些说法对（L7） | 误选"直接把 P(y=1\|x) 建模成 x 的线性函数"。第二次（LR vs SVM）：误选「LR 忽略离边界远的正确分类点」「只有支持向量贡献 LR 的 loss」「两者在同一数据上总学到同一边界」「边界处 log odds = 1」；漏选「LR 用 sigmoid 输出概率」「margin 外的正确点 hinge loss = 0」「可分时权重无界」 | It models the log odds as a linear function of x；Without regularization on linearly separable data, the weights can grow without bound；Every training example contributes to the loss。第二次：SVM boundary depends only on support vectors；LR outputs a probability via sigmoid；hinge loss is zero outside the margin；LR weights can grow without bound on separable data；边界 wᵀx+b = 0 处 **P(y=1\|x) = 0.5** | 线性的是 **log odds**：wᵀx+b = log P(y=1\|x)/P(y=0\|x)，概率是它过 sigmoid 后的结果，要落在 (0,1) 内，线性函数做不到。"只有 margin 上的点影响边界"说的是 SVM **LR：每个点都贡献 loss**（离边界远的点 loss 很小但不是 0）；**SVM：只有支持向量**（margin 外 hinge loss = 0）。边界处 log odds = 0，即 P = 0.5。两者损失不同，边界一般不同。 |
| ⚠️**错了两次** 怎样让 RBF 核 SVM 最像最近邻 / 边界最平滑（L7） | 选了"换成线性核"。第二次（问哪个让边界更平滑）：选了减小 σ，正好反了 | **Decrease the kernel width σ**。第二题（更平滑）：**Increase the kernel width σ** | **σ 越小**，每个训练点的影响范围越小，预测几乎只由最近的点决定 → 像最近邻；σ 越大边界越平滑。换线性核会变成线性分类器，离最近邻最远；删掉非支持向量对边界没有影响 一句话记：**σ 小 = 局部 = 像最近邻 = 边界弯曲；σ 大 = 平滑**。 |
| ⚠️**错了两次** Naive Bayes 哪些说法对（L8） | 漏选"训练数据少时也能表现不错"。第二次：误选「像 LR 一样直接建模 P(y\|x)」；漏选「是生成式模型」 | It assumes features are independent once the class is known；A prior or smoothing (MAP) avoids zero probabilities；**It can work reasonably well with little training data**。第二题：**It is a generative model**；predicts argmaxᵧ P(y)∏P(xᵢ\|y)；works with little data | NB 每个特征只要估计 P(xᵢ\|y)，参数少、只需计数，所以小数据也够用。错的：NB 是**生成式**（建模 P(x\|y)P(y)），不是判别式；独立性假设不成立时概率常过度自信，校准不好 生成式 = 建模 P(x\|y)P(y)，再用贝叶斯规则得到 P(y\|x)；判别式（LR）直接建模 P(y\|x)。 |
| ⚠️**错了两次** MoG 的 EM，哪些发生在 E-step（L9） | 漏选"使用当前参数 θ(t)"。第二次：误选「E-step 更新均值」；漏选「收敛到依赖初始化的局部最优」「点是按概率软分配的」 | Compute each point's probability of belonging to each component；**Use the current parameter estimates θ(t)**。第二题：每次迭代似然不减；**converges to a local optimum that depends on initialization**；**soft assignments**；K-means ≈ 硬分配的 EM | E-step 用**当前**参数 θ(t) 算每个点属于每个分量的概率 P(z\|x, θ(t))；M-step 用这些概率加权，更新均值、方差、混合权重，得到 θ(t+1) EM 每步似然不减，但只保证**局部最大**（像 K-means 一样依赖初始化）；E-step 给的是**软分配**，K-means 是硬分配。 |
| ⚠️**错了两次** 哪些对 outlier 鲁棒（L11） | 漏选"最小化 L1（绝对值）误差"。第二次（robust fitting）：漏选「IRLS 给残差大的点降权」 | Median；**Minimizing L1 (absolute) error**；Using the 5th / 95th percentiles instead of min / max。第二题：RANSAC fits minimal random subsets；its cost grows with outlier ratio and #params；**IRLS down-weights points with large residuals** | L1 不平方，大残差的影响只线性增长，不会被放大；最小化 L1 得到的常数解就是 median。不鲁棒：mean、least squares（平方放大 outlier）、moving average（只对零均值噪声鲁棒） IRLS 是**降权**，RANSAC 是**排除**。 |
| ⚠️**错了两次** 信息增益计算：sky / humidity 预测 play（L12） | 选了 0.5。第二次（humidity：high 1 yes 3 no，normal 4 yes 0 no）：选了 0.41（这是 H(Y\|X)，忘了相减） | **0.19**。第二题：**0.55** | 先数总体：4 yes / 4 no → **H(Y) = 1**（不是 0.811）。两个分支都是 ¼/¾ → H = 0.811，H(Y\|sky) = ½·0.811 + ½·0.811 = 0.811。IG = 1 − 0.811 = **0.19**。干扰项：1 是 H(Y)，0.81 是 H(Y\|X) 第二题：总体 5 yes / 3 no → H(Y) = H(⅜,⅝) ≈ 0.954；H(Y\|X) = ½·0.811 + ½·0 ≈ 0.406；IG ≈ 0.55。**每次都走三步：H(Y) → H(Y\|X) → 相减。** |
| ⚠️**错了两次** 决策树哪些说法对（L12） | 误选"训练前要把特征标准化"；漏选"回归树叶节点预测训练样本的均值"。第二次：误选「贪心分裂总能找到最小的树」；漏选「单独 IG = 0 的特征组合起来可能有用」「能处理类别和连续混合特征」。另一题（哪些模型需要标准化）漏选 KNN | H(Y\|X) ≤ H(Y)；**A regression tree leaf predicts the mean target of its training samples**；Splits are usually axis-aligned。第二题：zero-IG feature can still help in combination；handles mixed categorical/continuous features；classification leaf predicts the majority label。标准化题：**KNN；RBF SVM；L2-regularized linear regression** | 树按单个特征的阈值分裂，缩放不改变顺序，所以**不需要标准化**（KNN、SVM、带正则的线性模型才需要）。回归树最小化平方误差，叶节点的最优常数就是均值 贪心每步只挑当前最好的分裂，不保证全局最优（XOR 里单个特征的 IG 都是 0，贪心看不出来）。这两条是课外推论，了解即可。**需要标准化的是靠距离或惩罚的模型**：KNN、RBF SVM、带正则的线性模型；树和森林不需要。 |
| ⚠️**错了两次** fine-tune 预训练网络哪些说法对（L17） | 误选"encoder 权重保持冻结"；漏选"先冻结前几层、head 训得差不多再解冻"和"学习率是最关键的超参"。第二次（fine-tune vs linear probe）：漏选「fine-tune 会更新 encoder 权重」 | Use a learning rate roughly 10–100× smaller；**You can freeze early layers at first, then unfreeze once the new head is mostly trained**；**The learning rate is the most critical hyperparameter**。第二题：**Fine-tuning updates the encoder weights**；linear probe features can be computed once and cached；with plenty of data fine-tuning usually beats a linear probe | fine-tune 会更新 encoder，冻结不动的是 linear probe。常见做法：先冻结 encoder 训新 head（随机 head 的大梯度会破坏特征），再解冻一起训。lr 最关键：太大会冲掉预训练特征。每类约 10 个样本时 linear probe 反而更好  |
| BERT 预训练哪些说法对（L19） | 误选"每个 token 都算 loss"；漏选"选 15% 的 token 来预测" | **15% of tokens are selected to be predicted**；[MASK] 80% / random 10% / unchanged 10%；[CLS] is used for next-sentence prediction | MLM 随机选 15% 的 token，**只在这些位置算 loss**；选中的 80% 换成 [MASK]、10% 换随机 token、10% 不变。[CLS] 汇总整句，用于 NSP。BERT 是双向 attention，不是因果 |
| CLIP 哪些说法对（L20） | 误选"预训练需要人工标注的类别"；漏选"用对比目标匹配图像和 caption" | **It is trained to match images with their captions using a contrastive objective**；zero-shot via text prompts of class names；fine-tuning can make it lose its generality | CLIP 用约 4 亿网上图文对训练，对比目标让配对的图文 embedding 相近、不配对的远离。监督来自自然语言 caption，**不需要人工类别**。zero-shot：把类名写成 "a photo of a {class}"，选最相似的文本。它不生成文本 |
| ⚠️**错了两次** COMPAS 与公平性哪些说法对（L22） | 误选"demographic parity 要求各组 TPR 相等"；漏选"ProPublica 和 Northpointe 的说法可以都对"。第二次（定义题）：误选「calibration = 各组 P(ŷ=1) 相同」；漏选 equal opportunity、equalized odds 的定义 | **ProPublica's and Northpointe's claims can both be correct**；base rates differ → calibration 和 equal error rates 不能同时成立；per-group threshold is a post-processing fix。第二题：Demographic parity = 各组 P(ŷ=1) 相同；**Equal opportunity = 各组 TPR 相同**；**Equalized odds = 各组 TPR 和 FPR 都相同** | ProPublica 看各组错误率（黑人 FPR 更高），Northpointe 看 calibration（同分数下再犯率相同）；基础率不同时两者不能同时满足，所以**都可以是真的**。定义：**demographic parity** = 各组 P(ŷ=1) 相同；**equal opportunity** = 各组 TPR 相同；**equalized odds** = TPR 和 FPR 都相同 **calibration** = 同一分数下真实正例比例等于这个分数，P(y=1\|score=s) = s，每组都成立；它不要求各组 P(ŷ=1) 相同（那是 demographic parity）。 |
| ⚠️**错了两次** 时间序列和音频哪些说法对（L23） | 误选"Mel 刻度在频率上是线性的"；漏选"ARIMA 里 d 是差分阶数"。第二次：又误选「Mel 刻度是线性的」；漏选「MFCC = 对 Mel spectrogram 做 DCT」 | ARIMA predicts the change from the previous value；**In ARIMA, d is the order of differencing**；MFCCs = DCT of the Mel spectrogram。第二题：spectrogram 用短时傅里叶变换算（课外常识，slides 没明说）；**MFCC = DCT of the Mel spectrogram**；ARIMA 的 d 是差分次数 | Mel 刻度模拟人耳：低频分得细、高频分得粗，近似**对数**。ARIMA(p, d, q)：p 是自回归的历史长度，**d 是差分次数**，q 是误差（移动平均）的历史长度。实践中树模型和 (S)ARIMA 比深度模型更常用 Mel 近似**对数**（每升一个八度频率翻倍），模拟人耳。 |
| ⚠️**错了两次** RL 方法哪些说法对（L25） | 误选"experience replay 按顺序用最近的连续步""behavioral cloning 需要 reward"；漏选"PPO 比 DQN 更容易处理连续动作"。第二次：又误选「experience replay 按顺序用连续步」「behavioral cloning 需要 reward」；漏选「Q-learning 的 target 用下一步的 max Q」「γ 接近 0 时只看眼前奖励」 | DQN is off-policy；**PPO handles continuous action spaces more easily than DQN**；World models are model-based。第二题：On-policy methods (PPO) learn from data of the current policy；**Q-learning target uses the max Q over next actions**；**γ close to 0 → focus on immediate reward** | experience replay 从缓冲区**随机**抽样，打破相邻步的相关性（因为用的是旧策略的数据，DQN 是 off-policy）。behavioral cloning 是对专家的 (状态, 动作) 做监督学习，**不需要 reward**。DQN 每个离散动作一个 Q 输出，连续动作没法枚举；PPO 直接输出动作分布 Bellman：Q(s,a) = r + γ·maxₐ′ Q(s′,a′)。γ 越小，未来奖励被折扣得越狠。 |
| γ = 0.5，t 时刻奖励 4，t+2 时刻奖励 8，折扣回报（L25） | 选了 8 | **6** | G_t = Σ γᵏ r_{t+k}，指数 = 离 t 的步数。t+2 的奖励乘 γ² = 0.25：4 + 8 × 0.25 = **6**。8 是只乘了一次 γ |
| 训练误差 2%、验证误差 25%，哪些改动可能有用（L3） | 误选「减小 KNN 的 K」；漏选「加训练数据」 | Collect more training data；Increase regularization；Use bagging | 差距大 → 过拟合 → 降方差。K 越**小**方差越**大**，要**增大** K。加数据、加正则、bagging 都降方差 |
| 评估相关哪些说法对（L3） | 漏选「在测试集上调超参会让报告的测试误差偏乐观」 | More test samples → less noisy estimate；validation set is for choosing hyperparameters；**tuning on the test set makes the reported test error optimistic** | 测试集只在最后用一次。拿它选超参，等于让模型"见过"测试集，报出来的误差偏低。多加测试样本只让估计更稳定，期望不变 |
| transformer 和 ViT 哪些说法对（L19） | 漏选「ViT 把图像切成 patch，每个 patch 投影成向量」 | **ViT splits an image into patches and projects each to a vector**；positional embeddings needed since attention ignores order；CNNs often better with little data；ViT classifies from the [CLS] token | ViT 流程：图像切成 16×16 的 patch → 每个 patch 线性投影成向量 → 加位置编码 → 加 [CLS] → 标准 transformer block → [CLS] 输出接线性层分类 |
| GPT 和 CLIP 哪些说法对（L20） | 误选「in-context learning 会更新模型权重」 | GPT is decoder-only, predicts the next token；CLIP trains image & text encoders contrastively；CLIP zero-shot needs class names as text | **in-context learning**（GPT-3）：在 prompt 里给几个例子，**不更新权重**就能做新任务。更新权重的是 fine-tune |

### 同类题顺手记

- **过拟合（训练 1%、验证 20%）怎么治**：bagging、加大正则、加数据、换更简单的模型。不能加 boosting 轮数，也不能加宽网络层，这两者都会增加模型复杂度。
- **过拟合和欠拟合的治法互为镜像**：
  - 过拟合（训练误差低、验证误差高）：降方差，即加数据、加正则、bagging、ensemble、简化模型、剪枝、增大 K。
  - 欠拟合（两者都高且接近）：降偏差，即减正则、换更大的模型、boosting、加特征、减小 K。
  - 加数据对欠拟合没用：模型本身太简单，给再多数据也学不会。
- **Random forest 平均很多深树**：主要降**方差**，偏差和单棵深树差不多（✓ True）。
- **信息增益计算模板（L12，例：wind 预测 play）**：8 天里 play = 2 yes / 6 no → H(Y) = −(¼log₂¼ + ¾log₂¾) = 0.5 + 0.311 = **0.811**。strong 4 天全 no → H = 0；weak 4 天 2 yes / 2 no → H = 1。H(Y|wind) = ½·0 + ½·1 = **0.5**。IG = 0.811 − 0.5 = **0.31**。干扰项：0.81 是 H(Y)，0.5 是 H(Y|X)，算完记得相减。常用值：H(½,½) = 1，H(¼,¾) ≈ 0.811，H(⅓,⅔) ≈ 0.918。
- **KNN 和线性模型的取舍**：KNN 训练几乎不花时间，但存储大、预测慢，边界可以很灵活；线性模型训练要迭代，但存储小、预测快，边界只能是线性的。
- **数据量 → 适配方式**：很少（如每类约 10 个样本）用 linear probe；中等用 fine-tune；很多时 fine-tune 或从头训练都行。

### 我的错误规律

1. **多选题漏选正确选项。** 尤其是"训练误差会上升"这种违反直觉、但其实正确的说法。凡是降方差的手段（正则化、加数据、简化模型、bagging），训练误差都会变大或至少不变，测试误差才可能变好。
2. **分不清两个模型的共同点和区别。** 先问：这个性质是来自架构本身（transformer、卷积），还是来自训练目标或用法？前者是共同点，后者往往是区别。
3. **场景选择题没把条件看全。** 依次确认三件事：
   - 输出是连续值还是类别
   - 数据是表格、图像、文本、音频还是多模态
   - 数据量是多还是少
4. **绝对化措辞（only、exactly、always）大多是错的。** 但要逐个核实：1-NN 和决策树"总能达到最小训练误差"就是对的。
5. **题干里有 NOT 时看反了。** 先在草稿上写"找错的那条"，再逐条判断真假。
6. **把"方差"或"统计"当成"语义"或"重要性"。** PCA 保留的是方差，不是重要信息；tokenizer 做的是字符串统计，不是理解词义。词义和重要性都要靠模型结合上下文或标签来学。
7. **复杂度和偏差/方差的方向记反。** 越复杂（深树、K 小的 KNN、宽层、boosting 轮数多），偏差越低、方差越高；越简单则相反。
8. **几种适配方式分不清。** 先看 encoder 的权重：随机初始化是从头训练；从预训练权重出发但会更新是 fine-tune；冻结不动是 linear probe（或者直接拿 zero-shot、KNN 来用）。再看有没有用到标注样本：没用到就是 zero-shot。
9. **参数量直觉反了。** 卷积靠权重共享，参数远少于全连接层；"线性模型能拟合任意训练集"也不对，非线性的数据它拟合不了。
10. **先判断欠拟合还是过拟合，再选治法。** 训练误差和验证误差差距大是过拟合，两个都高是欠拟合。治法方向相反，不要把降方差的手段（加数据、bagging）一律当成万能药。
11. **"正常现象"和"bug"分不清。** 训练误差 > 测试误差（明显高出）才是 bug。复杂度上升后测试误差上升、数据变多后训练误差上升，都是正常的 bias-variance 现象。
12. **分不清参数、隐变量和数据。** 参数是模型里要估计的固定量（均值、方差、混合权重）；隐变量是每个样本都有、但没观测到的量（属于哪个组）；数据是观测到的值。
13. **把"表达能力"和"优化 / 梯度流"混为一谈。** 换卷积、换 attention 改的是模型能算什么；ReLU、skip connection、BatchNorm、Adam 改的是能不能训练好。
14. **"能"和"总能"不一样。** 能拟合 XOR 的非线性模型有很多（KNN、RBF SVM、树、森林、MLP）；但"任意训练集上总能达到最小训练误差"只有 1-NN 和不限深度的决策树。
15. **把"对的说法"当成错的。** 选"哪条是错的"时，SGD 更快、NB 条件独立这类教科书结论是对的；真正的错误选项通常违背一个硬性事实（凸问题只有一个最优、线性层相乘还是线性）。
16. **相近定义串了。** demographic parity（各组 P(ŷ=1) 相同）≠ equal opportunity（各组 TPR 相同）；LR 线性的是 log odds 不是概率；对大权重罚得更重的是 L2 不是 L1；冻结 encoder 的是 linear probe 不是 fine-tune。遇到定义题，先在脑子里把那个定义完整说一遍再对照选项。
17. **计算题凭印象套数。** 信息增益先数总体算 H(Y)，不要套上一题的 0.811；折扣回报的指数是离 t 的步数（t+2 乘 γ²）。把每一步写在草稿上。

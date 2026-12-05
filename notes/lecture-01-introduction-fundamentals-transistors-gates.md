# 第 1 讲 · 导论：基础、晶体管与逻辑门

> **课程**：Digital Design and Computer Architecture (DDCA), Spring 2025
> **讲师**：Prof. Onur Mutlu（ETH Zürich, SAFARI 研究组）；共同授课：Dr. Mohammad Sadrosadati
> **时间**：2025 年 2 月 20 日
> **视频**：《【苏黎世联邦理工学院】数字设计与计算机体系结构》P1 第 1 讲（总时长 1:44:24）
> **教材**：Harris & Harris《Digital Design and Computer Architecture》；Patt & Patel《Introduction to Computing Systems》
> **讲义来源**：本笔记由课程视频音频转写 + 官方讲义幻灯片（`Lectures/onur-ddca-2025-lecture1-intro-afterlecture.pptx`，已转 PDF 并切分为图片存于 `../asset/`）整理而成；正文中「教授讲到」部分译述自视频原声，括号内时间戳可对照视频定位；完整转写见 `../video/lecture1_transcript.json`；未收录进正文的幻灯片可直接翻看 `../Lectures/` 下的原始 PDF。

---

## 目录

1. [这门课讲什么：从晶体管到微处理器](#1-这门课讲什么从晶体管到微处理器)
2. [为什么要计算：问题、洞见与更好的生活](#2-为什么要计算问题洞见与更好的生活)
3. [什么是计算机体系结构](#3-什么是计算机体系结构)
4. [转换层级：从问题到电子](#4-转换层级从问题到电子)
5. [计算平台巡礼：从超算到存内处理](#5-计算平台巡礼从超算到存内处理)
6. [为什么是现在：体系结构的黄金时代](#6-为什么是现在体系结构的黄金时代)
7. [什么是计算机：冯·诺依曼三组件](#7-什么是计算机冯诺依曼三组件)
8. [课程路线图](#8-课程路线图)
9. [通用 vs 专用：CPU、GPU、FPGA、ASIC](#9-通用-vs-专用cpugpufpgaasic)
10. [晶体管：现代计算机的基石](#10-晶体管现代计算机的基石)
11. [CMOS 逻辑门：从开关到布尔函数](#11-cmos-逻辑门从开关到布尔函数)
12. [延伸阅读：延迟、功耗与摩尔定律](#12-延伸阅读延迟功耗与摩尔定律)
13. [课程事务速览](#13-课程事务速览)
- [附录 A：常用名词与缩写表](#附录-a常用名词与缩写表)
- [附录 B：本讲引用文献与资源](#附录-b本讲引用文献与资源)

---

## 1. 这门课讲什么：从晶体管到微处理器

![第 1 讲标题页](../asset/lecture1_slide-001.png)

开课伊始（00:00–02:00），教授开宗明义：这门课讲的是**现代计算机如何工作、如何从零开始构建（from the ground up）**。路径是从**晶体管**这一抽象开始——把它看作一个开关；在它之上构建**逻辑门**；再往上构建**组合逻辑与时序逻辑、存储器**；然后构建**微处理器**；最后讨论如何构建 GPU、脉动阵列（systolic array）、机器学习加速器等当今热点。效率、性能、能耗等议题贯穿始终，目标是让计算更高效、让世界变得更好。

本课程的立场可以用一张贯穿全讲的图来概括：

![研究使命：让计算机从根本上变得更好](../asset/lecture1_slide-012.png)

研究动机在于：我们需要**从根本上更好的计算机（fundamentally better computers）**——在性能、效率、鲁棒性、安全性、可靠性等诸多方面。现代社会已在许多重要场景中依赖计算机，而这一切都要建立在对「计算机如何工作」的底层理解之上。教授强调（06:00–06:50）：**若基础不牢，上层软件无以为继**——你只能编程，却无法改变那些可能先天设计不当的安全与安全属性。

配套的研究方向（SAFARI 研究组）包括：

- **从根本上鲁棒**（安全/可靠/可信）的架构
- **从根本上高能效**的架构（存储/数据中心架构）
- **从根本上低延迟、可预测**的架构
- **智能且可演化**的架构（ML/AI 辅助、数据感知）
- 面向 **ML/AI、基因组学、医疗健康**的架构

教授对此有一段值得记住的展开（06:50–08:30）：今天我们在功耗与能量上受到极大限制——芯片能做多大、能供多少电都被能量卡住。因此**降低单处理器能耗不仅省电，也直接改变性能**：单个处理器能量降下来，就能塞入更多处理器做并行。**能量与性能在当代系统设计中深度耦合**。研究组还探索「越用越好」的智能架构——今天计算机往往是越用越慢，他希望能反其道而行之：计算机随使用模式学习，随时间变得更快、更高效。

### 教学与研究的关系

![教学驱动研究，研究驱动教学](../asset/lecture1_slide-016.png)

教学与研究是一个良性循环：
- **教学驱动研究**——今天你上第一门系统课，十年后你可能设计出前所未有的计算系统；
- **研究驱动教学**——研究者的发现经过论文、报告、课程传播，最终沉淀为教学的内容。

因此本课程同时强调基础（fundamentals）与前沿（research）。

### 课程目标

![课程的高层次目标](../asset/lecture1_slide-021.png)

- **理解基础（basics）、设计原理（principles）、先例（precedents）**
- 在此基础上：
  - 弄清现代计算机的底层工作方式
  - **科学地评估不同设计/想法的权衡（trade-offs）**——每个想法都有优点与代价
  - 在实验课中**实现一个有设计原理的简单微处理器**
  - 学会**系统化调试日益复杂的系统**
  - （期望）发展出新颖、跳出框框的设计

为什么定这些目标？教授的回答很直接（15:40–17:40）：因为你来读计算机科学学位。无论未来方向如何，数字设计与体系结构原理都能让你设计更好的硬件/软件/系统、做更好的设计取舍、理解计算机为何如此行为——如果你不知道指令如何在机器上执行、有没有 cache、计算发生在 CPU/GPU/加速器上，程序的性能表现对你是黑盒。**懂底层永远有助解题**。另外，希望你能**并行地思考（think in parallel）**——硬件天然是并行的，一个时钟周期内一切同时发生。教授还举了 DeepSeek 的例子：他们正是深刻理解了软硬件的工作原理，才能在受限的硬件上优化出极致的效率。

![为什么定这些目标](../asset/lecture1_slide-022.png)

学习建议方面：学习是为一生（learning is for life），考试只到通过为止；历史上 80–85% 的学生能通过本课程，听课时不必焦虑考试；所有历年试题与习题课录像均已在线。教授的忠告是**聚焦学习、学术与理解（focus on learning & scholarship & understanding）**。

---

## 2. 为什么要计算：问题、洞见与更好的生活

![为什么要计算？](../asset/lecture1_slide-034.png)

教授在课堂上现场提问「为什么要有计算机？」，学生给出「计算东西」「自动化人类任务」，教授把答案层层推进：

| 层次 | 回答 |
|---|---|
| 直接回答 | **解决问题（To solve problems）** |
| 重述（Hamming） | **获得洞见（To gain insight）** |
| 延伸 | **赋能更好的生活与未来（To enable a better life & future）** |

其中 Hamming 一句是本课程的点题之笔：

> "The purpose of computing is insight, not numbers." —— Richard Hamming, *Numerical Methods for Scientists and Engineers*, 1962（计算的目的是洞见，而非数字。）

当人们过度关注计算机产出的数字时，Hamming 提醒我们：数字只是手段，洞见才是目的。

至于计算机解决问题的物理方式——教授（22:10–22:20）说得很妙：在当今主流技术中，计算机解决问题靠的是**编排电子（orchestrating electrons）**，而且在可预见的未来仍将持续。

---

## 3. 什么是计算机体系结构

![计算机体系结构的定义](../asset/lecture1_slide-042.png)

**正式定义（I）**：计算机体系结构是**设计与构建计算平台**（硬件、软硬件接口、系统软件、编程模型）的**科学与艺术（science and art）**，以达成一组设计目标。

为什么说是「科学与艺术」？教授解释（26:50–28:40）：因为设计一个要实际运行 5–20 年的平台，你**无法预知它将执行什么工作负载**。经验与直觉会和科学一起决定设计的好坏。

设计目标因平台而异：

| 平台 | 设计目标示例 |
|---|---|
| 超级计算机 | 在工作负载 X/Y/Z 上达到地表最高性能（如今如 LLM 训练/推理） |
| 手机 | 口袋级外形、最长电池续航、成本低廉 |
| 通用计算机 | 所有已知负载的最佳平均性能与最佳性价比 |

![计算机体系结构平台](../asset/lecture1_slide-044.png)

**正式定义（II）**（slide 67）：设计、选择与互连硬件组件，并设计软硬件接口，以构建满足**功能、性能、能耗、成本**等目标的计算系统。

一旦引入鲁棒性、安全性等指标，设计就变成**多目标优化问题**——但**底层的基本原理是相通的**，这正是本课程从原理讲起的原因。

---

## 4. 转换层级：从问题到电子

这是本讲最重要的一张图，教授称之为**转换层级（Transformation Hierarchy）**：

![转换层级：窄视角与广视角](../asset/lecture1_slide-040.png)

教授的引入方式很生动（22:40 起）：我们有问题要解，手里只有电子。总不能对电子说「电子，去把我的问题解了」。于是人类构建了这一层级：**把问题翻译为算法，把算法编程为程序，把程序交给系统软件，把系统软件编译到软硬件接口，由微架构实现，微架构由逻辑构建，逻辑由器件构建，器件由物理（电子）驱动**。

各层级的精确定义（slide 41）：

![层级的逐层定义：ISA 与微架构](../asset/lecture1_slide-041.png)

| 层级 | 定义 |
|---|---|
| **算法 Algorithm** | 保证终止的逐步求解过程；每步**精确陈述**且**可被计算机执行**。三要素：有限性、确定性、有效可计算性。同一问题可有多种算法 |
| **程序/语言 Program/Language** | 以某种语言对算法的编程表达 |
| **系统软件 System Software** | 运行时系统（VM、OS、MM）等能运行程序的软件 |
| **ISA（指令集架构）** | **软硬件之间的接口/契约**：程序员假定硬件将满足的一切。处于转换层级中心 |
| **微架构 Microarchitecture** | ISA 的**具体实现**。同一 ISA 可有一百万种实现方式 |
| **逻辑 Logic** | 数字逻辑电路，微架构的构件（如逻辑门） |
| **器件 Devices** | 如晶体管 |
| **电子 Electrons** | 物理原理 |

传统上，计算机体系结构聚焦于 **ISA 与微架构**——这是**窄视角**。教授指出（24:30 起）：今天若只独立改进某一层（如仅优化系统软件），收益有限；若采用**广视角**、跨层协同设计（co-design）——让算法与硬件在中间相遇——可获**远高于单层优化的效率与性能**。这在今天的系统里大量发生，例如 ML 中的矩阵乘法：若硬件在模拟域做定制化的矩阵运算，效率可远超通用处理器，只是不再适合跑数据库——**这就是专用化的代价与收益**。

### 跨层设计

![跨层设计方法](../asset/lecture1_slide-015.png)

为了最高的效率、性能与鲁棒性：必须采用广视角，跨越层级协同设计（从算法到器件），在设计目标内尽量专用化（specialize as much as possible）。这句话在本讲中反复出现，堪称全课的**公理（Axiom）**。

---

## 5. 计算平台巡礼：从超算到存内处理

教授用约 10 分钟展示「不同的平台、不同的目标」，证明体系结构设计的多样性。以下挑选代表性平台。

### 5.1 现代片上系统（SoC）

![Apple M1 Ultra 系统（2022）](../asset/lecture1_slide-020.png)

一个 Apple M1 Ultra 包含传感器、存储、主存、带大量计算与缓存的 SoC（13:40–14:10）。这个系统**相当异构**——内部有通用核、专用核等多种计算单元。本课程将逐一研究其中组件。

### 5.2 超级计算机

![不同平台不同目标：超算（Fugaku 等）](../asset/lecture1_slide-049.png)

数据中心与超算追求极限吞吐。Fugaku 等超算配备多种类型的处理器与 GPU，近年还接入了量子计算机。

### 5.3 机器学习加速器（TPU）

![Google TPU v4：每板 1 ExaFLOPS](../asset/lecture1_slide-051.png)

Google TPU 是 **脉动阵列（systolic array）** 原理的专用机器（将在第 17–18 讲讲解）。TPU v4 单芯片 250 TFLOPS（对比 TPU v3 的 90），单板达 1 ExaFLOPS。教授特别强调（29:50–30:20）：它不只是硬件——Google 同时设计了编译器、编程模型等**整个软件栈**，这是**跨层设计的活教材**。

### 5.4 自动驾驶芯片

![Tesla Dojo 芯片与系统](../asset/lecture1_slide-055.png)

自动驾驶的 Safety SoC：260 mm²、60 亿晶体管、600 GFLOPS GPU、12 颗 2.2 GHz ARM CPU，**双芯片冗余**保安全（30:20–30:30）。Tesla Dojo 则用于处理海量训练数据。教授对安全的评论很直白：**两颗芯片不一定「足够安全」，但肯定比一颗安全**。

### 5.5 GPU 的演进

![NVIDIA Blackwell 平台（Hot Chips 2024）](../asset/lecture1_slide-057.png)

GPU 今天大量用于机器学习，但同样服务很多其他负载。其成功源于**并行执行指令的方式**（31:20–32:10）：一条指令可同时作用于数百万个数据元素（SIMD 思想），无需每元素一条指令，因此**并行计算效率极高**。GPU 的演进也不只是计算技术，还包括**存储技术与互连技术**（NVLink 等），是全栈协同的又一例证。NVIDIA 声称 H100 上 DPX 指令的动态规划性能较 A100 朴素执行提升 7 倍。

### 5.6 晶圆级芯片（Cerebras）

![Cerebras WSE-2：史上最大芯片](../asset/lecture1_slide-060.png)

| 芯片 | 晶体管数 | 面积 | 核心数 |
|---|---|---|---|
| Cerebras WSE-2（2021） | 2.6 万亿 | 46,225 mm² | 850,000 |
| NVIDIA Ampere GA100（当年最大 GPU） | 542 亿 | 826 mm² | — |

这块芯片和整片晶圆一样大，基于 SIMD 原理分布式地铺满整片晶圆（32:30–33:10）。课堂上有人问晶圆级芯片的良率（yield）怎么办，教授笑着回答：**这是商业机密**，但其内部有**可重构性**——发现坏区可绕行路由。**良率永远是大芯片的问题**。想想怎么给它供电、怎么编程——这是全栈设计。

### 5.7 基因组分析与存内处理（PIM）

![存内处理：PIM 使能的内存](../asset/lecture1_slide-063.png)

![业界已出现的 PIM 芯片（2022）](../asset/lecture1_slide-064.png)

未来可能出现用手机做基因组分析的系统（ONT 的 MinION/SmidgION 便携测序仪，33:10–33:30）。另一类是**在内存芯片内部做处理（Processing-in-Memory）**——UPMEM（2019）、三星（2021）、SK 海力士（2022）、阿里（2022）等都已造出实芯片。这是 SAFARI 研究组深耕十余年的方向，后续讲座会展开。

### 结论：公理

![公理：跨层设计](../asset/lecture1_slide-065.png)

> **Axiom**：要达到最高的能效与性能，必须采用**广视角的计算机体系结构**——从算法到器件跨层协同、在设计目标内尽量专用化。

这条公理是整个平台巡礼的落脚点：TPU、Dojo、Cerebras、PIM 的成功都不是单点硬件的胜利，而是全栈协同设计的结果。

---

## 6. 为什么是现在：体系结构的黄金时代

### 为什么学体系结构

![为什么学体系结构](../asset/lecture1_slide-068.png)

- **让系统更好**：更快、更便宜、更小、更可靠——利用底层工艺/电路的进步
- **使能新应用**：自动驾驶、VR/3D 可视化、个性化基因组/医疗
- **更好的问题解法**：软件创新建立在体系结构的进步之上（曾每年 >50% 的性能提升支撑了整个软件生态）
- **理解计算机为何如此行为**

教授补充了一段历史（37:40 起）：历史上不断有人说「这是最好的芯片，不必再进步了」（如 1980 年代对 MIPS R2000），但人们总能创造出新的应用与用例，把硬件性能需求推向极限。

### 当下的时代：大范式转移（slides 69–70）

工业界正在**大规模范式转移**（转向新架构），多样的系统设计成为可能。驱动力与难题包括：

- 海量数据与数据密集型应用
- 功耗/能量/散热约束
- 设计复杂度
- 工艺微缩困难
- 存储墙（memory bottleneck）
- 可靠性
- 可编程性
- 安全与隐私
  
而这些问题**没有清晰、权威的答案**，所以有大量创新空间、大量初创公司。

教授的今昔对比（37:40–38:50）很有画面感：我读书时 CPU 是绝对主角、Intel 统治、GPU 是小众；今天 GPU 已与 CPU 分庭抗礼，系统里遍布加速器、多种计算单元、多种存储。**当下是学习体系结构的激动人心的时代**。他随后展示了当今计算版图（slide 70）：混合主存、异构处理器与加速器、GPGPU、持久性内存/存储——**每个组件及其接口、乃至整个系统设计都在被重新审视**。

### 底部与顶部都大有可为

![Feynman：底部大有可为](../asset/lecture1_slide-073.png)

Richard Feynman 在著名演讲《There's Plenty of Room at the Bottom》（1959）中指出原子尺度上仍有广阔天地——更密的电路、更好的显微镜、「可吞下的医生」。今天 CMOS 之外还有量子计算（微软近期宣布）、碳纳米管晶体管等新器件方向。

另一边（39:30 起），「顶部也大有可为」（MIT,《Science》2017）：即便底层器件不再进步，通过算法适配硬件、架构更高效，依然能大幅提升效率。

而教授把两者拧成了一句公理（slide 76）：

> **顶部与底部都大有可为——但当你能打通顶与底、跨层优化时，空间要大得多。**

他以量子计算为反例：器件很炫，但难以编程——若能像 ML 那样建好软件栈，才能释放其威力。

### 硬件 vs 软件（slide 78）

本课看起来是「计算机硬件」课，但**软硬通吃者更强**：懂硬件能写出更好的软件，懂软件能设计更好的硬件，两者皆通才能设计更好的系统。本课覆盖**软硬件接口与微架构**，聚焦权衡及其对软件的影响（42:40–43:30）。

---

## 7. 什么是计算机：冯·诺依曼三组件

![计算机的三大组件（Burks, Goldstein, von Neumann, 1946）](../asset/lecture1_slide-100.png)

教授的讲法（01:05:50 起）：什么是计算机？冯·诺依曼设计了世界上最早的一批计算机。按 1946 年 Burks、Goldstein、von Neumann 合著的论文，计算机由三类组件构成：

1. **计算 Computation**（运算/处理单元）
2. **通信 Communication**（互连）
3. **存储/记忆 Storage/Memory**

且**计算单元内部也含有自己的计算、通信与存储组件**——组件是分形嵌套的。

![计算机的处理、存储与 I/O](../asset/lecture1_slide-102.png)

处理部分又分为**数据通路（datapath）**与**控制（control/sequencing）**；存储部分存放**程序与数据**；再加上**输入输出（I/O）**（01:06:30–01:07:20）。本课程前半程重点讲处理，后半程重点讲存储；通信虽不单独成章，但无处不在——任何计算结果都要经连线送达他处。

---

## 8. 课程路线图

![课程内容地图 I–III](../asset/lecture1_slide-105.png)
![课程内容地图 III（存储部分）](../asset/lecture1_slide-106.png)

| 模块 | 内容 | 对应转换层级 |
|---|---|---|
| 逻辑层 | 组合逻辑设计、HDL（Verilog）、时序逻辑、时序分析与验证 | Logic |
| ISA 层 | 指令集架构（以 **MIPS** 为教学实例）、汇编编程 | ISA |
| 微架构层 | 单周期、多周期/微程序、**流水线**、依赖处理与状态恢复、**分支预测**、**乱序执行**、**超标量** | Microarchitecture |
| 其他范式 | Dataflow、VLIW、解耦访问-执行、脉动阵列、SIMD/向量、GPU | 跨层 |
| 存储层 | 存储技术与组织、存储层级、Cache、多核缓存、预取、虚拟内存 | Logic–ISA 跨层 |

教授的路线图描述（01:07:20 起）：从最底层（晶体管）讲起，这是本课程最低的一层；往上是组合逻辑（无记忆）、HDL（实验课用 Verilog 描述硬件）、时序逻辑（有记忆）、时序与验证；然后上到 ISA 与汇编——实验将在 FPGA 上用 **Verilog 实现 MIPS 微处理器**；再往上进入微架构：从简单的单周期一步步构建到**现代 CPU 的样子**（流水线、分支预测、乱序、超标量）。后半程转向存储：DRAM 技术、存储层级、缓存、预取、虚拟内存（软硬件共管）。

要覆盖的处理范式（slide 107）：流水线、乱序执行、Dataflow（ISA 级）、超标量、VLIW、解耦访问-执行、脉动阵列、SIMD（向量/阵列）、GPU。

---

## 9. 通用 vs 专用：CPU、GPU、FPGA、ASIC

![通用与专用谱系](../asset/lecture1_slide-110.png)

教授先抛出一个观察（01:11:30 起）：这些系统全部由**相同的构件**构建——CMOS 晶体管、组合逻辑、时序逻辑——**构建过程非常相似，但从编程与使用的角度看却截然不同**。甚至今天的 CPU 里也不只有 CPU：Apple M1 里有性能核、能效核、GPU、神经引擎（NPU）、视频编解码器、压缩加速器……**今天的系统本质上都是异构系统**。

### 扳手类比

![活动扳手 vs 专用扳手](../asset/lecture1_slide-111.png)

**通用 = 活动扳手**：能拧任何螺栓、好用，但不是任何一颗螺栓的最佳选择、效率不是最优。**专用 = 固定扳手**：对配套螺栓极高效、高性能，但（通常）难用（除非你是专家）、完全不灵活——螺栓不配就只能干瞪眼，所以你得买一整盒（01:15:10–01:16:10）。教授认为这个类比对权衡的本质抓得很准：**专家能把专用机器用到极致，新手则会挣扎；而通用机器人人会用，但代价是永远不是最优**。

### 四平台对比表（slide 130 汇总）

| | **微处理器 CPU** | **FPGA** | **ASIC** |
|---|---|---|---|
| 定位 | 通用计算机构建块 | 可重构硬件、灵活 | 一切皆可定制 |
| 程序开发时间 | 分钟级 | 天级 | **月级** |
| 性能 | 一般（o） | 较好（+） | **目标应用内最佳（++）** |
| 适用场景 | 无处不在、易用 | 原型验证、小批量 | 大批量生产、极限性能 |
| 编程语言/产物 | 可执行文件（C/C++/Java…） | 比特流（Verilog/VHDL） | 设计掩模（Verilog/VHDL） |
| 代表公司 | Intel、ARM、AMD、Apple、NVIDIA | Xilinx（AMD）、Altera（Intel） | TSMC、GlobalFoundries（代工） |

教授的逐条讲解（01:18:00–01:19:40）：CPU 灵活、可执行任何程序、易编程，但性能与能效不是最优；ASIC 对目标应用极高效高性能，但不灵活、（通常）难编程，**若跑非目标应用，性能灾难甚至无法运行**；FPGA 居中：可重构、适合原型与小批量。编程语言也不同——CPU 用高级语言，FPGA/ASIC 用 Verilog/VHDL 这类硬件描述语言（也有人尝试用高级语言编程 FPGA，但软件支持不足、效率不佳）。

![实验课：在 FPGA 上构建微处理器](../asset/lecture1_slide-131.png)

实验课（Labs）的定位（01:19:10 起）：在 FPGA 上构建一个微处理器——用 Verilog 语言实现一个通用处理器的简化版本。想了解这些芯片怎么工作、想通过编程让它们工作——这正是本课实验的定位。

顺带一提（slide 125）：Google 为 YouTube 造了视频编解码 ASIC（VCU）——用 CPU/FPGA 做视频转码效率不佳，专用芯片可同时最大化效率、性能与成本收益。**量大到一定程度，专用化就划算**。

---

## 10. 晶体管：现代计算机的基石

![晶体管数量：从 4004 到 M2 Max](../asset/lecture1_slide-135.png)

| 芯片 | 年份 | MOS 晶体管数 |
|---|---|---|
| Intel 4004（首款通用微处理器） | 1971 | 2,300 |
| Intel Pentium 4 | 2000 | 4,200 万 |
| Apple M2 Max | 2022 | **670 亿** |

计算机由**数量极其庞大、体积极小、结构相对简单**的器件——晶体管——构成（01:19:50 起）。正是它让单芯片塞入海量算力成为可能。本讲要讲清三件事：**MOS 晶体管如何作为逻辑元件工作（抽象为开关）；晶体管如何连接成逻辑门；逻辑门如何互连成计算机所需的更大单元**。

为什么从晶体管讲起而不是直接从逻辑门讲起？教授的解释是**为了祛魅**：直接从门开始，你不知道门到底怎么工作；从开关开始，门就不再是黑盒。反之，晶体管之下的模拟特性（毫伏级的充放电、噪声）不在本课范围——**那是微电子器件课的领域**（H&H 1.6/1.7 节有浅层解释）。这就是**抽象（abstraction）的力量：transistor as a switch**。

### MOS 晶体管结构

![MOS 晶体管：源、漏、栅](../asset/lecture1_slide-136.png)

**MOS = Metal-Oxide-Semiconductor**（金属-氧化物-半导体），由**导体（金属）、绝缘体（氧化物）、半导体**组合而成。三个端子：

- **源 Source**：载流子进入处
- **漏 Drain**：载流子离开处
- **栅 Gate**：控制端

依据栅极施加的电压，源与漏之间可导通（如同一根导线）或断开（如同开路）（01:21:50–01:23:10）。把很多这样的开关组合起来，就能实现简单的逻辑门。

### 两种类型：nMOS 与 pMOS

![n-type 与 p-type 晶体管](../asset/lecture1_slide-137.png)

| | **n 型（nMOS）** | **p 型（pMOS）** |
|---|---|---|
| 电路闭合条件 | 栅极加**高电压**（3 V） | 栅极加**低电压**（0 V） |
| 电路断开条件 | 栅极加 0 V | 栅极加 3 V |
| 符号特征 | 栅极无气泡 | 栅极带**气泡（bubble = 取反）** |

pMOS 符号上那个气泡**永远表示取反**——nMOS 加高电平导通，pMOS 恰好相反（01:23:10 起）。逻辑上它们都像**墙壁开关**：合上开关电路通、灯亮；断开则灭。

课堂上有学生问：加个不高不低的电压（如 1.5 V）会怎样？教授的回答是「**祝你好运**」。数字电路存在**噪声容限（noise margin）**：0 V 与 3 V 相距甚远、容易区分；0 与 0.3 V 就难分了，需要精密得多的电压控制。本课程只讨论 0 V/3 V 两个逻辑电平（0/1），模拟特性不在讨论之列。

### 从墙壁开关到晶体管开关

![晶体管即开关：nMOS 等效电路](../asset/lecture1_slide-139.png)

![抽象：nMOS 驱动灯泡](../asset/lecture1_slide-140.png)

灯要亮，电子必须从电源出发、经灯、再回到电源——**闭合回路**（01:25:20 起）。操纵墙壁开关即可通断回路。用 nMOS/pMOS 替换墙壁开关，就是数字开关电路的最简模型：

- nMOS 栅加高电压（0.3–3 V，随工艺而定）→ 源漏**如导线**，电路闭合，灯亮；
- nMOS 栅加 0 V → 源漏**断开**，电路开路，灯灭；
- pMOS 一切相反。

教授在这里顺势讲了电压缩放的取舍（01:26:50 起）：**低电压省能量**，所以业界拼命降低工作电压；但电压一低，噪声容限变小、区分 0 和 1 更难、可靠性下降。**能耗与可靠性的取舍**贯穿系统设计。

---

## 11. CMOS 逻辑门：从开关到布尔函数

![一层抽象之上：逻辑门](../asset/lecture1_slide-142.png)

逻辑门（logic gate）是由晶体管构建的**基本逻辑单元，实现简单布尔函数**——名字来自 George Boole（《The Mathematical Analysis of Logic》，1847）。

### 11.1 CMOS：互补 MOS

![最简 CMOS 结构](../asset/lecture1_slide-143.png)

**CMOS = Complementary MOS**：nMOS + pMOS 配对使用（01:30:20 起）。最简结构：

- 一只 **pMOS 接在 3 V（高电平）与输出 Y 之间**
- 一只 **nMOS 接在输出 Y 与 0 V（地）之间**
- 输入 A 同时驱动两只管子的栅极

教授问学生「这个电路干什么？」，有学生正确答出：**反相/取反（invert）**。

### 11.2 反相器（NOT 门）

![CMOS NOT 门：pMOS 上拉、nMOS 下拉](../asset/lecture1_slide-144.png)

工作原理逐情形分析（01:32:20–01:33:40）：

| 输入 A | pMOS | nMOS | 输出 Y |
|---|---|---|---|
| **0 V**（逻辑 0） | **导通**（闭合如导线）→ 把 Y **上拉**到 3 V | 截止（开路） | **3 V（逻辑 1）** |
| **3 V**（逻辑 1） | 截止（开路） | **导通** → 把 Y **下拉**到 0 V | **0 V（逻辑 0）** |

记忆法：**p**MOS 善于**上拉**（**p**ull-u**p**）、**n**MOS 善于**下拉**（pull-dow**n**）——n 与 down 共享字母 N，教授说这对记忆很有效，因为这个概念极易混淆。

![CMOS NOT 门的符号与真值表](../asset/lecture1_slide-147.png)

**真值表（truth table）**：列出电路对所有可能输入组合的输出。0 V ↔ 逻辑 0，3 V ↔ 逻辑 1，于是 $Y = \bar{A}$。符号上的**气泡表示取反**——没气泡就变成缓冲器（buffer，$Y=A$）。教授提醒（01:35:50 起）：别忘了那颗气泡。

课堂上有学生问：能不能只用 nMOS 管？教授说这是好问题，并预告了 **伪 nMOS（pseudo-nMOS）** 逻辑（H&H §1.7.8）——在过去 pMOS 工艺不佳的年代确实这么干过，后面「深挖」一节会给原理性答案。

### 11.3 与非门（NAND）

![CMOS NAND 门](../asset/lecture1_slide-149.png)

结构：**两只 pMOS 并联**（3 V → Y）、**两只 nMOS 串联**（Y → 0 V），输入 A、B 分别驱动一对栅极。教授带着学生逐行推导（01:38:00 起）：

| A | B | P1 | P2 | N1 | N2 | Y | 说明 |
|---|---|---|---|---|---|---|---|
| 0 | 0 | ON | ON | OFF | OFF | **1** | 双通路把 Y 拉到 3 V |
| 0 | 1 | ON | OFF | OFF | ON | **1** | P1 通路仍拉高；nMOS 支路被 N1 断开 |
| 1 | 0 | OFF | ON | ON | OFF | **1** | 对称情形 |
| 1 | 1 | OFF | OFF | ON | ON | **0** | 上拉网络全断；串联 nMOS 全通，Y 拉到 0 V |

**并联 pMOS：只要一只导通即可上拉**；**串联 nMOS：必须全部导通才下拉**。$Y = \overline{A \cdot B}$，这就是 **NAND**（符号上同样带气泡）。教授特意强调一种危险情形：你绝不希望输出同时接到 3 V 和 0 V——那结果就不可知了，而 CMOS 的互补结构恰好保证了这一点不会发生。

### 11.4 与门（AND）

![CMOS AND = NAND + NOT](../asset/lecture1_slide-151.png)

**AND 门 = NAND 门 + 反相器**（$Y = A \cdot B$，01:41:30 起）。教授随后抛出一个「Food for thought」：能不能用更少的晶体管直接搭 AND？——可以更少，但**行不通**，原因见下。

### 11.5 深挖：为什么必须这样搭

![深挖：为什么必须这样搭](../asset/lecture1_slide-158.png)

MOS 晶体管**不是完美开关**：**pMOS 传 1 好、传 0 差**（由空穴导电）；**nMOS 传 0 好、传 1 差**（由电子导电）。所以 pMOS 专职上拉、nMOS 专职下拉——这正是「AND = NAND + NOT」结构存在的深层原因（详见 H&H §1.7）。

### 11.6 三门对照

![NOT、NAND、AND 的门级/晶体管级/真值表对照](../asset/lecture1_slide-152.png)

从现在起可以**忽略晶体管级、只看门级**——抽象已经建好（01:42:40 起）。注意 **AND 比 NAND 更贵**（多一级反相器）。事实上，**只用 NAND 门就能搭出一切逻辑**——下一讲布尔代数会证明这一点。

### 11.7 通用 CMOS 门结构

![通用 CMOS 门结构：上拉网络 + 下拉网络](../asset/lecture1_slide-153.png)

任何「反相型」逻辑门（NOT/NAND/NOR）都遵循这一通用形式：

```
        3 V (V_DD)
          │
   ┌─ pMOS 上拉网络 ─┐   ← 串联：全通才通；并联：一通即通
   │      输出 Y      │
   └─ nMOS 下拉网络 ─┘   ← 串联：全通才通；并联：一通即通
          │
        0 V (GND)
```

- **pMOS 构成上拉网络**（接高电平）
- **nMOS 构成下拉网络**（接地）
- **任一时刻必须恰好一个网络导通**：
  - 两个都导通 → **短路（short circuit）**，逻辑错误；
  - 两个都断开 → **输出浮空（floating）**，电平未定义。

教授以此收束全讲（01:43:20 起）：「明天我们将从这张图出发，构建更多的逻辑门、进入组合逻辑设计。明天见。」

---

## 12. 延伸阅读：延迟、功耗与摩尔定律

本节幻灯片标注为 **Further Slides for Your Own Study**（课后自学，可能在后续讲覆盖）。

### 12.1 延迟（slide 159）

![延迟](../asset/lecture1_slide-159.png)

**串联的晶体管比并联的慢**——串联电阻累加、导线上电阻更大。缓解手段之一是**伪 nMOS 逻辑**（H&H §1.7.8）——pMOS 工艺不佳的年代用过。

### 12.2 功耗（slide 160）

![功耗](../asset/lecture1_slide-160.png)

| 类型 | 公式 | 含义 |
|---|---|---|
| **动态功耗** | $P_{dyn} = C \cdot V^2 \cdot f$ | 信号翻转（0↔1）时给电容充电：C = 电路电容（导线+门），V = 电源电压，f = 充电频率 |
| **静态功耗** | $P_{static} = V \cdot I_{leakage}$ | 信号不变时的漏电流功耗 |
| **能耗** | $E = P \cdot t$ | 功耗 × 时间 |

注意 $V$ 是平方项——这正是第 10 节「拼命降电压」的动机（详见 H&H §1.8）。

### 12.3 摩尔定律（slides 163–165）

![摩尔定律：晶体管数约每两年翻番](../asset/lecture1_slide-167.png)

摩尔定律来自 G. Moore 的 3 页短文 "Cramming more components onto integrated circuits"（*Electronics Magazine*, 1965）：**集成电路上的元件数约每两年翻番**。原文中两句值得玩味：

> "With unit cost falling as the number of components per circuit rises, by 1975 economics may dictate squeezing as many as 65 000 components on a single silicon chip."

> "Will it be possible to remove the heat generated by tens of thousands of components in a single silicon chip?"

前者精确预言了单芯片 65,000 元件的经济性驱动；后者在 1965 年就提出了散热之问——今天它依然是芯片设计的头号约束。

### 12.4 如何延续摩尔定律（slide 169）

![延续摩尔定律](../asset/lecture1_slide-169.png)

- **制造更小的晶体管/结构**：某些结构已只有几个原子大小
- **更好的材料**：铜替代铝（良导体）、铪氧化物甚至空气做绝缘体；材料兼容性是挑战
- **精密制造**：**EUV（极紫外光刻）** 刻蚀 <10 nm 结构
- **新器件**：FinFET、环栅（Gate-All-Around）晶体管、单电子晶体管……

![底部创新赋能计算](../asset/lecture1_slide-174.png)

**底层的创新（器件、工艺）支撑着整个计算栈**——再次呼应「底部大有可为」。

---

## 13. 课程事务速览

| 项目 | 要点 |
|---|---|
| **讲座** | 周四/周五 14:00–16:00；YouTube 直播 + Zoom（Moodle 获取） |
| **实验（Labs）** | 3 月 4 日开始；**在 FPGA 上用 Verilog 实现一个简单微处理器**；成绩 = 期末笔试 70% + 实验报告 30% |
| **答疑** | Moodle Q&A 论坛（技术问题首选）；digitaltechnik@lists.inf.ethz.ch；Office Hours |
| **期末考试** | 180 分钟笔试；历年试题与解答均已在线；部分考题与选做作业/历年题类似 |
| **本周阅读** | H&H 第 1 章（+第 2 章开始）；P&P 第 1–2 章 + 3.1–3.3 节；二进制数补充幻灯片 |
| **下周阅读** | H&H §4.1–4.3、4.5（HDL/Verilog）；P&P §3.4 至章末；H&H 第 3 章（时序逻辑） |
| **加分作业 1（1%）** | 观看讲座《The Story of RowHammer, RowPress & Beyond》（2024.6，30 min）并写 1 页个人总结（截止 3 月 21 日） |
| **加分作业 2（0.5%）** | 摩尔定律 1965 原始论文 1 页书评（截止 3 月 21 日） |
| **课程网站** | https://safari.ethz.ch/ddca/spring2025/ （一切资源的单一入口） |

教授的建议：选读书目时，只读一本则推荐 Harris & Harris；两本书风格迥异，配合阅读视角更佳（课程讲义是教授自己的第三种风格）。**不要用 ChatGPT 做作业总结**——那无助于批判性思考；若用，须个性化为你自己的表达。

---

## 附录 A：常用名词与缩写表

### A.1 课程与机构

| 缩写 | 全称 | 中文含义 |
|---|---|---|
| **DDCA** | Digital Design and Computer Architecture | 数字设计与计算机体系结构（本课程名） |
| **ETH Zürich** | Eidgenössische Technische Hochschule Zürich | 苏黎世联邦理工学院 |
| **SAFARI** | — | Onur Mutlu 在 ETH 的计算机体系结构研究组（体系结构、系统、安全、内存、生物信息学） |
| **H&H** | Harris & Harris | 教材《Digital Design and Computer Architecture》（David Money Harris & Sarah L. Harris） |
| **P&P** | Patt & Patel | 教材《Introduction to Computing Systems: From Bits & Gates to C & Beyond》 |
| **HW / SW** | Hardware / Software | 硬件 / 软件（注意课程语境中 HW 亦可指 homework 作业） |
| **TA** | Teaching Assistant | 助教 |
| **CMU / MSR** | Carnegie Mellon University / Microsoft Research | 卡内基梅隆大学 / 微软研究院（教授履历机构） |

### A.2 体系结构与处理器

| 缩写 | 全称 | 中文含义 |
|---|---|---|
| **ISA** | Instruction Set Architecture | 指令集架构：软硬件之间的**接口/契约**，程序员假定硬件满足的行为规范；转换层级的核心 |
| **uArch / μArch** | Microarchitecture | 微架构：ISA 的具体硬件实现方式（同一 ISA 可有无数种实现） |
| **CPU** | Central Processing Unit | 中央处理器：通用计算的核心 |
| **GPU** | Graphics Processing Unit | 图形处理器：大规模并行的可编程处理器，现广泛用于 ML/HPC |
| **SoC** | System on Chip | 片上系统：单芯片集成 CPU、GPU、NPU、缓存、I/O 等的异构系统 |
| **NPU / 神经引擎** | Neural Processing Unit | 神经网络（机器学习）加速器（如 Apple 的 Neural Engine） |
| **ASIC** | Application-Specific Integrated Circuit | 专用集成电路：为特定应用定制、性能/能效最佳但不可编程重构 |
| **FPGA** | Field-Programmable Gate Array | 现场可编程门阵列：可重构硬件，适合原型与小批量 |
| **TPU** | Tensor Processing Unit | Google 的张量处理单元（ML 加速 ASIC，脉动阵列架构） |
| **VCU** | Video (Coding) Unit | Google 为 YouTube 视频编解码定制的 ASIC |
| **SIMD** | Single Instruction Multiple Data | 单指令多数据：一条指令同时作用于大量数据元素（向量/阵列处理、GPU 的基础） |
| **VLIW** | Very Long Instruction Word | 超长指令字：编译器把多条操作打包进一条超长指令的范式 |
| **OoO** | Out-of-Order Execution | 乱序执行：现代处理器按数据就绪而非程序顺序执行指令 |
| **MIPS** | Microprocessor without Interlocked Pipeline Stages | 本课程实验所用的教学指令集架构 |
| **DPX** | Dynamic Programming eXtensions | NVIDIA H100 中加速动态规划的指令集扩展 |
| **PIM** | Processing-In-Memory | 存内处理/存算一体：在内存芯片内部集成计算单元 |
| **NDP** | Near-Data Processing | 近数据处理：计算靠近存储位置 |

### A.3 存储、互连与接口

| 缩写 | 全称 | 中文含义 |
|---|---|---|
| **DRAM** | Dynamic Random Access Memory | 动态随机存取存储器：主存主力技术 |
| **SRAM** | Static RAM | 静态存储器：缓存常用技术 |
| **PIM-enabled Memory** | — | 内置计算单元的内存条（UPMEM、三星、SK 海力士、阿里等已有实品） |
| **VM** | Virtual Memory（或 Virtual Machine） | 虚拟内存（系统软件语境）；虚拟机 |
| **OS / MM** | Operating System / Memory Manager | 操作系统 / 内存管理器 |
| **I/O** | Input/Output | 输入输出 |
| **HDL** | Hardware Description Language | 硬件描述语言（Verilog/VHDL），实验课用 Verilog |
| **Verilog / VHDL** | — | 两大主流硬件描述语言 |
| **NVLink** | — | NVIDIA GPU 高速互连技术 |

### A.4 器件、电路与制造

| 缩写 | 全称 | 中文含义 |
|---|---|---|
| **MOS** | Metal-Oxide-Semiconductor | 金属-氧化物-半导体：晶体管的基本结构 |
| **MOSFET** | MOS Field-Effect Transistor | MOS 场效应晶体管 |
| **CMOS** | Complementary MOS | 互补 MOS：nMOS + pMOS 成对使用的电路技术（现代计算机的基础） |
| **nMOS / pMOS** | n-type / p-type MOS | n 型（电子导电，传 0 好）/ p 型（空穴导电，传 1 好）MOS 晶体管 |
| **FinFET** | Fin Field-Effect Transistor | 鳍式场效应晶体管（3D 结构器件） |
| **GAA** | Gate-All-Around | 环栅晶体管：栅极包住沟道的先进器件 |
| **EUV** | Extreme Ultraviolet (lithography) | 极紫外光刻：实现 <10 nm 图形的制造技术 |
| **SET** | Single Electron Transistor | 单电子晶体管（前沿研究方向） |
| **V_DD** | Drain supply voltage | 电源电压（讲义中的 3 V） |
| **GND** | Ground | 地（0 V） |

### A.5 计量与性能

| 缩写 | 全称 | 中文含义 |
|---|---|---|
| **FLOPS / TFLOPS / ExaFLOPS** | FLoating-point Operations Per Second | 每秒浮点运算次数；T=10¹²；Exa=10¹⁸ |
| **nm** | nanometer | 纳米：制程节点尺寸 |
| **mm²** | square millimeter | 芯片面积单位（Cerebras WSE-2 达 46,225 mm²） |
| **WSE** | Wafer-Scale Engine | 晶圆级引擎（Cerebras 的整晶圆芯片产品线） |

### A.6 人名与历史

| 名称 | 说明 |
|---|---|
| **John von Neumann**（冯·诺依曼） | 1946 年与 Burks、Goldstein 合著计算机逻辑设计论文；提出计算机 = 计算 + 通信 + 存储 三组件 |
| **George Boole**（布尔） | 1847《The Mathematical Analysis of Logic》，布尔代数奠基人 |
| **Richard Hamming** | 1962《Numerical Methods for Scientists and Engineers》："The purpose of computing is insight"；纠错码（Hamming 码/汉明距离）之父 |
| **Richard Feynman**（费曼） | 1959 演讲《There's Plenty of Room at the Bottom》：原子尺度天地广阔 |
| **Gordon Moore**（摩尔） | 1965 年论文提出「集成电路元件数约每两年翻番」，后称摩尔定律；Intel 联合创始人 |
| **Onur Mutlu** | 本课程主讲，ETH Zürich 教授，SAFARI 组长，研究领域涵盖体系结构、内存系统、硬件安全、生物信息学 |

### A.7 其他高频术语

| 术语 | 含义 |
|---|---|
| **Abstraction（抽象）** | 隐藏下层细节、只暴露必要接口的设计思想（transistor as a switch 即本课第一例） |
| **Trade-off（权衡）** | 设计中优点与代价的量化比较，本课程强调的核心能力 |
| **Truth table（真值表）** | 列出电路对所有输入组合输出的表 |
| **Noise margin（噪声容限）** | 逻辑 0/1 电平之间可容忍噪声的电压区间；电压越低容限越小 |
| **Pull-up / Pull-down（上拉/下拉）** | 把输出拉向高/低电平；pMOS 善上拉、nMOS 善下拉 |
| **Short circuit / Floating（短路/浮空）** | CMOS 门两种错误态：双网络通/双网络断 |
| **Systolic array（脉动阵列）** | 数据在规则排布的处理单元阵列中「脉动」流动的架构（TPU 基础） |
| **Speculative execution（推测执行）** | 在确认需要之前先行执行；分支预测的基础（教授以「Last Time Prediction」类比预告） |
| **Heterogeneity（异构性）** | 单一系统内混合多种类型计算/存储单元的现代设计趋势 |
| **Moore's Law（摩尔定律）** | 集成电路晶体管数约每两年翻倍的经验规律 |
| **Yield（良率）** | 芯片制造中合格芯片的比例；大芯片良率问题严峻（晶圆级芯片靠片内冗余绕行坏区） |
| **Cross-layer design（跨层设计）** | 从算法到器件跨转换层级协同优化，本讲反复强调的公理 |

---

## 附录 B：本讲引用文献与资源

1. Burks, A. W., Goldstine, H. H., von Neumann, J. "Preliminary Discussion of the Logical Design of an Electronic Computing Instrument," 1946.
2. Hamming, R. W. *Numerical Methods for Scientists and Engineers*, 1962.
3. Boole, G. *The Mathematical Analysis of Logic*, 1847.
4. Moore, G. E. "Cramming more components onto integrated circuits," *Electronics Magazine*, 1965.
5. Feynman, R. "There's Plenty of Room at the Bottom," 1959.
6. Jouppi, N. et al. "In-Datacenter Performance Analysis of a Tensor Processing Unit," ISCA 2017.
7. Mutlu, O. et al. "A Modern Primer on Processing in Memory," arXiv:2012.03112, 2020.
8. Mutlu, O. et al. "Accelerating Genome Analysis: A Primer on an Ongoing Journey," *IEEE Micro*, 2020.
9. 课程主页：https://safari.ethz.ch/ddca/spring2025/
10. 讲座录像（Onur Mutlu Lectures）：https://www.youtube.com/onurmutlulectures

---

## 小结

计算机体系结构是从电子到问题求解的**转换层级**上的科学与艺术；本课程沿层级自底向上——**晶体管（开关）→ 逻辑门（布尔函数）→ 组合/时序逻辑 → 微架构 → ISA → 系统**——讲透现代计算机的构建原理；核心方法论是**跨层设计与权衡分析**。第一块基石已经就位：nMOS 善下拉、pMOS 善上拉，互补成 CMOS，反相器即由此而来。

# Task2 学习笔记：装个 Happy Figure Skill，试着画出人生第一张科研图

- **任务**：安装并使用 Happy Figure Skill 生成第一张科研图；用同一个 Prompt 在 Nano、Qwen、GPT 里都跑一遍，看看效果有啥不一样
- **用的素材**：找了一篇论文的摘要（Abstract）

---

## 一、Skill 的作用

**只负责写 prompt（提示词），不会真的帮你出图**。

流程：把论文里的文字（摘要、方法段、图注啥的）输入给它，它会分析这段内容，然后输出一大段详细的英文/中文提示词，再拿这段提示词去 GPT、Nano、Qwen 这种真正能画图的工具里生成图片。
## 二、完整流程

### 步骤 1：先找一段摘要

把论文的 **摘要** 贴给 Claude。

```
Low-dose computed tomography (LDCT) and low-dose positron emission tomography (LDPET) are pivotal for
minimizing radiation risks in clinical practice, yet they inherently suffer from noise-induced image
degradation. Although deep learning has advanced low-dose reconstruction, existing methods often lack
adaptability across heterogeneous datasets and modalities due to severe domain shifts and rigid model
architectures. To address these challenges, we propose FADFNet, a Fine-tunable and Adaptive
Decomposition-Fusion Network designed for robust cross-domain reconstruction. Predicated on a
frequency-aware paradigm, the proposed framework incorporates a Wavelet Transform-based Decomposition
Module to explicitly disentangle the input into low-frequency structural components and high-frequency
textural details. These components are processed by dual-branch experts equipped with a Context-Aware
Spatial-Channel Modulation mechanism, which leverages structural priors to guide precise texture recovery.
Subsequently, a Frequency Domain-based Feature Pyramid Fusion Module progressively integrates multi-scale
features via global spectral attention to ensure comprehensive information synthesis. Furthermore, we
introduce a parameter-efficient fine-tuning strategy that facilitates lightweight adaptation to unseen
scanner domains by exclusively updating the modulation and fusion modules while freezing the pre-trained
backbone. Extensive experiments on four LDCT datasets and four LDPET scenarios demonstrate the superiority
of FADFNet over state-of-the-art methods. Quantitative results reveal that FADFNet achieves optimal signal
fidelity and perceptual quality with significantly reduced computational overhead compared to generative
approaches. Blind clinical evaluations further confirm that our method yields reconstruction quality
comparable to full-dose reference images, substantiating its potential for reliable deployment in diverse
clinical environments. The source code is available at FADFNet.
```


### 步骤 2：把摘要输给 Claude

Claude 看到是论文摘要+想画图的意图，就会去调用 `happy-figure-skill`。
```

- 研究主题：面向低剂量 CT（LDCT）与低剂量 PET（LDPET）的深度学习图像重建/去噪
- 领域判断：计算机科学 / 深度学习方法论文（模型架构图），不属于生物医学机制图范畴——图中不需要画生物实体，而是画网络模块
- 选用片段：整段摘要中的方法部分 —— Wavelet Transform-based Decomposition Module（小波分解模块）→ 双分支专家（低频结构 / 高频纹理）+ Context-Aware Spatial-Channel Modulation（CASCM）→ Frequency Domain-based Feature Pyramid Fusion Module（频域特征金字塔融合，含 global spectral attention）→ 参数高效微调（冻结 backbone，只更新 modulation + fusion 模块，适配新扫描仪域）
- 候选图类型：模型架构图 / Method Pipeline（Parallel/Dual-Stream 布局，因为核心是"双分支专家"结构）
- 绘图模型：默认采用 gpt-image-2 / 强文字渲染模型友好策略（可读性较丰富的受控标签）
- 图中文字语言：论文是英文、面向国际期刊/会议（IEEE TMI / MICCAI 类），最终 prompt 用英文撰写，图中标签用英文

出图预期确认

1. NeurIPS/ICML/ICLR + Strict Conference Paper Figure（推荐）—— 白底、克制、Soft Tech & Scientific Pastels，圆角模块+张量堆叠，适合直接当正文 Fig.1 架构图用，最稳妥
2. NeurIPS/ICML/ICLR + Premium Academic Graphical Abstract —— 同样的架构逻辑，但加入柔和分层面板、精修材质、更强视觉中心，适合项目主页/汇报/教学展示，视觉更"出彩"
3. Research Presentation / Technical Whitepaper Overview —— 更偏汇报讲解风格，图标更直观，适合课题汇报 PPT 首页

选用依据

使用了摘要中方法部分的全部结构信息（小波分解、双分支专家+CASCM、频域特征金字塔融合+全局谱注意力、参数高效微调策略），未使用实验结果数值（避免编造图表数据）。

```

它内部大概做了这几件事：

1. **先读懂论文**：这篇是讲什么的、属于哪个学科
2. **判断怎么画**：
   - 先分清是计算机/机器学习方向，还是材料化学，还是生物医学——不同学科画风完全不一样
   - 再分清两件事：这篇论文该按哪个"圈子"的画法来画（比如 CS 论文该按 NeurIPS 风格还是按 KDD 风格），以及最后想要的是"正儿八经的论文插图"还是"好看但没那么正式的宣传图"
3. **该问我的地方会来问我**（只问会明显影响结果的）：
   - 想画技术路线图、机理图，还是模型架构图
   - 摘要里哪部分重点画
   - 图里的字用中文还是英文
### 步骤 3：选方向

Claude 判断出这篇摘要其实是 **计算机方向的模型架构图**（虽然听起来是医学影像，但真正要画的是网络里的一个个模块，不是画细胞、器官这种生物图），然后给了我 3 个候选方向：

1. NeurIPS/ICML/ICLR 风格 + 严格论文正文图（推荐，白底、比较克制，适合放论文 Fig.1）
2. NeurIPS/ICML/ICLR 风格 + 高级图形摘要（更有质感，适合做项目主页或者汇报用）
3. 偏汇报/技术白皮书的展示风格

```
选择：1（NeurIPS/ICML/ICLR + 严格论文正文图）
为什么选这个：这篇摘要主要是在讲模型结构（小波分解 -> 两个分支的专家模块 -> 频域金字塔融合 -> 一个轻量微调策略），
第一次出图我更想先看看"结构画得对不对"，所以先选朴素克制的正文图风格，不追求好看。
```

### 步骤 4：拿到一大段最终提示词

Claude 最后给了我一段完整的英文 prompt（因为论文本身是英文的、面向国际期刊，所以 prompt 和图里的标签都用英文，这个我一开始还以为要用中文，后来才明白是跟着论文语言走）。这段 prompt 里还专门写了一句"图里只能出现下面列出的这些文字"，防止绘图模型乱加字。
```
Generate a professional academic architecture diagram in NeurIPS/ICML/ICLR-style deep learning research figure format, Strict Conference Paper Figure treatment.

[Style & Meta-Instructions]
High-fidelity computer science research schematic. Soft Tech & Scientific Pastels aesthetic: clean white background, distinct rounded-rectangle module boundaries, precise data-flow arrows, restrained flat vector graphics with minimal depth, controlled labels. Use very light desaturated pastel zone fills (about 10-15% opacity) to group stages: pale blue/ice for the low-frequency structural branch, pale peach/warm for the high-frequency texture branch, mint/sage for the fusion stage. Trainable/active modules use medium-saturation warm tones; frozen/static elements use cool gray or ice blue. Reserve the strongest saturation for the final reconstructed output. No photorealism, no heavy 3D, no glossy marketing style, no Nature/Science/Cell biomedical illustration style.

[LAYOUT CONFIGURATION]
* Selected Layout: Linear Pipeline (left to right) with a Parallel/Dual-Stream sub-section in the middle for the two frequency branches, plus a small inset callout box at the bottom for the fine-tuning strategy.
* Content Community: NeurIPS / ICML / ICLR deep learning architecture figure.
* Composition Logic: input enters a decomposition module, splits into two parallel expert branches modulated by a cross-branch mechanism, then recombines through a fusion module into the output; a separate inset below shows which modules are frozen vs. fine-tuned.
* Color Palette: professional pastel palette, low saturation, consistent module shapes (rounded rectangles for processing modules, stacked flat grids/cuboids for feature tensors, a funnel/pyramid shape for multi-scale fusion).

[ZONE 1: LEFT - Input]
* Container: rounded rectangle labeled input image icon (simple grid/matrix representing a scan slice).
* Visual Structure: a single flat grid icon representing a noisy low-dose scan, feeding one arrow rightward.
* Key Text Labels: "Low-Dose CT / PET Input"

[ZONE 2: LEFT-CENTER - Decomposition]
* Container: rounded rectangle module.
* Visual Structure: the input arrow enters one box and splits into two output arrows (upper and lower), visually depicted as a wavelet-like split icon (small waveform splitting into a smooth low-frequency curve and a jagged high-frequency curve).
* Key Text Labels: "Wavelet Transform-based Decomposition Module"

[ZONE 3: CENTER - Dual-Branch Experts, Parallel/Dual-Stream]
* Container: two horizontally stacked rounded-rectangle lanes (upper lane in pale blue/ice, lower lane in pale peach/warm), connected by short bidirectional cross-arrows between them.
* Visual Structure: upper lane contains a tensor-stack icon labeled as the structural expert; lower lane contains a tensor-stack icon labeled as the texture expert; a small modulation icon (gear/cross-arrow symbol) sits between the two lanes where cross-branch guidance arrows connect.
* Key Text Labels: "Low-Frequency Structural Expert", "High-Frequency Texture Expert", "Context-Aware Spatial-Channel Modulation"

[ZONE 4: RIGHT-CENTER - Fusion]
* Container: rounded rectangle shaped like a funnel/pyramid, mint/sage fill.
* Visual Structure: both branch outputs converge into a pyramid-shaped multi-scale fusion icon (stacked flat grids of decreasing size), with a small radiating-lines icon representing global attention placed at the pyramid apex.
* Key Text Labels: "Frequency Domain Feature Pyramid Fusion Module", "Global Spectral Attention"

[ZONE 5: RIGHT - Output]
* Container: rounded rectangle.
* Visual Structure: a single clean flat grid icon representing the reconstructed image, visually cleaner/sharper than the Zone 1 icon, with one incoming arrow from the fusion module.
* Key Text Labels: "Reconstructed Output"

[ZONE 6: BOTTOM INSET - Fine-tuning Strategy]
* Container: a horizontally elongated rounded rectangle placed below Zones 2-4, connected by dashed vertical lines pointing up to the Decomposition, Modulation, and Fusion modules.
* Visual Structure: a simple lock icon labeled as the frozen backbone in cool gray, next to an unlocked/highlighted icon labeled as the trainable modules in a warm accent color, with a small arrow pointing to a new-domain icon (a differently shaped grid representing a new scanner).
* Key Text Labels: "Frozen Pre-trained Backbone", "Trainable Modulation & Fusion Modules", "New Scanner Domain Adaptation"

[CONNECTIONS]
1. Solid gray/black arrow: Input -> Wavelet Decomposition Module.
2. Two solid arrows diverging from the Decomposition Module: one up into the Low-Frequency Structural Expert lane, one down into the High-Frequency Texture Expert lane.
3. Short bidirectional solid arrows between the two expert lanes through the Context-Aware Spatial-Channel Modulation icon, indicating structural priors guiding texture recovery.
4. Two solid arrows converging from both expert lanes into the Frequency Domain Feature Pyramid Fusion Module.
5. Solid arrow: Fusion Module -> Reconstructed Output.
6. Dashed gray arrows from the bottom inset pointing upward to the Modulation and Fusion modules only (not to the Decomposition module core, not to the expert backbones), indicating which parts are updated during fine-tuning.

Critical text constraints:
All visible text in the figure must use only the following exact English labels:
1. "Low-Dose CT / PET Input"
2. "Wavelet Transform-based Decomposition Module"
3. "Low-Frequency Structural Expert"
4. "High-Frequency Texture Expert"
5. "Context-Aware Spatial-Channel Modulation"
6. "Frequency Domain Feature Pyramid Fusion Module"
7. "Global Spectral Attention"
8. "Reconstructed Output"
9. "Frozen Pre-trained Backbone"
10. "Trainable Modulation & Fusion Modules"
11. "New Scanner Domain Adaptation"

Do not render any title, legend, paragraph, footnote, random text, or structural field outside this list. Internal layout headings such as "ZONE", "LAYOUT CONFIGURATION", or "Container" are for prompt organization only and must not appear as visible text inside the rendered figure.
```
整段 prompt 大概分成 6 块：

1. 输入：低剂量 CT/PET 图像
2. 小波分解模块：把输入拆成"低频结构"和"高频纹理"两部分
3. 双分支专家：一个专门处理结构、一个专门处理纹理，中间还有个叫 Context-Aware Spatial-Channel Modulation 的模块负责让两边互相"通气"
4. 频域特征金字塔融合模块：把多个尺度的特征用一种叫 global spectral attention 的机制融合起来
5. 输出：重建后的图像
6. 图最下面单独画了一块：说明这个方法用了参数高效微调——大部分参数是冻住不动的，只有"调制模块"和"融合模块"这两块会被继续训练，用来适应新的扫描仪


### 步骤 5：拿着这段 prompt 去真正的画图工具里出图

把同一段 prompt 分别复制粘贴到三个地方生成图片：

- GPT：用 ChatGPT（GPT-4o/GPT-image）→ `chatgpt17f20cf3-77c8-4c70-aee6-484aee3fac25.png`
- Nano：用 Google Gemini（也就是 Nano Banana）→ `Gemini_Generated_Image_56qb6e56qb6e56qb.png`
- Qwen：用 Qwen Chat（chat.qwen.ai 里的图像生成）→ `qwen178422024101b2.png`


### 步骤 6：三个平台对比

用一模一样的 prompt，在三个地方各出一张图，然后对比差别：

| 平台                         | 出图结果                                                    | 我看出来的差异                                                                                                                                                                                                                        |
| -------------------------- | ------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| GPT（GPT-image）             | ![GPT](chatgpt17f20cf3-77c8-4c70-aee6-484aee3fac25.png) | **画得最规矩**：prompt 里要求的 6 块内容全都在，文字标签跟我给的清单一字不差，没有乱加东西。最下面那块"哪些模块被冻住、哪些在微调"的虚线箭头也指得挺准，跟摘要里说的意思对得上。配色分区（蓝/橙/绿）看着很清楚，白底、不花哨，最像我一开始选的"严格论文正文图"风格。三张里我觉得这张综合最好。                                                                                       |
| Nano（Gemini / Nano Banana） | ![Nano](Gemini_Generated_Image_56qb6e56qb6e56qb.png)    | 结构基本对，但是有个小问题：**"Frequency Domain Feature Pyramid Fusion Module" 这行字被写了两遍**（绿色那块的上面和里面各出现一次），感觉是它"复读"了一下，这算是文字渲染的小翻车。输出图那块也画得比较简单，就是个纯色方块网格，没有像 GPT 那样跟输入图长得有点像（都是那种低剂量扫描片的质感）。整体看着比 GPT 那张更挤一点。                                              |
| Qwen（Qwen-Image）           | ![Qwen](qwen178422024101b2.png)                         | 文字这块反而是三个里写得最准的，没有重复，箭头连接也对。但是**风格跑偏了**：背景带了点纸张纹理，方块还带点阴影和光泽，看着更像是要求里说的"高级图形摘要"，而不是我选的那个"严格朴素的论文正文图"。说明 Qwen 对"别加材质、越朴素越好"这种反着说的要求，没那么听话。 |

总结一下三个平台的感觉：
- **文字写得准不准**：GPT 和 Qwen 差不多，都挺好；Nano 差一点，出现了重复文字。
- **结构画得对不对**：三个都基本还原了摘要里说的模块和连接关系，GPT 在"哪些模块被冻住、哪些在微调"这个细节上还原得最准。
- **风格是不是我要的那种朴素正文图**：GPT 最像；Nano 还行；Qwen 明显跑偏成了更有质感的图形摘要，没完全听话。
- **要不要再改一遍 prompt**：Nano 那张我应该再让它生成一次，或者在 prompt 里加一句"每个标签只能出现一次"；Qwen 那张我需要在 prompt 里更狠地强调"不要纹理、不要阴影、纯色平面"，压一压它自己的审美偏好。

第一次做这种"论文 -> prompt -> 出图"的完整流程，最大的感受是：同一句话喂给三个不同的模型，输出差别较大，尤其是对"风格要求"这种比较抽象的指令，以后如果要出正式的图，应该多平台跑一遍、挑一张最优解的。

## 三、绘图工具入口（备查）

- Nano（Gemini / Nano Banana）：https://gemini.google.com/
- Qwen（Qwen Chat 图像生成，比阿里云百炼那个开发者控制台好用多了，直接贴 prompt 就能出图）：https://chat.qwen.ai/
- GPT（ChatGPT，GPT-4o/GPT-image 现在已经是默认自带的图像生成能力）：https://chatgpt.com/

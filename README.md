# MiniMax-M4 技术报告 · 大模型零基础互动课 · LLM Interactive Tutorial

把 MiniMax 发布的《MiniMax-M4: Scaling Model Intelligence Under Compute Constraints》技术报告，改写成一份面向零基础读者的中文互动教程。全文 10 节小课，每节先讲一个大语言模型的基础概念，再看 M4 是怎么做的，最后配一个能在浏览器里亲手操作的小实验。

**English:** An interactive, beginner-friendly Chinese tutorial that uses the MiniMax-M4 technical report to teach how large language models work: next-token prediction, attention and the KV cache, sparse attention (MSA2), Mixture-of-Experts, multimodal tokens, the pre-/mid-/post-training pipeline, reinforcement learning with verifiers, multi-teacher on-policy distillation, quantization and speculative decoding, and benchmark results. It is a single static HTML page with no build step.

- **在线阅读 / Live site**：<https://xpengzxp.github.io/minimax-m4-llm-tutorial-zh/>
- 仓库：<https://github.com/xpengzxp/minimax-m4-llm-tutorial-zh>
- 入口：仓库根目录的 [`index.html`](index.html)

## 原始技术报告 / Original report

- **MiniMax-M4 官方仓库（技术报告）**：<https://github.com/MiniMax-AI/MiniMax-M4>
- 报告中密码分析实验的验证脚本与产物：<https://github.com/MiniMax-AI/Research>
- MiniMax 官方博客介绍：<https://minimax.io/blog/m4>

> 非官方学习材料，与 MiniMax 公司无关联。原报告版权属于 MiniMax，PDF 不放进仓库，请到上面的官方仓库阅读或下载。按 MiniMax 的说法，M4 的模型权重会稍后发布。

## 怎么阅读

整个教程只有一个 `index.html`，没有构建步骤。

- **在线阅读**：<https://xpengzxp.github.io/minimax-m4-llm-tutorial-zh/>，由 GitHub Pages 从 `main` 分支根目录部署。
- **直接打开**：下载后双击 `index.html` 即可。
- **本地起服务**（推荐）：

  ```bash
  git clone https://github.com/xpengzxp/minimax-m4-llm-tutorial-zh.git
  cd minimax-m4-llm-tutorial-zh
  python3 -m http.server 8765
  ```

  然后在浏览器打开 <http://localhost:8765/>。
- 字体从 Google Fonts 加载，需要联网；断网时会退回系统字体，功能不受影响。
- 支持浅色和深色（跟随系统），手机和电脑都能看。

## 课程目录

| 课 | 主题 | 互动实验 |
|---|---|---|
| 1 | 模型其实只会一件事：猜下一个词 | 亲手接龙，调温度和 top-p |
| 2 | 注意力与 KV 缓存 | 点词看注意力分布；拖动对话长度算 KV 缓存大小 |
| 3 | 稀疏注意力 MSA2 | 看“目录员”挑中哪 2,048 个词元；各家稀疏注意力内核速度对比 |
| 4 | 混合专家 MoE | 偏置式负载均衡模拟 |
| 5 | 看图看视频：多模态 | 输入分辨率和帧数，算视觉词元数量 |
| 6 | 训练三部曲：预训练、中训练、后训练 | 逐站查看上下文长度和训练内容 |
| 7 | 强化学习与可验证任务 | 当审核员判断误放 / 误杀；效率奖惩计算器；推理强度曲线 |
| 8 | 28 个领域专家与多老师在线蒸馏 | 专家分布；老师逐词元打分与截断 |
| 9 | 量化、推测解码与硬件 | 比特格式与 FP4 块量化；推测解码分步演示；950DT 与 GB300 对比 |
| 10 | 成绩单与局限 | 30 项基准逐项对比；真实任务案例 |

页面末尾还有 7 道题的小测验和可搜索的术语表。正文里带虚线的术语点一下就有解释。

## 数据说明

- 页面里的模型参数、训练配比、基准成绩、硬件对比等数字均来自报告原文（主要是 §2–§7、表 1、表 2、图 1、图 6、图 28）。
- 标注“示意”或“示例”的数值（接龙概率、注意力权重、专家负载模拟、奖励计算器参数、老师打分等）是为了演示原理而编写的，不是 M4 的真实输出。
- 报告中各模型的评测来源和框架不完全一致，细节见报告附录 B。

## 目录结构

```
minimax-m4-llm-tutorial-zh/
├── index.html   整个教程（样式、脚本、数据都在这一个文件里）
├── README.md    本文件
├── LICENSE      MIT 许可证
└── .nojekyll    让 GitHub Pages 直接按静态文件发布
```

## 许可证

教程页面的代码与文字以 [MIT 许可证](LICENSE) 发布。报告中的事实与数据归原作者所有，引用时请注明出处：MiniMax,《MiniMax-M4: Scaling Model Intelligence Under Compute Constraints》, 2026，<https://github.com/MiniMax-AI/MiniMax-M4>。

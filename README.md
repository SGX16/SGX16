# 你好，我是 SGX16

福州大学 · 人工智能本科 · 2028 届

我在做多模态应用和本地检索，也用 ROS 2 跑过激光雷达目标检测。我喜欢从一个具体的错误往回查。比如，搜索明明找到了正确笔记，为什么用户却看不到？同一辆车连续出现三帧，为什么偏偏漏掉中间那一帧？

<p>
  <a href="https://github.com/SGX16/SGX16/blob/main/notes/retrieval.md"><img width="49%" src="https://raw.githubusercontent.com/SGX16/SGX16/main/assets/study-408.png" alt="研知 408 本地学习助手，点击查看检索实验"></a>
  <a href="https://github.com/SGX16/SGX16/blob/main/notes/lidar.md"><img width="49%" src="https://raw.githubusercontent.com/SGX16/SGX16/main/assets/frame-138.png" alt="KITTI 第 138 帧，红框是漏检车辆，点击查看排查记录"></a>
</p>

**[研知 408 · 第五名为什么看不见？](https://github.com/SGX16/SGX16/blob/main/notes/retrieval.md)**　·　**[点云检测 · 第 138 帧漏了哪辆车？](https://github.com/SGX16/SGX16/blob/main/notes/lidar.md)**

## 可以直接看代码的项目

**[皮肤健康科普助手](https://github.com/SGX16/skin-health-agent)**　·　[多轮对话代码](https://github.com/SGX16/skin-health-agent/blob/master/app.py)

用 Gradio 把图片、语音和文字接到同一个对话界面。FunASR 先转写中文语音，Qwen3-VL 再结合图片回答。纯文字追问沿用上一张图，换图后只保留新图和历史文字。这样能限制显存占用，也意味着模型无法直接比较两张原图。仅作科普演示。

**[药材烘干模型](https://github.com/SGX16/cumorcm-2026-a/tree/main/solution)**　·　[求解器](https://github.com/SGX16/cumorcm-2026-a/blob/main/solution/solver.py) · [验证脚本](https://github.com/SGX16/cumorcm-2026-a/blob/main/solution/verify.py)

药材失水时，半径也在缩小。忽略这个变化，会怎样影响预计烘干时间？在数模竞赛中，我参与建立温度与水分变化的耦合模型，负责论文撰写和部分计算代码。链接里整理了这道题的公开解法与图表。

## 实验与作品

| 方向 | 实践记录 |
| --- | --- |
| 多模态学习 | [增加音频和视觉信息后，情感预测更准了吗？](https://github.com/SGX16/SGX16/blob/main/notes/experiments.md#mosi) |
| 游戏测试 | [《明日停课》双路门锁：16 种组合，放错了还能重试吗？](https://github.com/SGX16/SGX16/blob/main/notes/door.md) |
| 回归与控制 | [混凝土坍落度预测、PID 参数优化](https://github.com/SGX16/SGX16/blob/main/notes/experiments.md#models) |
| 数据与系统 | [Hadoop、Spark、Linux 进程通信和餐饮多智能体工作流](https://github.com/SGX16/SGX16/blob/main/notes/experiments.md#systems) |

**全国大学生数学建模竞赛**　2026 年 A 题「药材的烘干问题」赛区一等奖 · 2025 年 B 题「碳化硅外延层厚度的确定」赛区二等奖

我在寻找 **AI 应用开发、模型评测和软件测试** 方向的实习机会。

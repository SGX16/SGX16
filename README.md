# 你好，我是 SGX16

福州大学 · 人工智能本科 · 2028 届　｜　关注 AI 应用开发、模型评测和软件测试

我喜欢从一次失败的预测开始排查。比如，检索已经找到了正确笔记，为什么页面上看不到？同一辆车连续出现三帧，为什么偏偏漏掉中间那一帧？

<p>
  <a href="https://github.com/SGX16/yanzhi-408"><img width="49%" src="https://raw.githubusercontent.com/SGX16/SGX16/main/assets/study-408.png" alt="研知 408 本地学习助手，点击查看源码"></a>
  <a href="https://github.com/SGX16/centerpoint-kitti-ros2"><img width="49%" src="https://raw.githubusercontent.com/SGX16/SGX16/main/assets/frame-138.png" alt="KITTI Raw 第 138 帧，红框是漏检车辆，点击查看源码"></a>
</p>

## 三个值得先看的项目

**[研知 408](https://github.com/SGX16/yanzhi-408)**　·　FastAPI、BM25、BGE、RRF  
我用 20 道自编题比较本地笔记检索方法。混合检索有 19 道首位命中，20 道都在前五条中命中。另用一组口语化问题排查页面只展示四条时的漏检。[看第 5 名的排查过程](https://github.com/SGX16/SGX16/blob/main/notes/retrieval.md)

**[CenterPoint 点云检测](https://github.com/SGX16/centerpoint-kitti-ros2)**　·　ROS 2、ONNX Runtime  
在 CPU 上回放 30 帧 KITTI Raw 点云，逐帧核对预测框和标注，比较置信度阈值变化对漏检的影响。[看第 138 帧](https://github.com/SGX16/SGX16/blob/main/notes/lidar.md)

**[多模态情感预测](https://github.com/SGX16/mosi-gated-fusion)**　·　PyTorch、CMU-MOSI  
用三组随机种子对照十种配置。门控融合比三路等权融合的平均绝对误差低约 10.5%，但仍略高于纯文本模型。[看消融结果](https://github.com/SGX16/SGX16/blob/main/notes/experiments.md#mosi)

## 更多实践

| 方向 | 项目源码 |
| --- | --- |
| AI 应用 | [图像、语音与多轮对话的皮肤健康科普助手](https://github.com/SGX16/skin-health-agent) |
| 图像分类 | [从感知机到 MNIST](https://github.com/SGX16/mnist-mlp-labs) · [CIFAR-10 与 Grad-CAM](https://github.com/SGX16/cifar10-cnn-visualization) |
| 建模与仿真 | [药材烘干模型](https://github.com/SGX16/cumorcm-2026-a/tree/main/solution) · [测向定位与路径规划](https://github.com/SGX16/bearing-path-sim) · [MATLAB 智能控制](https://github.com/SGX16/intelligent-control-matlab) |
| 机器学习 | [混凝土坍落度预测](https://github.com/SGX16/slump-regression) · [发电功率回归](https://github.com/SGX16/power-plant-regression) · [手写 ID3 分类树](https://github.com/SGX16/id3-categorical-tree) |
| 系统与硬件 | [Linux 进程通信](https://github.com/SGX16/linux-ipc-labs) · [Hadoop、Hive 与 Spark](https://github.com/SGX16/hadoop-spark-labs) · [八位 ReLU 与串口测试](https://github.com/SGX16/relu8-verilog) |
| 游戏与测试 | [《明日停课》校园解谜模组](https://github.com/SGX16/night36-campus) · [《明日停课》双路门锁的 20 项检查](https://github.com/SGX16/campus-door-tests) |
| 建模与交互 | [Blender 旗山校园沙盘](https://github.com/SGX16/fzu-campus-blender) · [步步安助行器建模](https://github.com/SGX16/bubuan-blender) · [《发条》交互原型](https://github.com/SGX16/windup-interaction) |

<p>
  <a href="https://github.com/SGX16/fzu-campus-blender"><img width="49%" src="https://raw.githubusercontent.com/SGX16/fzu-campus-blender/main/docs/main.png" alt="旗山校区生活区沙盘渲染图"></a>
  <a href="https://github.com/SGX16/windup-interaction"><img width="49%" src="https://raw.githubusercontent.com/SGX16/windup-interaction/main/preview.png" alt="发条，写下一件事后拖动齿轮"></a>
</p>

**全国大学生数学建模竞赛**　2026 年 A 题「药材的烘干问题」赛区一等奖 · 2025 年 B 题「碳化硅外延层厚度的确定」赛区二等奖

我在寻找 **AI 应用开发、模型评测和软件测试** 方向的实习机会。

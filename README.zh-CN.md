## Qi Zhong · 深圳大学

我在深圳大学读生命科学。我想知道，动物发育和再生时，细胞怎么知道自己该分化成什么？下面两个工具来自我在扁形动物研究中遇到的两个具体问题。[English](README.md)

### [Nutus](https://github.com/Ethereaty/Nutus) · 几乎没挪位置，身体动了多少？

我在培养和拍摄淡水涡虫时发现，涡虫可以蜷起再伸直，身体中心却几乎没动。为了记录这些动作，我开发了 Nutus，在追踪位置的同时逐帧提取轮廓和中线。

<a href="https://github.com/Ethereaty/Nutus"><img src="assets/bending.gif" width="720" alt="合成录像中，蓝点标出形心，曲线随身体弯曲而下降。"></a>

在这段**合成演示**里，蓝点表示形心。曲线表示中线两端的直线距离与沿中线量得的长度之比，身体越弯，比值越小。

[查看测量方法](https://github.com/Ethereaty/Nutus/blob/main/QUICKSTART.zh.md) · [动物研究与测量局限](https://github.com/Ethereaty/Nutus/blob/main/CAPABILITIES.md)

### [Arkhe](https://github.com/Ethereaty/Arkhe) · 同一批序列，为什么建出了不同的树？

参与海生扁形动物分类研究时，我开发了 Arkhe，方便从系统树的每个末端查回对应的 DNA 记录。记录软件版本也帮我找到了两次建树时的一个差异。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/contrast-zh-dark.svg">
  <img src="assets/contrast-zh-light.svg" width="720" alt="两次建树分别使用 3516 和 3517 个位点，橙色标出发生变化的分支。">
</picture>

用同样的 **20 条公开序列**，两个版本的 ClipKIT 对 28S 比对中的一列做了不同的取舍。两棵树有一个分支不同，两种分法的支持率都偏低，仍无法据此确定 *Echinoplana* 的系统位置。

[对照两次运行](https://github.com/Ethereaty/Arkhe/blob/main/docs/readme-example/README.md#compare-the-two-runs) · [从一个末端查回四条记录](https://github.com/Ethereaty/Arkhe/blob/main/docs/readme-example/README.md#trace-the-highlighted-tip)

两个工具的开发都使用了 AI 辅助编程。

Welcome to the LLM-operator-learning-path wiki!

# LLM-learning-path
## 基本原则
目标明确，步骤具体、可实现，时间周期可预计  
学习步骤：开放式资料搜索 --> 概览+资料筛选 --> 粗读+概念学习 --> 重点精读+掌握实现细节
## 学习目标
1. 理解大语言模型核心结构
2. 理解大语言模型核心结构到算子的映射
3. 理解核心算子实现
4. 理解算子开发及优化核心概念、方法
## 步骤拆解
### Step 1.大语言模型核心架构学习
要求理解主流LLM核心概念和结构，主要目标是理解模型结构到算子层面的映射。
重点掌握transformer、attention、MHA、GQA、MQA、MOE概念及结构。

**The Illustrated Transformer/GPT – Jay Alammar:**  
https://jalammar.github.io/illustrated-transformer/  
https://jalammar.github.io/illustrated-gpt2/  

**Transformer模型详解- 知乎:**  
https://zhuanlan.zhihu.com/p/338817680  
https://zhuanlan.zhihu.com/p/675569052  
https://zhuanlan.zhihu.com/p/25823976177  

**一文看懂 Attention - 知乎:**  
https://zhuanlan.zhihu.com/p/91839581  

**Transfomer原始论文:**  
Attention is all you need: [1706.03762](https://arxiv.org/pdf/1706.03762)  

**MOE:**  
https://zhuanlan.zhihu.com/p/680190127  
https://zhuanlan.zhihu.com/p/1987208541124202922  
https://zhuanlan.zhihu.com/p/674698482  
https://zhuanlan.zhihu.com/p/674162664  

### Step 2.LLM核心算子学习  
熟悉LLM结构对应的核心算子，理解核心算子原理与实现。 
**算子映射：**  
https://zhuanlan.zhihu.com/p/82041291421  

**注意力机制:**  
https://www.zhihu.com/question/611236756/answer/3132304304(详细介绍FA背景和步骤)  
https://zhuanlan.zhihu.com/p/669926191(详细介绍FA背景和步骤)  
https://zhuanlan.zhihu.com/p/668888063(FA overall)  
https://zhuanlan.zhihu.com/p/5078640012(online softmax)  
https://zhuanlan.zhihu.com/p/663932651(FA v1)  
https://zhuanlan.zhihu.com/p/670085985(FA v2)   
FA原始论文:  
[2205.14135](https://arxiv.org/pdf/2205.14135)  
https://tridao.me/publications/flash2/flash2.pdf  
FA相关文章:  
https://courses.cs.washington.edu/courses/cse599m/23sp/notes/flashattn.pdf  

**KV cache update: **  
https://zhuanlan.zhihu.com/p/662498827  

**位置编码：**  
RoPE（主流）, sincos, Alibi  
https://zhuanlan.zhihu.com/p/454482273  
https://zhuanlan.zhihu.com/p/1950727294072108401   
RoPE原始论文：https://arxiv.org/pdf/2104.09864

**前馈网络:**  
FFN = Linear + 激活函数  
https://zhuanlan.zhihu.com/p/1891081572305846495  
https://zhuanlan.zhihu.com/p/1931517463117436795  

**归一化:**  
RMS Norm, Layer Norm  

**激活:**  
GELU, SiLU, Swish  

**融合算子:**  
FUSED MOE：https://zhuanlan.zhihu.com/p/1991559229765599266  

**集合通通：**  
All gather, all reduce  
https://zhuanlan.zhihu.com/p/493092647  
https://zhuanlan.zhihu.com/p/1912515046111699263  

### Step 3.算子开发核心概念、方法
**MX精度：**   
https://zhuanlan.zhihu.com/p/1895519138824319028  
https://zhuanlan.zhihu.com/p/705420505  

**计算切分**  
https://zhuanlan.zhihu.com/p/1904506837543420662  
https://zhuanlan.zhihu.com/p/1937449564509545940  
### Step 3.知识拓展  
vLLM:   
https://zhuanlan.zhihu.com/p/1984742841528902530  
https://zhuanlan.zhihu.com/p/1988193790129902960  
SGLANG:   
https://zhuanlan.zhihu.com/p/1986026310913528033  
https://zhuanlan.zhihu.com/p/1994495318197305400  




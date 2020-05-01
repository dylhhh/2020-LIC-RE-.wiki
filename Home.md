## 一、2019年百度语言与智能技术竞赛

### 1.1 比赛相关说明

竞赛发布基于schema约束的SPO信息抽取任务，即在给定schema集合下，从自然语言文本中抽取出符合schema要求的SPO三元组知识。其中S指：subject，O指object,P指：predicate。

####  1.1.1 竞赛任务

给定schema约束集合及句子sent，其中schema定义了关系P以及其对应的主体S和客体O的类别，例如（S_TYPE:人物，P:妻子，O_TYPE:人物）、（S_TYPE:公司，P:创始人，O_TYPE:人物）等。任务要求参评系统自动地对句子进行分析，输出句子中所有满足schema约束的SPO三元组知识Triples=[(S1, P1, O1), (S2, P2, O2)…]。

输入/输出:

1. 输入:schema约束集合及句子sent

2. 输出:句子sent中包含的符合给定schema约束的三元组知识Triples

#### 1.1.2 数据简介

竞赛使用的SKE数据集是业界规模最大的基于schema的中文信息抽取数据集，其包含超过43万三元组数据、21万中文句子及49个已定义好的schema，表1中展示了SKE数据集中包含的49个schema及对应的例子。数据集中的句子来自百度百科和百度信息流文本。数据集划分为17万训练集，2万验证集和2万测试集。数据格式如下：

![GSbdTx.png](https://s1.ax1x.com/2020/03/26/GSbdTx.png)

#### 1.1.3 评价方法

参赛者在测试集上给出的SPO结果和测试集标注结果进行精准匹配 （考虑了别名情况，使用了百度知识图谱现有的别名词典来辅助评测）， 采用Precision，Recall和F1值作为评价指标。

#### 1.1.4 基线系统

竞赛提供PaddlePaddle 版本的开源信息抽取基线系统，基线系统的实现请参考：开源系统。百度AI Studio提供免费GPU集群和基线示例：P分类模型、SPO模型。

### 1.2 baseline解读

Baseline主要有两个模型构成：一个P模型，一个SPO模型。其中P模型是一个使用Bi-LSTM +max-pooling 的多分类模型，目的是将给定的句子进行关系分类。而SPO模型，是将已经分类的句子，通过BIEO的标注方式进行打标签，并识别出关系中的“subject”和“object”

[![GSxbGt.png](https://s1.ax1x.com/2020/03/26/GSxbGt.png)](https://imgchr.com/i/GSxbGt)

整个模型架构如下:

![GpCBNQ.png](https://s1.ax1x.com/2020/03/26/GpCBNQ.png)

项目提供了三个dict：Label_dict，p_dict, postag_dict ,供比赛使用：

[![GSzNod.png](https://s1.ax1x.com/2020/03/26/GSzNod.png)](https://imgchr.com/i/GSzNod)

其中，label_dict是BIEO的标注方式，p_dict是每种关系对应的编码，postag_dict是词性标注

其中P模型的结构和输入、输出如下：

[![GpinoD.png](https://s1.ax1x.com/2020/03/26/GpinoD.png)](https://imgchr.com/i/GpinoD)

P模型的输入是：word_idx，postag_dict，label_dict（p_eng）, train_data，dev_data。

输出主要为：['word_data', 'token_pos']和这个句子属于的关系类别。



P模型结构如下：

![GpKuRK.png](https://s1.ax1x.com/2020/03/26/GpKuRK.png)


SPO模型如下：

[![GpKToR.png](https://s1.ax1x.com/2020/03/26/GpKToR.png)](https://imgchr.com/i/GpKToR)

它的输入是：word_idx，postag_dict(词性标注对应的字典)，label_dict（用BIEO标注的subject和object，在这个模型中也称为so_label)，p_eng_dict，train_data，test_data.

输出的是：['word_data', 'token_pos', 'p_word'],和输出的subject和object。


SPO的模型构架如下：

![GpMVOg.png](https://s1.ax1x.com/2020/03/26/GpMVOg.png)

模型的评价方法：

首先（S,P,O）三者都对应相等，才算一个正例。通过计算precision和recall，进而计算F1值。

![GpMr6O.png](https://s1.ax1x.com/2020/03/26/GpMr6O.png)

其中correct_sum的计算方法如下：

![GpMojS.png](https://s1.ax1x.com/2020/03/26/GpMojS.png)

当得到的SPO是golden_spo_set(真实的SPO)、alias_dict(别名)，loc_dict(location entities of various granularity)。correct_sum加一。recall_correct_sum计算方法同理。


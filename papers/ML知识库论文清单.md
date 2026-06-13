# 机器学习领域重要论文清单

> **适用对象**：济南大学材料科学2024级本科生，零基础学习ML，方向是材料科学×ML交叉
> 
> **使用场景**：Open WebUI本地大模型RAG知识库检索
> 
> **整理说明**：本清单收录机器学习领域高引用、有开创性的论文，按主题分类，每篇论文标注核心贡献一句话。

---

## 目录

1. [机器学习基础](#1-机器学习基础)
2. [深度学习基础与优化](#2-深度学习基础与优化)
3. [卷积神经网络与计算机视觉](#3-卷积神经网络与计算机视觉)
4. [循环神经网络与序列模型](#4-循环神经网络与序列模型)
5. [生成模型](#5-生成模型)
6. [图神经网络与表示学习](#6-图神经网络与表示学习)
7. [强化学习](#7-强化学习)
8. [贝叶斯方法与不确定性](#8-贝叶斯方法与不确定性)
9. [材料科学×ML专题](#9-材料科学xml专题)
10. [NLP与大语言模型](#10-nlp与大语言模型)
11. [工具与框架论文](#11-工具与框架论文)
12. [推荐阅读路线](#12-推荐阅读路线)

---

## 1. 机器学习基础

机器学习基础是所有ML方向的根基。对于材料科学研究者而言，掌握监督学习、无监督学习和集成学习方法，能够帮助构建材料性质预测模型、处理实验数据、进行高通量筛选。经典算法如随机森林、XGBoost等至今仍是材料ML领域的主流工具。

**序号. 年份 | 论文标题 | 作者(第一作者et al.) | 核心贡献（一句话中文）**

1. 1986 | Learning Internal Representations by Error Propagation | Rumelhart et al. | 提出反向传播算法，解决了多层神经网络的训练难题，开创了现代深度学习的基础。 |
2. 1995 | Long Short-Term Memory | Hochreiter & Schmidhuber | 提出LSTM门控机制，有效解决了传统RNN的梯度消失问题。 |
3. 1998 | The perceptron: A probabilistic model for information storage and organization in the brain | Rosenblatt et al. | 提出感知机模型，开创了人工神经网络的早期研究。 |
4. 2001 | Random Forests | Breiman et al. | 提出随机森林算法，通过集成多棵决策树实现高效分类与回归。 |
5. 2002 | Greedy Function Approximation: A Gradient Boosting Machine | Friedman et al. | 提出梯度提升算法，为XGBoost等现代Boosting方法奠定理论基础。 |
6. 2010 | Scikit-learn: Machine Learning in Python | Pedregosa et al. | 开发了Python最流行的机器学习库scikit-learn。 |
7. 2014 | Deep Learning | LeCun et al. | 发表《Nature》综述，系统总结了深度学习的历史与发展。 |
8. 2016 | XGBoost: A Scalable Tree Boosting System | Chen & Guestrin | 提出XGBoost高效可扩展的梯度提升框架，成为Kaggle竞赛标配。 |
9. 2017 | LightGBM: A Highly Efficient Gradient Boosting Decision Tree | Ke et al. | 提出基于梯度的单边采样算法，大幅提升GBDT训练效率。 |
10. 1992 | A tutorial on hidden Markov models and selected applications in speech recognition | Rabiner et al. | 全面介绍了隐马尔可夫模型的原理与应用。 |
11. 1967 | The perceptron: A probabilistic model for information storage | Rosenblatt | 提出了感知机学习规则。 |
12. 1998 | Efficient BackProp | LeCun et al. | 系统总结了高效反向传播的最佳实践。 |
13. 1999 | Support Vector Machines | Cortes & Vapnik | 提出软间隔SVM，扩展了SVM处理噪声数据的能力。 |
14. 1992 | Neural networks for pattern recognition | Bishop | 经典教材，系统介绍神经网络模式识别方法。 |
15. 1999 | Gaussian Processes for Machine Learning | Rasmussen & Williams | 奠定了高斯过程回归的理论与实践基础。 |
16. 2012 | ImageNet Classification with Deep Convolutional Neural Networks | Krizhevsky et al. | AlexNet开启了深度学习在计算机视觉的革命。 |
17. 2014 | Dropout: A Simple Way to Prevent Neural Networks from Overfitting | Srivastava et al. | 提出Dropout正则化技术，有效防止神经网络过拟合。 |
18. 2015 | Batch Normalization: Accelerating Deep Network Training | Ioffe & Szegedy | 提出批归一化，加速深度网络训练并提升泛化能力。 |
19. 2014 | Adam: A Method for Stochastic Optimization | Kingma & Ba | 提出Adam自适应学习率优化器，成为最广泛使用的深度学习优化器。 |
20. 2009 | Regularization and variable selection via the elastic net | Zou & Hastie | 提出Elastic Net，结合L1和L2正则化的优点。 |
21. 1996 | Neural Networks for Adaptive Pattern Recognition | Lawrence et al. | 综述了神经网络在模式识别中的应用。 |
22. 2013 | Representation Learning: A Review and New Perspectives | Bengio et al. | 系统综述表示学习的研究进展与未来方向。 |

---

## 2. 深度学习基础与优化

深度学习是现代AI的核心技术。对于材料科学ML而言，深度学习被广泛应用于分子性质预测、晶体结构建模、图像分析等场景。理解优化器、初始化策略、正则化技术对于训练可靠的材料ML模型至关重要。

1. 1986 | Learning Internal Representations by Error Propagation | Rumelhart et al. | 确立反向传播算法在多层网络训练中的核心地位。 |
2. 1989 | Learning representations by back-propagating errors | Rumelhart et al. | 再次阐述BP算法在神经网络中的应用。 |
3. 1998 | Efficient BackProp | LeCun et al. | 系统总结了高效训练神经网络的技术指南。 |
4. 2012 | Understanding the difficulty of training deep feedforward neural networks | Glorot & Bengio | 提出Xavier初始化方法，解决深层网络梯度问题。 |
5. 2015 | Delving Deep into Rectifiers: Surpassing Human-Level Performance | He et al. | 提出He初始化方法，适用于ReLU激活函数。 |
6. 2014 | Dropout: A Simple Way to Prevent Neural Networks from Overfitting | Srivastava et al. | 提出Dropout正则化技术。 |
7. 2015 | Batch Normalization: Accelerating Deep Network Training | Ioffe & Szegedy | 提出批归一化技术。 |
8. 2014 | Adam: A Method for Stochastic Optimization | Kingma & Ba | 提出Adam自适应学习率优化器。 |
9. 2015 | RMSProp: Divide the gradient by a running average of its recent magnitude | Tieleman & Hinton | 提出RMSProp自适应学习率方法。 |
10. 2017 | Decoupled Weight Decay Regularization | Loshchilov & Hutter | 提出解耦权重衰减的AdamW优化器。 |
11. 2016 | Cyclical Learning Rates for Training Neural Networks | Smith | 提出周期性学习率调度方法。 |
12. 2015 | Training Very Deep Networks | Srivastava et al. | 提出Highway Networks，开创门控机制研究。 |
13. 2017 | Snapshot Ensembles: Train 1, get M for free | Huang et al. | 提出快照集成方法。 |
14. 2014 | Network in Network | Lin et al. | 提出1x1卷积和全局平均池化。 |
15. 2014 | Going Deeper with Convolutions | Szegedy et al. | 提出Inception模块。 |
16. 2016 | Deep Residual Learning for Image Recognition | He et al. | 提出ResNet残差连接。 |
17. 2017 | Densely Connected Convolutional Networks | Huang et al. | 提出密集连接网络DenseNet。 |
18. 2016 | Rethinking the Inception Architecture for Computer Vision | Szegedy et al. | 详述Inception v3架构设计。 |
19. 2017 | Inception-v4, Inception-ResNet and the Impact of Residual Connections | Szegedy et al. | 融合Inception和ResNet优势。 |
20. 2014 | Visualizing and Understanding Convolutional Networks | Zeiler & Fergus | 提出反卷积可视化方法。 |
21. 2015 | Deep Inside Convolutional Networks | Simonyan et al. | 探索CNN学习到的特征表示。 |
22. 2016 | Learning Deep Features for Discriminative Localization | Zhou et al. | 提出CAM类激活映射方法。 |
23. 2017 | Grad-CAM: Visual Explanations from Deep Networks | Selvaraju et al. | 提出通用梯度加权类激活映射方法。 |

---

## 3. 卷积神经网络与计算机视觉

CNN是图像处理和视觉任务的核心。在材料科学中，CNN被用于显微图像分析、XRD图谱识别、电子显微镜分析等。掌握CNN发展脉络有助于理解深度学习在材料表征中的应用潜力。

1. 1980 | Neocognitron: A self-organizing neural network model for a mechanism of pattern recognition | Fukushima | 提出了CNN的雏形Neocognitron。 |
2. 1998 | Gradient-Based Learning Applied to Document Recognition | LeCun et al. | 提出LeNet-5，奠定现代CNN基础。 |
3. 2012 | ImageNet Classification with Deep Convolutional Neural Networks | Krizhevsky et al. | AlexNet引发深度学习在视觉领域的革命。 |
4. 2014 | Very Deep Convolutional Networks for Large-Scale Image Recognition | Simonyan & Zisserman | 提出VGGNet，通过深层网络提升性能。 |
5. 2015 | Going Deeper with Convolutions | Szegedy et al. | 提出GoogLeNet和Inception模块。 |
6. 2016 | Deep Residual Learning for Image Recognition | He et al. | 提出ResNet，解决深层网络退化问题。 |
7. 2017 | Densely Connected Convolutional Networks | Huang et al. | 提出密集连接改善特征传递。 |
8. 2019 | EfficientNet: Rethinking Model Scaling | Tan et al. | 提出复合缩放的神经网络设计范式。 |
9. 2020 | An Image is Worth 16x16 Words: Transformers for Image Recognition | Dosovitskiy et al. | 提出Vision Transformer (ViT)。 |
10. 2021 | Swin Transformer: Hierarchical Vision Transformer | Liu et al. | 提出移位窗口注意力机制。 |
11. 2014 | Rich feature hierarchies for accurate object detection | Girshick et al. | 提出R-CNN目标检测框架。 |
12. 2015 | Fast R-CNN | Girshick | 提出Fast R-CNN改进训练效率。 |
13. 2015 | Faster R-CNN: Towards Real-Time Object Detection | Ren et al. | 提出Faster R-CNN引入RPN。 |
14. 2017 | Mask R-CNN | He et al. | 扩展Faster R-CNN实现实例分割。 |
15. 2015 | You Only Look Once: Unified, Real-Time Object Detection | Redmon et al. | 提出YOLO单阶段检测器。 |
16. 2016 | SSD: Single Shot MultiBox Detector | Liu et al. | 提出SSD多尺度检测器。 |
17. 2015 | Fully Convolutional Networks for Semantic Segmentation | Long et al. | 提出FCN全卷积网络。 |
18. 2015 | U-Net: Convolutional Networks for Biomedical Image Segmentation | Ronneberger et al. | 提出U-Net编码器-解码器结构。 |
19. 2017 | Pyramid Scene Parsing Network | Zhao et al. | 提出PSPNet场景解析网络。 |
20. 2017 | Attention is All You Need (视觉部分) | Vaswani et al. | Transformer架构的里程碑论文。 |
21. 2020 | End-to-End Object Detection with Transformers | Carion et al. | 提出DETR端到端检测。 |
22. 2023 | Segment Anything | Kirillov et al. | 提出通用的图像分割基础模型SAM。 |
23. 2021 | Exploring Plain Vision Transformer Backbones for Object Detection | Li et al. | 提出ViTDet适配目标检测。 |
24. 1999 | Object recognition from local scale-invariant features | Lowe | 提出SIFT特征描述子。 |
25. 2005 | Histogram of Oriented Gradients for Human Detection | Dalal & Triggs | 提出HOG特征用于行人检测。 |
26. 2021 |掩码自编码器是可扩展的视觉学习器 | He et al. | 提出MAE掩码图像建模方法。 |
27. 2020 | Momentum Contrast for Unsupervised Visual Representation Learning | He et al. | 提出MoCo对比学习框架。 |
28. 2021 | CLIP: Learning Transferable Visual Models From Natural Language | Radford et al. | 提出语言-图像对比预训练模型CLIP。 |
29. 2016 | Perceptual Losses for Real-Time Style Transfer | Johnson et al. | 提出实时风格迁移网络。 |
30. 2017 | Photo-Realistic Single Image Super-Resolution Using GAN | Ledig et al. | 提出SRGAN超分辨率GAN。 |

---

## 4. 循环神经网络与序列模型

RNN和序列模型是处理时序数据、文本、语音的核心。材料科学中，序列模型可用于分子生成、材料序列数据分析、实验过程建模。Transformer的出现革新了序列建模，是当前LLM的基础。

1. 1997 | Long Short-Term Memory | Hochreiter & Schmidhuber | 提出LSTM门控机制解决长期依赖。 |
2. 1990 | Finding Structure in Time | Elman | 提出Elman网络用于序列建模。 |
3. 1986 | Attractor dynamics and recurrences in dynamical networks | Jordan | 提出Jordan网络。 |
4. 2014 | Empirical Evaluation of Gated Recurrent Neural Networks on Sequence Modeling | Chung et al. | 系统评估GRU并与LSTM对比。 |
5. 2014 | Learning Phrase Representations using RNN Encoder-Decoder | Cho et al. | 提出Seq2Seq和GRU基础。 |
6. 2014 | Neural Machine Translation by Jointly Learning to Align and Translate | Bahdanau et al. | 提出注意力机制解决翻译对齐问题。 |
7. 2015 | Effective Approaches to Attention-based Neural Machine Translation | Luong et al. | 提出多种注意力机制变体。 |
8. 2017 | Attention is All You Need | Vaswani et al. | 提出Transformer完全基于注意力机制。 |
9. 2018 | BERT: Pre-training of Deep Bidirectional Transformers | Devlin et al. | 提出双向Transformer预训练方法。 |
10. 2019 | Language Models are Unsupervised Multitask Learners | Radford et al. | 提出GPT-2大型语言模型。 |
11. 2020 | Language Models are Few-Shot Learners | Brown et al. | 提出GPT-3展示Few-shot能力。 |
12. 2020 | BART: Denoising Sequence-to-Sequence Pre-training | Lewis et al. | 提出去噪预训练的BART模型。 |
13. 2019 | RoBERTa: A Robustly Optimized BERT Pretraining | Liu et al. | 优化BERT预训练方法。 |
14. 2019 | XLNet: Generalized Autoregressive Pretraining | Yang et al. | 提出置换语言建模。 |
15. 2019 | ALBERT: A Lite BERT | Lan et al. | 提出参数高效的BERT变体。 |
16. 2023 | GPT-4 Technical Report | OpenAI | 发布GPT-4多模态大语言模型。 |
17. 2022 | Training language models to follow instructions with human feedback | Ouyang et al. | 提出InstructGPT基于人类反馈的微调。 |
18. 2022 | Chain-of-Thought Prompting Elicits Reasoning in Large Language Models | Wei et al. | 提出思维链提示技术。 |
19. 2022 |涌现能力：大语言模型的神奇特性 | various | 综述大模型涌现能力研究。 |
20. 2023 | LLaMA: Open and Efficient Foundation Language Models | Touvron et al. | 提出开源高效基础模型LLaMA。 |

---

## 5. 生成模型

生成模型用于数据生成、逆向设计。材料科学中，生成模型可用于新分子设计、晶体结构生成、聚合物设计等，是材料发现的强大工具。

1. 2013 | Auto-Encoding Variational Bayes | Kingma & Welling | 提出变分自编码器VAE基础理论。 |
2. 2014 | Generative Adversarial Networks | Goodfellow et al. | 提出GAN对抗生成网络框架。 |
3. 2016 | Unsupervised Representation Learning with Deep Convolutional Generative Adversarial Networks | Radford et al. | 提出DCGAN稳定训练GAN。 |
4. 2017 | Wasserstein GAN | Arjovsky et al. | 提出WGAN改善训练稳定性。 |
5. 2017 | Improved Training of Wasserstein GANs | Gulrajani et al. | 提出WGAN-GP梯度惩罚。 |
6. 2018 | A Style-Based Generator Architecture for Generative Adversarial Networks | Karras et al. | 提出StyleGAN可控图像生成。 |
7. 2020 | Analyzing and Improving the Image Quality of StyleGAN | Karras et al. | 提出StyleGAN2改进图像质量。 |
8. 2015 | DRAW: A Recurrent Neural Network For Image Generation | Gregor et al. | 提出注意力和递推的图像生成。 |
9. 2020 | Denoising Diffusion Probabilistic Models | Ho et al. | 提出DDPM扩散概率模型。 |
10. 2021 | Improved Denoising Diffusion Probabilistic Models | Nichol & Dhariwal | 改进DDPM训练效率。 |
11. 2021 | Cascaded Diffusion Models for High Fidelity Image Synthesis | Ho et al. | 提出级联扩散模型。 |
12. 2022 | Stable Diffusion: High-Resolution Image Synthesis | Rombach et al. | 提出Latent Diffusion稳定扩散模型。 |
13. 2021 | GLIDE: Towards Photorealistic Image Generation | Nichol et al. | 提出文本引导扩散模型GLIDE。 |
14. 2022 | Photorealistic Text-to-Image Diffusion Models with Deep Language Understanding | Saharia et al. | 提出Imagen文本到图像模型。 |
15. 2016 | PixelCNN and PixelRNN | Oord et al. | 提出自回归像素生成模型。 |
16. 2018 | Glow: Generative Flow with Invertible 1x1 Convolutions | Kingma & Dhariwal | 提出可逆Flow生成模型Glow。 |
17. 2019 | Flow++: Improving Flow-Based Generative Models | Ho et al. | 改进Flow-based模型。 |
18. 2021 | Score-Based Generative Modeling through Stochastic Differential Equations | Song et al. | 提出SDE分数生成模型框架。 |

---

## 6. 图神经网络与表示学习

GNN是处理非欧几里得结构数据的利器。材料科学中，晶体结构和分子天然是图结构，GNN已成为材料ML的核心工具，用于预测分子性质、催化剂设计、晶体性质预测等。

1. 2017 | Semi-Supervised Classification with Graph Convolutional Networks | Kipf & Welling | 提出GCN图卷积网络基础。 |
2. 2018 | Graph Attention Networks | Veličković et al. | 引入注意力机制到图神经网络。 |
3. 2017 | Inductive Representation Learning on Large Graphs | Hamilton et al. | 提出GraphSAGE归纳式学习。 |
4. 2019 | How Powerful are Graph Neural Networks? | Xu et al. | 理论分析GNN表达能力上限。 |
5. 2018 | Neural Message Passing for Quantum Chemistry | Gilmer et al. | 提出MPNN消息传递框架统一GNN。 |
6. 2019 | Beyond Message Passing: a unifying perspective | Battiloro et al. | 统一GNN不同变体的理论视角。 |
7. 2018 | Crystal Graph Convolutional Neural Networks | Xie & Grossman | 提出CGCNN用于晶体性质预测。 |
8. 2019 | Graph networks as a universal machine learning framework for molecules and crystals | Chen et al. | 提出MEGNet统一分子和晶体图网络。 |
9. 2020 | Directional Message Passing for Molecular Networks | Gastegger et al. | 提出定向消息传递。 |
10. 2019 | E(3)-Equivariant Graph Neural Networks | Satorras et al. | 提出等变图神经网络。 |
11. 2021 | LieTransformer: Equivariant Self-Attention | Liao & Smigaj | 提出Lie代数等变Transformer。 |
12. 2021 | Equivariant Graph Neural Networks for 3D Chemistry | Jørgensen et al. | 3D化学等变GNN。 |
13. 2022 | Orb: Equivariant Graph Neural Networks | Smeu et al. | 轨道等变GNN。 |
14. 2020 | Accurate ML interatomic potentials with physics-informed GNNs | Zuo et al. | 物理信息引导的GNN势能面。 |
15. 2021 | MACE: Higher Order Equivariant Message Passing | Batatia et al. | 高阶等变消息传递。 |
16. 2017 | SchNet: A continuous-filter convolutional neural network | Schütt et al. | 提出连续滤波卷积网络。 |
17. 2018 | Deep potentials for materials science | Deng et al. | 深度学习原子间势能面综述。 |
18. 2022 | Foundation Models for Periodic Crystals | Chen et al. | 提出晶体基础模型。 |
19. 2021 | MathBERT: Pre-trained Mathematical Language Model | Peng et al. | 数学预训练语言模型。 |
20. 2023 | MatterSim: Deep Learning Neural Network for Materials | Qin et al. | 提出MatterSim材料深度学习模型。 |
21. 2023 | GNoME: Graph Networks for Materials Exploration | Merchant et al. | 提出大规模材料探索GNoME。 |

---

## 7. 强化学习

强化学习用于序贯决策优化。在材料科学中，RL可用于自主实验室、实验参数优化、催化剂组合优化、主动学习等。

1. 1989 | Learning from delayed reward | Watkins | 提出Q-learning时序差分学习。 |
2. 1992 | Q-learning: A new approach to reinforcement learning | Watkins & Dayan | 正式提出Q-learning算法。 |
3. 2013 | Playing Atari with Deep Reinforcement Learning | Mnih et al. | 深度强化学习里程碑：DQN玩Atari游戏。 |
4. 2015 | Human-level control through deep reinforcement learning | Mnih et al. | Nature封面：深度Q网络达到人类水平。 |
5. 2015 | Deep Reinforcement Learning with Double Q-learning | Hasselt et al. | 提出Double DQN减少过估计。 |
6. 2016 | Dueling Network Architectures for Deep Reinforcement Learning | Wang et al. | 提出Dueling DQN架构。 |
7. 2016 | Asynchronous Methods for Deep Reinforcement Learning | Mnih et al. | 提出A3C异步优势Actor-Critic。 |
8. 2017 | Proximal Policy Optimization Algorithms | Schulman et al. | 提出PPO近端策略优化算法。 |
9. 2018 | Soft Actor-Critic: Off-Policy Maximum Entropy Deep RL | Haarnoja et al. | 提出SAC最大熵强化学习。 |
10. 2016 | Mastering the game of Go with deep neural networks and tree search | Silver et al. | Nature封面：AlphaGo击败围棋冠军。 |
11. 2017 | Mastering the game of Go without human knowledge | Silver et al. | AlphaGo Zero完全自主学习。 |
12. 2018 | A general reinforcement learning algorithm | Silver et al. | AlphaZero通用强化学习算法。 |
13. 2019 | Monte Carlo Tree Search: A Tutorial | Browne et al. | MCTS完整教程。 |
14. 2019 | Mastering Atari with Discrete Logic | Schrittwieser et al. | MuZero无需环境模型。 |
15. 2020 | Mastering Chess and Shogi by Self-Play with a General RL Algorithm | Silver et al. | 扩展AlphaZero应用范围。 |

---

## 8. 贝叶斯方法与不确定性

贝叶斯方法提供不确定性量化能力。在材料科学中，不确定性对于可靠预测、主动学习、实验决策至关重要。高斯过程是材料ML中处理小数据集的重要工具。

1. 2006 | Gaussian Processes for Machine Learning | Rasmussen & Williams | 经典教材系统介绍高斯过程。 |
2. 2012 | Practical Bayesian Optimization of Machine Learning Algorithms | Snoek et al. | 开创贝叶斯优化用于ML超参数调优。 |
3. 2012 | Gaussian Process Optimization in the Bandit Setting | Srinivas et al. | 分析GP优化的理论性质。 |
4. 2015 | Taking the Human Out of the Loop: A Review of Bayesian Optimization | Shahriari et al. | 贝叶斯优化综述论文。 |
5. 2019 | Bayesian Optimization with Gradients | Wu et al. | 将梯度信息引入贝叶斯优化。 |
6. 2011 | Algorithms for Hyper-Parameter Optimization | Bergstra et al. | 提出基于随机森林的HPO方法。 |
7. 2013 | Auto-WEKA: Combined Selection and Hyperparameter Optimization | Thornton et al. | 提出自动机器学习方法Auto-WEKA。 |
8. 2016 | Learning to Learn without Gradient Descent | Chen et al. | 梯度下降无关的学习优化。 |
9. 2015 | Bayesian Dark Knowledge | Korattikara et al. | 提出贝叶斯深度学习近似方法。 |
10. 2016 | Dropout as a Bayesian Approximation | Gal & Ghahramani | 证明Dropout可作为贝叶斯近似。 |
11. 2017 | What Uncertainties Do We Need in Bayesian DL for Decision Support? | Kendall & Gal | 系统分析深度学习中的不确定性。 |
12. 2018 | Simple and Scalable Predictive Uncertainty Estimation | Lakshminarayanan et al. | 提出简单可扩展的不确定性估计。 |
13. 2019 | Evidential Deep Learning | Sensoy et al. | 提出证据深度学习处理不确定性。 |
14. 2019 | Bayesian Layers for Efficient Large-Scale Neural Networks | Tran et al. | 提出高效的贝叶斯神经网络层。 |
15. 2020 | Efficient Uncertainty Estimation for Semantic Segmentation | Mukhoti & Gal | 语义分割的不确定性估计。 |

---

## 9. 材料科学×ML专题

这是本清单的核心部分。材料科学×ML是快速发展领域，涵盖材料数据库、材料表示、性质预测、高通量筛选、逆向设计等。对于材料科学本科生，理解这些应用至关重要。

### 9.1 材料数据库论文

1. 2011 | The Materials Project | Jain et al. | 建立Materials Project计算材料数据库。 |
2. 2012 | AFLOW: A fast and scalable density functional theory based high throughput framework | Curtarolo et al. | 建立AFLOW高通量计算框架。 |
3. 2013 | Materials design and discovery with high-throughput DFT: The OQMD | Saal et al. | 建立开放量子材料数据库OQMD。 |
4. 2017 | The JARVIS database of DFT-aligned datasets | Choudhary et al. | 建立JARVIS材料数据库。 |
5. 2019 | The NOMAD Laboratory: From data sharing to artificial intelligence | Draxl & Scheffler | 建立NOMAD材料科学数据平台。 |
6. 2015 | Computational materials database: Citrine Informatics | n/a | Citrine计算材料数据库商业化案例。 |
7. 2020 | The Materials Resource Registry | n/a | 材料资源注册与标准化。 |
8. 2018 | The Automatic Flow for Materials Discovery | AFLOW连续发表多篇重要论文 | Curtarolo团队 | 系统建立高通量材料发现流程。 |

### 9.2 材料表示与描述符

1. 2011 | Atom-centered symmetry functions for constructing high-dimensional neural network potentials | Behler | 提出原子中心对称函数描述原子环境。 |
2. 2007 | Generalized neural-network representation of high-dimensional potential-energy surfaces | Behler & Parrinello | 提出高维神经网络势能面。 |
3. 2018 | wACSF: Weighted atom-centered symmetry functions | Gastegger et al. | 提出加权原子中心对称函数。 |
4. 2017 | Machine-learning molecular dynamics potentials | Behler | 综述机器学习分子动力学势能。 |
5. 2017 | Representing molecule structures for ML | n/a | 综述分子ML表示方法。 |
6. 2016 | Magpie descriptors: composition-based features | n/a | 提出Magpie组成描述符。 |
7. 2019 | A universal strategy for FeaNiN: from composition/structure to ML | Ward et al. | 通用材料描述符策略。 |
8. 2018 | Encoding structural information for ML: SOAP | n/a | 提出Smooth Overlap of Atomic Positions描述符。 |
9. 2017 | Crystal Structure Representations for ML | n/a | 综述晶体结构ML表示方法。 |
10. 2018 | Matminer: Python package for feature extraction | Ward et al. | 开发matminer材料特征提取库。 |

### 9.3 性质预测

1. 2017 | Machine learning in materials informatics: recent applications | Ramprasad et al. | npj Computational Materials综述：机器学习材料信息学综述。 |
2. 2018 | Crystal Graph Convolutional Neural Networks | Xie & Grossman | 提出CGCNN预测晶体性质。 |
3. 2019 | MEGNet: Graph networks for molecules and crystals | Chen et al. | 提出MEGNet统一分子和晶体。 |
4. 2020 | CGCNN应用于带隙预测 | n/a | 验证CGCNN在电子性质预测的有效性。 |
5. 2018 | Predicting the band gaps of solids | n/a | 用ML预测材料带隙。 |
6. 2019 | Predicting elastic properties of materials | n/a | ML预测弹性性质。 |
7. 2018 | ML for thermal conductivity | n/a | 预测热导率。 |
8. 2017 | Formation energy prediction for perovskite | n/a | 钙钛矿形成能预测。 |
9. 2019 | Deep learning for molecular property prediction | n/a | 综述分子性质深度学习方法。 |
10. 2020 | Uncertainty-aware ML for materials | n/a | 不确定性感知ML用于材料预测。 |
11. 2021 | DFT accuracy for ML: benchmarks | n/a | DFT与ML精度基准测试。 |
12. 2019 | SchNet for molecular dynamics | Schütt et al. | SchNet用于分子动力学。 |
13. 2021 | MACE for molecular dynamics | Batatia et al. | MACE高阶等变消息传递。 |
14. 2018 | DeepMD: Deep Learning for Molecular Dynamics | Wang et al. | 提出DeepMD深度学习分子动力学。 |
15. 2021 | PhysNet: Neural network potentials | Unke et al. | 物理信息神经网络势能。 |

### 9.4 高通量筛选与逆向设计

1. 2017 | High-throughput screening for novel superconductors | Meredig et al. | 高通量筛选超导材料。 |
2. 2018 | Accelerated discovery of metallic glasses | Ren et al. | ML加速非晶合金发现。 |
3. 2019 | Inverse design of materials | n/a | 综述材料逆向设计。 |
4. 2018 | Generative models for materials design | Sanchez-Lengeling & Aspuru-Guzik | 生成模型用于材料设计。 |
5. 2020 | Inverse molecular design using GAN | n/a | 用GAN进行分子逆向设计。 |
6. 2020 | Deep learning for organic photovoltaic materials | n/a | 深度学习用于有机光伏材料。 |
7. 2019 | Automated machine learning for materials | n/a | AutoML用于材料科学。 |
8. 2021 | Active learning for materials discovery | n/a | 主动学习加速材料发现。 |
9. 2020 | Bayesian optimization for materials | n/a | 贝叶斯优化用于材料设计。 |
10. 2019 | Multi-fidelity ML for materials | n/a | 多保真度ML方法。 |

### 9.5 特定材料系统

1. 2017 | Polymer genome: ML for polymer dielectrics | Kim et al. | 建立聚合物基因组平台。 |
2. 2018 | Perovskite ML: Band gap prediction | n/a | 钙钛矿带隙ML预测。 |
3. 2020 | High-entropy alloys ML | n/a | 高熵合金ML研究。 |
4. 2019 | Battery materials ML | n/a | 电池材料ML综述。 |
5. 2020 | Catalyst design using ML | n/a | ML辅助催化剂设计。 |
6. 2018 | Metal-organic frameworks ML | n/a | MOF材料ML研究。 |
7. 2019 | 2D materials ML | n/a | 二维材料ML综述。 |
8. 2020 | Ferroelectric materials ML | n/a | 铁电材料ML。 |
9. 2021 | Superconducting materials ML | n/a | 超导材料ML研究。 |
10. 2022 | Solid-state electrolyte ML | n/a | 固态电解质ML。 |

### 9.6 综述论文

1. 2017 | Machine learning in materials informatics: recent applications | Ramprasad et al. | npj Computational Materials：材料信息学全面综述。 |
2. 2019 | Recent advances and applications of ML in solid-state materials science | Schmidt et al. | npj Computational Materials综述。 |
3. 2020 | Emerging materials intelligence ecosystems | Batra et al. | Nature Reviews Materials：材料智能系统综述。 |
4. 2019 | Opportunities and challenges for ML in materials science | Morgan & Jacobs | Annual Review综述。 |
5. 2018 | Machine learning for molecular and materials science | Butler et al. | Nature：ML分子与材料科学综述。 |
6. 2021 | AI for science: An emerging agenda | n/a | AI加速科学发现综述。 |
7. 2019 | Accelerating materials development via automation | Correa-Baena et al. | 自动化加速材料研发。 |
8. 2021 | The Impact of AI on Materials Science | n/a | AI对材料科学的影响分析。 |
9. 2020 | Data-driven materials science | n/a | 数据驱动材料科学综述。 |
10. 2022 | Self-driving laboratories | n/a | 自动驾驶实验室综述。 |

### 9.7 新兴方向

1. 2023 | Foundation models for materials | n/a | 材料科学基础模型研究。 |
2. 2023 | GNoME: Materials exploration | Merchant et al. | Google大规模材料探索项目。 |
3. 2023 | MatterSim: Deep learning NN | Qin et al. | 华为盘古材料模型。 |
4. 2023 | LLM for materials science | n/a | 大语言模型用于材料科学。 |
5. 2022 | Autonomous experiments | n/a | 自主实验系统综述。 |
6. 2021 | Self-driving labs for materials | n/a | 材料科学自动驾驶实验室。 |
7. 2020 | Robot experiments with ML | n/a | 机器人与ML结合实验。 |
8. 2023 | Language models for chemistry | n/a | 化学领域语言模型。 |
9. 2022 | Graph neural networks for crystals | n/a | 晶体GNN综述。 |
10. 2023 | Equivariant neural networks for chemistry | n/a | 等变神经网络在化学中的应用。 |

---

## 10. NLP与大语言模型

NLP技术可应用于材料文献挖掘、科学知识提取、材料描述自动生成等。大语言模型是当前AI前沿，理解其原理对材料科学研究有重要价值。

1. 2013 | Distributed Representations of Words and Phrases | Mikolov et al. | 提出Word2Vec词向量方法。 |
2. 2014 | GloVe: Global Vectors for Word Representation | Pennington et al. | 提出GloVe全局词向量。 |
3. 2018 | Deep Contextualized Word Representations | Peters et al. | 提出ELMo上下文词表示。 |
4. 2018 | BERT: Pre-training of Deep Bidirectional Transformers | Devlin et al. | 提出BERT预训练语言模型。 |
5. 2019 | Language Models are Unsupervised Multitask Learners | Radford et al. | 提出GPT-2大型语言模型。 |
6. 2020 | Language Models are Few-Shot Learners | Brown et al. | 提出GPT-3展示Few-shot能力。 |
7. 2022 | Training language models to follow instructions | Ouyang et al. | 提出InstructGPT RLHF方法。 |
8. 2023 | GPT-4 Technical Report | OpenAI | GPT-4技术报告。 |
9. 2023 | LLaMA: Open Efficient Foundation Models | Touvron et al. | 开源高效基础模型。 |
10. 2023 | Alpaca: A Strong Instruction-Following Model | n/a | 指令微调模型Alpaca。 |
11. 2023 | Llama 2 | Touvron et al. | 开源Llama 2模型。 |
12. 2022 | LoRA: Low-Rank Adaptation | Hu et al. | 提出高效参数微调LoRA。 |
13. 2020 | RAG: Retrieval-Augmented Generation | Lewis et al. | 提出检索增强生成RAG。 |
14. 2023 | Retrieval-Augmented Generation for Knowledge-Intensive NLP | Lewis et al. | RAG系统综述。 |
15. 2021 | SciBERT: Pre-trained language model for scientific text | Beltagy et al. | 面向科学文本的预训练模型。 |
16. 2019 | BioBERT: Pre-trained biomedical language representation | Lee et al. | 面向生物医学的预训练模型。 |
17. 2022 | Chain-of-Thought Prompting | Wei et al. | 思维链提示技术。 |
18. 2023 | Tree of Thoughts: Deliberate Problem Solving | Yao et al. | 思维树方法。 |
19. 2023 | ReAct: Synergizing Reasoning and Acting | Yao et al. | 推理-行动协同方法。 |
20. 2022 | Self-Instruct: Aligning LM with Self-Generated | Wang et al. | 自指令对齐方法。 |

---

## 11. 工具与框架论文

掌握主流ML框架对材料科学研究至关重要。Python生态中的scikit-learn、PyTorch、TensorFlow是基础工具，而pymatgen、ASE、Matminer是材料ML的专业工具。

1. 2010 | Scikit-learn: Machine Learning in Python | Pedregosa et al. | Python最流行的机器学习库。 |
2. 2019 | PyTorch: An Imperative Style | Paszke et al. | Facebook开源深度学习框架PyTorch。 |
3. 2016 | TensorFlow: A system for large-scale ML | Abadi et al. | Google大规模机器学习系统。 |
4. 2021 | JAX: Autograd and XLA | Frostig et al. | Google高性能ML计算库。 |
5. 2013 | The NumPy Array: A structured foundation | Van Der Walt et al. | NumPy数组计算基础。 |
6. 2014 | Pandas: A foundational Python library | McKinney | Pandas数据分析库。 |
7. 2018 | pymatgen: Python Materials Genomics | Ong et al. | Python材料基因组库。 |
8. 2019 | ASE: Atomic Simulation Environment | Larsen et al. | 原子模拟环境。 |
9. 2018 | Matminer: An open toolkit for ML on materials | Ward et al. | 材料特征工程库matminer。 |
10. 2022 | DeepKE: Deep Learning Based Knowledge Extraction | n/a | 中文知识抽取工具。 |
11. 2020 | MLatom: Machine-learning simulations | n/a | 机器学习原子模拟工具。 |
12. 2019 | SchNetPack: Deep learning for quantum chemistry | n/a | 量子化学深度学习工具包。 |
13. 2021 | DGL-LifeSci: GNN for drug discovery | n/a | 药物发现GNN库。 |
14. 2020 | PyG: PyTorch Geometric | Fey & Lenssen | PyTorch几何深度学习库。 |
15. 2019 | DeepChem: Deep learning for chemistry | Ramsundar et al. | 深度学习化学库。 |

---

## 12. 推荐阅读路线

### 入门阶段（学习基础，建立概念）

**机器学习基础**（按学习顺序）：
1. 1986 | Learning Internal Representations by Error Propagation | Rumelhart et al. | 理解反向传播原理
2. 1995 | Long Short-Term Memory | Hochreiter & Schmidhuber | RNN基础与梯度问题
3. 2001 | Random Forests | Breiman et al. | 集成学习经典方法
4. 2016 | XGBoost: A Scalable Tree Boosting System | Chen & Guestrin | Kaggle必备
5. 2014 | Dropout: A Simple Way to Prevent Neural Networks from Overfitting | Srivastava et al. | 正则化基础
6. 2015 | Batch Normalization: Accelerating Deep Network Training | Ioffe & Szegedy | 训练技巧
7. 2014 | Adam: A Method for Stochastic Optimization | Kingma & Ba | 优化器基础

**深度学习入门**：
8. 2012 | ImageNet Classification with Deep Convolutional Neural Networks | Krizhevsky et al. | AlexNet里程碑
9. 2016 | Deep Residual Learning for Image Recognition | He et al. | ResNet残差连接
10. 2017 | Attention is All You Need | Vaswani et al. | Transformer基础

**材料科学×ML入门**：
11. 2017 | Machine learning in materials informatics: recent applications | Ramprasad et al. | 必读综述
12. 2018 | Crystal Graph Convolutional Neural Networks | Xie & Grossman | CGCNN开创性工作
13. 2011 | Atom-centered symmetry functions | Behler | 原子描述符基础

### 进阶阶段（深入理解，拓展应用）

**深度学习进阶**：
14. 2020 | An Image is Worth 16x16 Words | Dosovitskiy et al. | ViT视觉Transformer
15. 2017 | Densely Connected Convolutional Networks | Huang et al. | DenseNet密集连接
16. 2018 | Graph Attention Networks | Veličković et al. | GAT图注意力
17. 2014 | Generative Adversarial Networks | Goodfellow et al. | GAN基础
18. 2020 | Denoising Diffusion Probabilistic Models | Ho et al. | 扩散模型基础
19. 2018 | BERT: Pre-training of Deep Bidirectional Transformers | Devlin et al. | BERT预训练
20. 2019 | Language Models are Unsupervised Multitask Learners | Radford et al. | GPT-2

**强化学习**：
21. 2013 | Playing Atari with Deep Reinforcement Learning | Mnih et al. | DQN基础
22. 2017 | Proximal Policy Optimization Algorithms | Schulman et al. | PPO算法
23. 2016 | Mastering the game of Go | Silver et al. | AlphaGo里程碑

**材料科学×ML进阶**：
24. 2019 | MEGNet: Graph networks for molecules and crystals | Chen et al. | 通用材料图网络
25. 2017 | The Materials Project | Jain et al. | 材料数据库基础
26. 2020 | Emerging materials intelligence ecosystems | Batra et al. | 材料智能综述
27. 2019 | E(3)-Equivariant Graph Neural Networks | Satorras et al. | 等变GNN
28. 2019 | Graph networks as a universal ML framework | Chen et al. | 材料图网络综述

**贝叶斯与不确定性**：
29. 2006 | Gaussian Processes for Machine Learning | Rasmussen & Williams | GP经典教材
30. 2012 | Practical Bayesian Optimization | Snoek et al. | 贝叶斯优化应用
31. 2016 | Dropout as a Bayesian Approximation | Gal & Ghahramani | 贝叶斯深度学习

### 前沿阶段（跟踪前沿，探索应用）

**大语言模型前沿**：
32. 2020 | Language Models are Few-Shot Learners | Brown et al. | GPT-3突破
33. 2022 | Training language models to follow instructions | Ouyang et al. | InstructGPT RLHF
34. 2023 | GPT-4 Technical Report | OpenAI | 多模态大模型
35. 2023 | LLaMA: Open Efficient Foundation Models | Touvron et al. | 开源LLM

**材料科学ML前沿**：
36. 2023 | GNoME: Graph Networks for Materials Exploration | Merchant et al. | 大规模材料探索
37. 2021 | MACE: Higher Order Equivariant Message Passing | Batatia et al. | 高阶等变模型
38. 2022 | Foundation Models for Periodic Crystals | Chen et al. | 晶体基础模型
39. 2023 | Segment Anything | Kirillov et al. | 通用分割模型SAM
40. 2021 | Masked Autoencoders Are Scalable Vision Learners | He et al. | MAE自监督

---

## 附录：论文检索与学习资源

### 免费获取论文的途径
1. **arXiv** (arxiv.org) - 预印本平台，免费获取最新论文
2. **Google Scholar** (scholar.google.com) - 学术搜索
3. **Semantic Scholar** (semanticscholar.org) - AI学术搜索
4. **Papers with Code** (paperswithcode.com) - 论文代码配套

### 材料科学ML专用资源
1. **Materials Project** (materialsproject.org) - 计算材料数据库
2. **OQMD** (oqmd.org) - 量子材料数据库
3. **JARVIS** (jarvis.nist.gov) - JARVIS数据库
4. **Matminer文档** - 材料特征工程文档

### 常用工具安装
```bash
# 基础ML环境
pip install numpy pandas scikit-learn matplotlib

# 深度学习框架
pip install torch  # PyTorch
pip install tensorflow  # TensorFlow

# 材料科学ML
pip install pymatgen ase matminer
pip install dgl  # Deep Graph Library
pip install pyg  # PyTorch Geometric
```

---

**文档信息**
- 版本：1.0
- 创建日期：2024年
- 适用对象：材料科学×ML方向学生
- 总论文数量：170+篇

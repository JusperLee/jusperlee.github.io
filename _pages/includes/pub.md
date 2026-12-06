
# 📝 Publications

> ( <sup>*</sup> equal contribution, <sup>#</sup> corresponding author)

# 2027

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">AAAI 2027</div><img src='./images/referential-dangling.png' alt="Referential dangling: a compressor keeps the answer sentence but drops the sentence that defines its referent" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Relevant but Incomplete: Referential Dangling as a Paradigm-Level Failure Mode in Hard Prompt Compression](https://arxiv.org/abs/2608.04569) Zhengpei Hu, **Kai Li**, Dapeng Fu, Xuechao Zou, Yuanhao Tang, Yue Li, Tengfei Cao, Jianqiang Huang. **AAAI 2027, Main Technical Track.**

- Hard prompt compressors score text units independently, so they can keep a span that contains the answer while deleting the span that defines the entity it refers to. The paper calls this referential dangling, finds it in all six hard compressors tested, and shows that restoring the missing context at the same token budget recovers much of the lost QA accuracy.

- [![Project-Page](https://img.shields.io/badge/Project_Page-Online-brightgreen)](https://cslikai.cn/Referential-Dangling/) \| <a href="https://github.com/JusperLee/Referential-Dangling"><img src="https://img.shields.io/github/stars/JusperLee/Referential-Dangling?style=social&amp;label=Code+Stars" alt="Referential-Dangling code on GitHub"></a> \| [![Detector Model](https://img.shields.io/badge/Huggingface-Detector-orange?logo=huggingface)](https://huggingface.co/JusperLee/referential-dangling-detector) \| [OpenReview](https://openreview.net/forum?id=JajVDHyZFh)

</div>
</div>

# 2026

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">NeurIPS 2026</div><img src='./images/falcon.png' alt="Falcon model architecture" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Efficient Streaming Audio-Visual Target Speaker Extraction for Real-World Acoustic Scenes](https://arxiv.org/abs/2610.32749) Wendi Sang\*, **Kai Li\***, Yifan Li, Jianqiang Huang, Xiaolin Hu. **NeurIPS 2026.**

- Falcon uses a single-pass multi-scale separator for causal audio-visual target speaker extraction and trains with a speaker contrastive loss to suppress nearby interfering voices. The paper also introduces RealSSA, a benchmark with simulated scenes and real recordings.

- [![Project-Page](https://img.shields.io/badge/Project_Page-Online-brightgreen)](https://cslikai.cn/Falcon/) \| <a href="https://github.com/JusperLee/Falcon"><img src="https://img.shields.io/github/stars/JusperLee/Falcon?style=social&amp;label=Code+Stars" alt="Falcon code on GitHub"></a> \| [![Falcon Model](https://img.shields.io/badge/Huggingface-Falcon-orange?logo=huggingface)](https://huggingface.co/JusperLee/Falcon) \| [![RealSSA-Sim](https://img.shields.io/badge/Huggingface-RealSSA--Sim-orange?logo=huggingface)](https://huggingface.co/datasets/JusperLee/RealSSA-Sim) \| [![RealSSA-Real](https://img.shields.io/badge/Huggingface-RealSSA--Real-orange?logo=huggingface)](https://huggingface.co/datasets/JusperLee/RealSSA-Real)

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">NeurIPS 2026</div><img src='./images/brainem.png' alt="FIB25 electron microscopy slice and neuron segmentation labels" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[BrainEM: A Large-Scale and Diverse Benchmark for EM Neuron Segmentation in Connectomics](https://neurips.cc/virtual/2026/poster/139121) Zhenghua Li, Lanyue Zhang, Zekang Yang, **Kai Li**, Yuwei Peng, Song-Hai Shi, Xiaolin Hu. **NeurIPS 2026, Evaluations and Datasets Track (Poster). Sydney, Australia.**

- BrainEM brings together 16 electron microscopy datasets to benchmark 3D neuron segmentation under matched imaging conditions and across held-out data sources.

- [OpenReview](https://openreview.net/forum?id=juzLIwAl0Y) \| <a href="https://github.com/kwinderic/BrainEM"><img src="https://img.shields.io/github/stars/kwinderic/BrainEM?style=social&amp;label=Code+Stars" alt="BrainEM code on GitHub"></a> \| [![BrainEM Dataset](https://img.shields.io/badge/Huggingface-BrainEM-orange?logo=huggingface)](https://huggingface.co/datasets/kwinderic/BrainEM)

<small><a href="https://huggingface.co/datasets/kwinderic/BrainEM/blob/main/FIB25/0_preview.png">BrainEM preview</a> of FIB25 data by <a href="https://doi.org/10.7554/eLife.26975">Takemura et al.</a> (<a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>).</small>

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ISCSLP 2026 Challenge</div><img src='./images/iscslp-avse.png' alt="Real-World AVSE Challenge logo" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[The ISCSLP 2026 Real-World Audio-Visual Speech Enhancement Challenge: A Benchmark with Natural Mixtures and Degraded Video](https://arxiv.org/abs/2608.23759) **Kai Li\***, Wenze Ren\*, Junjie Li\*, Chien-yu Huang, Cheng Yu, Peijun Yang, Haibin Wu, Szu-Wei Fu, Wen-Chin Huang, Hsin-Min Wang, Xiaolin Hu, Ming Li, Yu Tsao<sup>#</sup>, DeLiang Wang. **Challenge overview paper (arXiv, 2026).**

- Track 1 compares naturally recorded two-speaker mixtures with remixes made from separate recordings of the same speakers. Track 2 adds five types of video degradation and recordings at 3 meters. The best character error rate rose from 9.0% on remixes to 14.7% on natural mixtures.

- [![Challenge-Page](https://img.shields.io/badge/Challenge_Page-Online-brightgreen)](https://real-world-avse.github.io/) \| [![Leaderboard](https://img.shields.io/badge/Leaderboard-Real--World_AVSE-blue)](https://avse.renwenze.com/) \| [![AVSE Dataset](https://img.shields.io/badge/Huggingface-Dev_%26_Test_Sets-orange?logo=huggingface)](https://huggingface.co/datasets/Rezzsl/Real-World_AVSE_Challenge_dev_and_test_sets_ISCSLP_2026) \| <a href="https://github.com/Real-World-AVSE/Baseline"><img src="https://img.shields.io/github/stars/Real-World-AVSE/Baseline?style=social&amp;label=Baseline+Code" alt="AVSE baseline code on GitHub"></a>

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">MRAC 2026</div><img src='./images/eapo.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Learning to Prefer Reliably: Error-Augmented Emotion Preference Optimization with Calibrated Fusion](https://arxiv.org/abs/2608.24730) Zilong Huang, Junyi Peng, Junjie Li, **Kai Li**, Wenze Ren, Kong Aik Lee, Man-Wai Mak, Tatsuya Kawahara. **MRAC 2026 @ ACM Multimedia 2026. Rio de Janeiro, Brazil.**

- EAPO augments sparse human preference pairs with four controlled error types (Emotion Flip, Intensity Mismatch, Evidence Contradiction, and Modality Conflict), adapts multiple MLLM judges independently via LoRA-based SFT and DPO, and combines them through margin-calibrated soft fusion, ranking **6th on the MER2026 MER-Prefer leaderboard**.

- [![Challenge-Page](https://img.shields.io/badge/Challenge_Page-MER2026-brightgreen)](https://zeroqiaoba.github.io/MER-Challenge/) \| [![Workshop](https://img.shields.io/badge/Workshop-MRAC_2026-blue)](https://react-ws.github.io/2026_mrac/) \| <a href="https://github.com/slash1028/EAPO-EmoPrefer"><img src="https://img.shields.io/github/stars/slash1028/EAPO-EmoPrefer?style=social&amp;label=Code+Stars" alt=""></a>

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">APSIPA ASC 2026</div><img src='./images/unsepdiff.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Unsupervised Single-Channel Speech Separation with Diffusion under Speaker-Embedding Guidance](https://arxiv.org/abs/2509.24395) Runwu Shi, **Kai Li**, Yiyan Wang, Jiang Wang, Chang Li, Ragib Amin Nihal, Sihan Tan, Kazuhiro Nakadai. **APSIPA ASC 2026. Thailand.**

- UnSepDiff trains a diffusion prior on anechoic speech only and casts separation as a diffusion inverse problem, using speaker-embedding guidance and a separation-oriented solver to keep speaker identities temporally consistent.

- [![Demo-Page](https://img.shields.io/badge/Demo_Page-Online-brightgreen)](https://runwushi.github.io/UnSepDiff_demo/) \| <a href="https://github.com/RunwuShi/UnSepDiff"><img src="https://img.shields.io/github/stars/RunwuShi/UnSepDiff?style=social&amp;label=Code+Stars" alt=""></a>

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">TPAMI 2026</div><img src='./images/face-mogle.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Mixture of Global and Local Experts with Diffusion Transformer for Controllable Face Generation](https://arxiv.org/abs/2509.00428) Xuechao Zou, Shun Zhang, Xing Fu, Yue Li, **Kai Li**, Yushe Cao, Congyan Lang, Pin Tao, Junliang Xing. **IEEE Transactions on Pattern Analysis and Machine Intelligence (TPAMI) 2026.**

- Face-MoGLE couples mask-conditioned semantic-decoupled latent modeling with a mixture of global and local experts and a diffusion-aware dynamic gating network, enabling fine-grained controllable face generation.

- [![Project-Page](https://img.shields.io/badge/Project_Page-Online-brightgreen)](https://xavierjiezou.github.io/Face-MoGLE/) \| <a href="https://github.com/XavierJiezou/Face-MoGLE"><img src="https://img.shields.io/github/stars/XavierJiezou/Face-MoGLE?style=social&amp;label=Code+Stars" alt=""></a> \| [![HF Space](https://img.shields.io/badge/Huggingface-Space-orange?logo=huggingface)](https://huggingface.co/spaces/XavierJiezou/face-mogle) \| [![Face-MoGLE Model](https://img.shields.io/badge/Huggingface-Models-orange?logo=huggingface)](https://huggingface.co/XavierJiezou/face-mogle-models) \| [![Face-MoGLE Dataset](https://img.shields.io/badge/Huggingface-Datasets-orange?logo=huggingface)](https://huggingface.co/datasets/XavierJiezou/face-mogle-datasets)

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">SLT 2026</div><img src='./images/real-tse.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[The SonicAGI System for the REAL-TSE Challenge](https://real-tse.github.io/assets/pdf/SonicAGI-Track1-Track2.pdf) **Kai Li\***, Wendi Sang*, Jintao Cheng, Xiaolin Hu. **REAL-TSE Challenge @ IEEE SLT 2026.**

- The SonicAGI system takes a data-centric approach to real-world target speaker extraction, pairing SwiftNet-Lookahead (96 ms total latency) for the online track with an enrollment cross-attention USEF-TFGridNet for the offline track, ranking **3rd in Track 1** and **5th in Track 2**.

- [![Challenge-Page](https://img.shields.io/badge/Challenge_Page-Online-brightgreen)](https://real-tse.github.io/) \| [![Leaderboard](https://img.shields.io/badge/Leaderboard-REAL--TSE-blue)](https://leaderboard.real-tse.com/)

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICML 2026</div><img src='./images/hive.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[A Semantically Consistent Dataset for Data-Efficient Query-Based Universal Sound Separation](https://arxiv.org/abs/2601.22599) **Kai Li\***, Jintao Cheng*, Chang Zeng, Zijun Yan, Helin Wang, Zixiong Su, Bo Zheng, Xiaolin Hu. **ICML 2026. Seoul, South Korea.**

- Hive proposes a semantically consistent benchmark and pipeline for data-efficient query-based universal sound separation, featuring ontology-aware preprocessing, semantic-acoustic alignment, and super-resolution standardization.

- [![Demo-Page](https://img.shields.io/badge/Demo_Page-Online-brightgreen)](https://cslikai.cn/Hive) \| <a href="https://github.com/JusperLee/Hive"><img src="https://img.shields.io/github/stars/JusperLee/Hive?style=social&amp;label=Code+Stars" alt=""></a> \| [![Hive Dataset](https://img.shields.io/badge/Huggingface-Hive--ALL-orange?logo=huggingface)](https://huggingface.co/datasets/JusperLee/Hive-ALL) \| [![FlowSep-hive](https://img.shields.io/badge/Huggingface-FlowSep--hive-orange?logo=huggingface)](https://huggingface.co/ShandaAI/FlowSep-hive) \| [![AudioSep-hive](https://img.shields.io/badge/Huggingface-AudioSep--hive-orange?logo=huggingface)](https://huggingface.co/ShandaAI/AudioSep-hive)

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICML 2026</div><img src='./images/dvpd.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Dual-View Predictive Diffusion: Lightweight Speech Enhancement via Spectrogram-Image Synergy](https://arxiv.org/abs/2602.00568) Ke Xue, Rongfei Fan, **Kai Li**, Shanping Yu, Puning Zhao, Jianping An. **ICML 2026. Seoul, South Korea.**

- DVPD combines a Frequency-Adaptive Non-uniform Compression encoder, a Lightweight Image-based Spectro-Awareness module, and a training-free lossless boost strategy to deliver high-quality speech enhancement at a small footprint.

- [![Demo-Page](https://img.shields.io/badge/Demo_Page-Online-brightgreen)](https://dvpd-demo.vercel.app/)

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">CVPR 2026</div><img src='./images/avsr-vc.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[When AVSR Meets Video Conferencing: Dataset, Degradation, and the Hidden Mechanism Behind Performance Collapse](https://arxiv.org/abs/2603.22915) Yihuan Huang, Jun Xue, Liu Jiajun, Daixian Li, Tong Zhang, Zhuolin Yi, Yanzhen Ren, **Kai Li**. **CVPR 2026. Denver, USA.**

- Introduces the MLD-VC dataset and analyzes how transmission distortions and hyper-expression in hindered communication settings drive AVSR performance collapse in real video-conferencing scenarios.

- [![MLD-VC Dataset](https://img.shields.io/badge/Huggingface-MLD--VC-orange?logo=huggingface)](https://huggingface.co/datasets/nccm2p2/MLD-VC)

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICLR 2026</div><img src='./images/audiotrust.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[AudioTrust: Benchmarking the Multifaceted Trustworthiness of Audio Large Language Models](https://arxiv.org/abs/2505.16211) **Kai Li**, Can Shen, Yile Liu, Jirui Han, Kelong Zheng, Xuechao Zou, Zhe Wang, Shun Zhang, Xingjian Du, et al. **ICLR 2026. Rio de Janeiro, Brazil.**

- AudioTrust is a comprehensive multi-dimensional trustworthiness benchmark for audio large language models, spanning safety, privacy, fairness, robustness, hallucination, and authenticity.

- <a href="https://github.com/JusperLee/AudioTrust"><img src="https://img.shields.io/github/stars/JusperLee/AudioTrust?style=social&amp;label=Code+Stars" alt=""></a> \| [![AudioTrust Dataset](https://img.shields.io/badge/Huggingface-AudioTrust-orange?logo=huggingface)](https://huggingface.co/datasets/JusperLee/AudioTrust)

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICLR 2026</div><img src='./images/dolphin.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Efficient Audio-Visual Speech Separation with Discrete Lip Semantics and Multi-Scale Global-Local Attention](https://arxiv.org/abs/2509.23610) **Kai Li\***, Kejun Gao*, Xiaolin Hu. **ICLR 2026. Rio de Janeiro, Brazil.**

- Dolphin replaces dense lip features with discrete lip semantics and pairs them with multi-scale global-local attention for efficient and accurate audio-visual speech separation.

- [![Demo-Page](https://img.shields.io/badge/Demo_Page-Online-brightgreen)](http://cslikai.cn/Dolphin/) \| <a href="https://github.com/JusperLee/Dolphin"><img src="https://img.shields.io/github/stars/JusperLee/Dolphin?style=social&amp;label=Code+Stars" alt=""></a> \| [![HF Space](https://img.shields.io/badge/Huggingface-Space-orange?logo=huggingface)](https://huggingface.co/spaces/JusperLee/Dolphin) \| [![HF Model](https://img.shields.io/badge/Huggingface-Model-orange?logo=huggingface)](https://huggingface.co/JusperLee/Dolphin)

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">TASLP 2026</div><img src='./images/solospeech.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[SoloSpeech: Enhancing Intelligibility and Quality in Target Speech Extraction through a Cascaded Generative Pipeline](https://arxiv.org/abs/2505.19314) Helin Wang, Jiarui Hai, Dongchao Yang, Chen Chen, **Kai Li**, Junyi Peng, Thomas Thebaud, Laureano Moro-Velázquez, Jesús Villalba, Najim Dehak. **IEEE Transactions on Audio, Speech and Language Processing (TASLP) 2026.**

- SoloSpeech is a cascaded generative pipeline that jointly enhances intelligibility and audio quality for target speech extraction.

- [![Demo-Page](https://img.shields.io/badge/Demo_Page-Online-brightgreen)](https://wanghelin1997.github.io/SoloSpeech-Demo/) \| <a href="https://github.com/wanghelin1997/solospeech"><img src="https://img.shields.io/github/stars/wanghelin1997/solospeech?style=social&amp;label=Code+Stars" alt=""></a> \| [![HF Space](https://img.shields.io/badge/Huggingface-Space-orange?logo=huggingface)](https://huggingface.co/spaces/OpenSound/SoloSpeech/) \| [![HF Model](https://img.shields.io/badge/Huggingface-Models-orange?logo=huggingface)](https://huggingface.co/OpenSound/SoloSpeech-models/)

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">TASLP 2026</div><img src='./images/spectral-diffusion-vocoder.jpg' alt="Singing voice synthesis pipeline from score to waveform" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Spectral Diffusion Vocoder for High-Fidelity Pitch-Accurate Singing Voice Synthesis](https://ieeexplore.ieee.org/document/11488587/) Runxuan Yang, **Kai Li**, Xiaolin Hu. **IEEE Transactions on Audio, Speech and Language Processing (TASLP), vol. 34, pp. 2504–2514, 2026.**

- SDV uses diffusion to generate a full-resolution log-magnitude spectrogram, then recovers phase separately. The two-stage vocoder improves pitch accuracy in high-register singing, including opera.

- <a href="https://github.com/aqtq314/SDV"><img src="https://img.shields.io/github/stars/aqtq314/SDV?style=social&amp;label=Code+Stars" alt="SDV code on GitHub"></a>

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">TGRS 2026</div><img src='./images/co2s.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Toward Stable Semi-Supervised Remote Sensing Segmentation via Co-Guidance and Co-Fusion](https://xavierjiezou.github.io/Co2S/) Yi Zhou, Xuechao Zou, Shun Zhang, **Kai Li**, Shiying Wang, Jingming Chen, Congyan Lang, Tengfei Cao, Pin Tao, Yuanchun Shi. **IEEE Transactions on Geoscience and Remote Sensing (TGRS) 2026.**

- Co2S fuses VLM and SSM priors via a heterogeneous dual-student architecture (CLIP + DINOv3) with semantic co-guidance, mitigating pseudo-label drift and stabilizing semi-supervised remote sensing segmentation.

- [![Project-Page](https://img.shields.io/badge/Project_Page-Online-brightgreen)](https://xavierjiezou.github.io/Co2S/) \| <a href="https://github.com/XavierJiezou/co2s"><img src="https://img.shields.io/github/stars/XavierJiezou/co2s?style=social&amp;label=Code+Stars" alt=""></a> \| [![Co2S Dataset](https://img.shields.io/badge/Huggingface-Datasets-orange?logo=huggingface)](https://huggingface.co/datasets/XavierJiezou/co2s-datasets) \| [![Co2S Model](https://img.shields.io/badge/Huggingface-Models-orange?logo=huggingface)](https://huggingface.co/XavierJiezou/co2s-models)

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">AAAI 2026</div><img src='./images/DegVoC.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[DegVoC: Revisiting Neural Vocoder from a Degradation Perspective](https://arxiv.org/abs/2412.xxxxx) Andong Li, Tong Lei, Lingling Dai, **Kai Li**, Rilin Chen, Meng Yu, Xiaodong Li, Dong Yu, Chengshi Zheng. **AAAI 2026. Singapore, Singapore.**

- DegVoC revisits neural vocoder from a degradation perspective, proposing a novel approach for high-quality speech synthesis.

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">AAAI 2026</div><img src='./images/FGNet.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[FGNet: Leveraging Feature-Guided Attention to Refine SAM2 for 3D EM Neuron Segmentation](https://arxiv.org/abs/2511.13063) Zhenghua Li, Hang Chen, Zihao Sun, **Kai Li**, Xiaolin Hu. **AAAI 2026. Singapore, Singapore.**

- FGNet leverages feature-guided attention to refine SAM2 for accurate 3D electron microscopy neuron segmentation.

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">AAAI 2026</div><img src='./images/SepPrune.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[SepPrune: Structured Pruning for Efficient Deep Speech Separation](https://arxiv.org/abs/2505.12079) Yuqi Li*, **Kai Li\***, Xin Yin, Zhifei Yang, Zeyu Dong, Zhengtao Yao, Haoyan Xu, Yingli Tian, Yao Lu. **AAAI 2026. Singapore, Singapore.**

- SepPrune proposes structured pruning techniques for efficient deep speech separation, significantly reducing model complexity while maintaining performance.

- <a href="https://github.com/itsnotacie/SepPrune"><img src="https://img.shields.io/github/stars/itsnotacie/SepPrune?style=social&amp;label=Code+Stars" alt=""></a>

</div>
</div>


# 2025

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">AVSEC 2025</div><img src='./images/BAV-MossFormer2.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[BAV-MossFormer2: Enhanced MossFormer2 for Binaural Audio-Visual Speech Enhancement](./publications/ren25_avsec.pdf) Wenze Ren, **Kai Li**, Rong Chao, Junjie Li, Zilong Huang, Shafique Ahmed, You-Jin Li, Kuo-Hsuan Hung, Syu-Siang Wang, Hsin-Min Wang, Yu Tsao. **AVSEC 2025. Rotterdam, Netherlands.**

- BAV-MossFormer2 proposes an innovative architecture for binaural audio-visual speech enhancement, featuring an enhanced stereo audio encoder with cross-attention mechanisms for channel interaction and an adaptive dynamic fusion module for context-aware audio-visual feature fusion.

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">TDSC 2025</div><img src='./images/safeear.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Critical Information Only: A Content Privacy-Preserving Framework for Detecting Audio Deepfakes](https://ieeexplore.ieee.org/document/11216043) Xinfeng Li, Yifan Zheng, Chen Yan, **Kai Li**, Chang Zeng, Xiaoyu Ji, Wenyuan Xu. **IEEE Transactions on Dependable and Secure Computing (TDSC) 2025.**

- SafeEar is a novel framework that detects deepfake audios without accessing speech content by devising a neural audio codec into a decoupling model that separates semantic and acoustic information, using only acoustic features (e.g., prosody) for privacy-preserving detection.

- <a href="https://safeearweb.github.io/Project/"><img src="https://img.shields.io/badge/Demo_Page-Online-brightgreen" alt=""></a> \| <a href="https://github.com/LetterLiGo/SafeEar"><img src="https://img.shields.io/github/stars/LetterLiGo/SafeEar?style=social&amp;label=Code+Stars" alt=""></a>

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">NeurIPS 2025</div><img src='./images/MMAR.png' alt="sym" width="50%"></div></div>
<div class='paper-box-text' markdown="1">

[MMAR: A Challenging Benchmark for Deep Reasoning in Speech, Audio, Music, and Their Mix](https://arxiv.org/abs/2505.13032) Ziyang Ma, Yinghao Ma, Yanqiao Zhu, Chen Yang, Yi-Wen Chao, Ruiyang Xu, Wenxi Chen, Yuanzhe Chen, Zhuo Chen, Jian Cong, **Kai Li**, et al. **NeurIPS 2025. San Diego, California.**

- MMAR is a comprehensive benchmark designed to evaluate Audio-Language Models' deep reasoning capabilities across multi-disciplinary audio tasks, featuring 1,000 curated audio-question-answer triplets with Chain-of-Thought rationales spanning speech, music, sound, and their mixtures.

- <a href="https://github.com/ddlBoJack/MMAR"><img src="https://img.shields.io/github/stars/ddlBoJack/MMAR?style=social&amp;label=Code+Stars" alt=""></a> \| [![Huggingface-Dataset](https://img.shields.io/badge/Huggingface-Dataset-orange?logo=huggingface)](https://huggingface.co/datasets/ddlBoJack/MMAR)

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">TGRS 2025</div><img src='./images/GDSR.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[GDSR: Global-Detail Integration Through Dual-Branch Network With Wavelet Losses for Remote Sensing Image Super-Resolution](https://ieeexplore.ieee.org/abstract/document/11192566) Qiwei Zhu, **Kai Li**, Guojing Zhang, Xiaoying Wang, Jianqiang Huang, Xilai Li. **IEEE Transactions on Geoscience and Remote Sensing (TGRS) 2025.**

- GDSR proposes a dual-branch network integrating global and detail information with wavelet losses for enhanced remote sensing image super-resolution
- [![Demo-Page](https://img.shields.io/badge/Demo_Page-Online-brightgreen)](https://doswin.github.io/GDSR/) \| <a href="https://github.com/Doswin/GDSR"><img src="https://img.shields.io/github/stars/Doswin/GDSR?style=social&amp;label=Code+Stars" alt=""></a>

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ASRU 2025</div><img src='./images/TFACM.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Time-Frequency-Based Attention Cache Memory Model for Real-Time Speech Separation](https://cslikai.cn/TFACM/) Guo Chen*, **Kai Li\***, Runxuan Yang, Xiaolin Hu. **ASRU 2025. Honolulu, Hawaii.**

- TFACM introduces an attention cache memory mechanism for causal speech separation, achieving comparable performance to state-of-the-art TF-GridNet-Causal with significantly lower complexity and fewer parameters through effective spatio-temporal relationship modeling.

- [![Demo-Page](https://img.shields.io/badge/Demo_Page-Online-brightgreen)](https://cslikai.cn/TFACM/)

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ECAI 2025</div><img src='./images/Swift-Net.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[A fast and lightweight model for Causal Audio-Visual Speech Separation.](./publications/2506.06689v2.pdf) Wendi Sang*, **Kai Li\***, Runxuan Yang, Jianqiang Huang, Xiaolin Hu. **ECAI 2025. Bologna, Italy.**

- Swift-Net model achieves real-time efficient speech separation by combining visual (lip reading) and audio information

- [![Demo-Page](https://img.shields.io/badge/Demo_Page-Online-brightgreen)](https://cslikai.cn/Swift-Net/) \| <a href="https://github.com/JusperLee/Swift-Net"><img src="https://img.shields.io/github/stars/JusperLee/Swift-Net?style=social&amp;label=Code+Stars" alt=""></a>

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICCV 2025</div><img src='./images/D2LS.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Dynamic Dictionary Learning for Remote Sensing Image Segmentation.](https://arxiv.org/abs/2503.06683) Xuechao Zou, Yue Li, Shun Zhang, **Kai Li**, Shiying Wang, Pin Tao, Junliang Xing, Congyan Lang. **ICCV 2025. Honolulu, Hawaii.**

- Tackling inter-class similarity, intra-class variability, and limited dynamic adaptability to scene changes (e.g., cloud thickness) in remote sensing segmentation, we propose a dynamic dictionary learning framework with multi-stage alternating cross-attention between image features and dictionary embeddings for dynamic refinement, plus a dictionary space contrastive constraint to boost intra-class compactness and inter-class separability—outperforming state-of-the-art on coarse/fine-grained datasets, especially LoveDA and UAVid online leaderboards.


- [![Demo-Page](https://img.shields.io/badge/Demo_Page-Online-brightgreen)](https://xavierjiezou.github.io/D2LS/) \| <a href="https://github.com/XavierJiezou/D2LS"><img src="https://img.shields.io/github/stars/XavierJiezou/D2LS?style=social&amp;label=Code+Stars" alt=""></a> 

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICME 2025</div><img src='./images/kdta.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Knowledge Transfer and Domain Adaptation for Fine-Grained Remote Sensing Image Segmentation.](https://arxiv.org/pdf/2412.06664) Shun Zhang, Xuechao Zou, **Kai Li**, Congyan Lang, Shiying Wang, Pin Tao, Tengfei Cao. **ICME 2025. Nantes, France.**

- This paper proposes a knowledge transfer and domain adaptation framework that leverages pretrained vision transformers to guide CNN-based models for fine-grained remote sensing image segmentation, achieving significant improvements through Feature Alignment and Feature Modulation modules.

- [![Demo-Page](https://img.shields.io/badge/Demo_Page-Online-brightgreen)](https://xavierjiezou.github.io/KTDA/) \| <a href="https://github.com/XavierJiezou/KTDA"><img src="https://img.shields.io/github/stars/XavierJiezou/KTDA?style=social&amp;label=Code+Stars" alt=""></a> \| [![ktda-models](https://img.shields.io/badge/Huggingface-ktda_model-orange?logo=huggingface)](https://huggingface.co/XavierJiezou/ktda-models) \| [![ktda-datasets](https://img.shields.io/badge/Huggingface-ktda_datasets-orange?logo=huggingface)](https://huggingface.co/datasets/XavierJiezou/ktda-datasets)

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICME 2025</div><img src='./images/spmamba.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[SPMamba: State-space model is all you need in speech separation.](https://arxiv.org/pdf/2404.02063) **Kai Li\***, Guo Chen*, Runxuan Yang, Xiaolin Hu. **ICME 2025. Nantes, France.**

- SPMamba revolutionizes the field of speech separation tasks by leveraging the power of **Mamba** in conjunction with the robust **TF-GridNet** infrastructure.

- [![Demo-Page](https://img.shields.io/badge/Demo_Page-Online-brightgreen)](https://cslikai.cn/SPMamba/) \| <a href="https://github.com/JusperLee/SPMamba"><img src="https://img.shields.io/github/stars/JusperLee/SPMamba?style=social&amp;label=Code+Stars" alt=""></a> \| [![MITTR News](https://img.shields.io/badge/MITTR%20News-Article-blue?logo=read-the-docs)](https://www.mittrchina.com/news/detail/13425)

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICLR 2025</div><img src='./images/sonicsim.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[SonicSim: A customizable simulation platform for speech processing in moving sound source scenarios](https://openreview.net/pdf?id=Hx2ADQLi8M) **Kai Li**, Wendi Sang, Chang Zeng, Guo Che, Runxuan Yang, Xiaolin Hu. **ICLR 2025. Singapore EXPO.**

- SonicSim is a customizable simulation platform built on Habitat-sim, designed to generate high-fidelity, diverse synthetic data for speech separation and enhancement tasks involving moving sound sources, addressing the limitations of real-world and existing synthetic datasets in acoustic realism and scalability.

- <a href="https://cslikai.cn/SonicSim/"><img src="https://img.shields.io/badge/Demo_Page-Online-brightgreen" alt=""></a> \| <a href="https://github.com/JusperLee/SonicSim"><img src="https://img.shields.io/github/stars/JusperLee/SonicSim?style=social&amp;label=Code+Stars" alt=""></a> \| [![SonicSim Docker](https://img.shields.io/badge/Docker-SonicSim-blue?logo=docker)](https://hub.docker.com/r/jusperlee1/sonicsim/tags) \| [![SonicSet](https://img.shields.io/badge/Huggingface-SonicSet-orange?logo=huggingface)](https://huggingface.co/JusperLee/SonicSet) \| [![WeChat Article](https://img.shields.io/badge/Xinzhiyuan-新智元-green?logo=wechat)](https://mp.weixin.qq.com/s/7tZDu5nDBoG1h0YuXA1C2g)

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICLR 2025</div><img src='./images/tiger.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[TIGER: Time-frequency Interleaved Gain Extraction and Reconstruction for Efficient Speech Separation](https://openreview.net/pdf?id=rzx3vcvlzj) Mohan Xu, **Kai Li***, Guo Chen, Xiaolin Hu. **ICLR 2025. Singapore EXPO.**

- TIGER is an efficient time-frequency domain speech separation model that significantly reduces parameters and computational costs by leveraging frequency band-split and multi-scale attention, achieving state-of-the-art performance while being highly lightweight.

- <a href="https://cslikai.cn/TIGER/"><img src="https://img.shields.io/badge/Demo_Page-Online-brightgreen" alt=""></a> \| <a href="https://github.com/JusperLee/TIGER"><img src="https://img.shields.io/github/stars/JusperLee/TIGER?style=social&amp;label=Code+Stars" alt=""></a> \| [![TIGER Speech Model](https://img.shields.io/badge/Huggingface-TIGER_Speech-orange?logo=huggingface)](https://huggingface.co/JusperLee/TIGER-speech) \| [![TIGER DnR Model](https://img.shields.io/badge/Huggingface-TIGER_DnR-orange?logo=huggingface)](https://huggingface.co/JusperLee/TIGER-DnR)

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICASSP 2025</div><img src='./images/apollo.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Apollo: Band-sequence Modeling for High-Quality Audio Restoration](https://arxiv.org/pdf/2409.08514) **Kai Li**, Yi Luo. **ICASSP 2025. Hyderabad, India.**

- Apollo is a generative model for high-sample-rate audio restoration that utilizes a frequency band split module to enhance audio quality, outperforming existing SR-GAN models in terms of restoration quality and computational efficiency.

- <a href="https://cslikai.cn/Apollo/"><img src="https://img.shields.io/badge/Demo_Page-Online-brightgreen" alt=""></a> \| <a href="https://github.com/JusperLee/Apollo"><img src="https://img.shields.io/github/stars/JusperLee/Apollo?style=social&amp;label=Code+Stars" alt=""></a> \| [![Apollo Model](https://img.shields.io/badge/Huggingface-Apollo-orange?logo=huggingface)](https://huggingface.co/JusperLee/Apollo) \| [![Apollo Space](https://img.shields.io/badge/Huggingface-Apollo%20Space-blue?logo=huggingface)](https://huggingface.co/spaces/patriotyk/Apollo)

</div>
</div>

# 2024

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">CCS 2024</div><img src='./images/safeear.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[SafeEar: Content Privacy-Preserving Audio Deepfake Detection](https://dl.acm.org/doi/abs/10.1145/3658644.3670285) Xinfeng Li, **Kai Li***, Yifan Zheng, Chen Yan, Xiaoyu Ji, Wenyuan Xu. **CCS 2024. Salt Lake City, U.S.A.**

- SafeEar, a novel framework that aims to detect deepfake audios without relying on accessing the speech content within.
  
- <a href="https://safeearweb.github.io/Project/"><img src="https://img.shields.io/badge/Demo_Page-Online-brightgreen" alt=""></a> \| <a href="https://github.com/LetterLiGo/SafeEar"><img src="https://img.shields.io/github/stars/LetterLiGo/SafeEar?style=social&amp;label=Code+Stars" alt=""></a> \| [![Zenodo](https://img.shields.io/badge/Zenodo-CVoiceFake_Full-blue?logo=zenodo)](https://zenodo.org/records/14062964) \| [![Zenodo](https://img.shields.io/badge/Zenodo-CVoiceFake-blue?logo=zenodo)](https://zenodo.org/records/11124319) \| [![WeChat Article](https://img.shields.io/badge/Xinzhiyuan-新智元-green?logo=wechat)](https://mp.weixin.qq.com/s/6OWv6nzYoiSRsSv79-FSbQ)


</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICML 2024</div><img src='./images/iianet.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[IIANet: an intra- and inter-modality attention network for audio-visual speech separation](https://openreview.net/pdf?id=FM61SQzF3N) **Kai Li**, Runxuan Yang, Sun Fuchun, Xiaolin Hu. **ICML 2024. Vienna, Austria.**

- Inspired by the cross-modal processing mechanism in the brain, we design intra- and inter-attention modules to integrate auditary and visual information for efficient speech separation. The model simulates audio-visual fusion in different levels of sensory cortical areas as well as higher association areas such as parietal cortex.

- <a href="https://cslikai.cn/IIANet/"><img src="https://img.shields.io/badge/Demo_Page-Online-brightgreen" alt=""></a> \| <a href="https://github.com/JusperLee/IIANet"><img src="https://img.shields.io/github/stars/JusperLee/IIANet?style=social&amp;label=Code+Stars" alt=""></a> \| [![PWC](https://img.shields.io/endpoint.svg?url=https://paperswithcode.com/badge/scanet-a-self-and-cross-attention-network-for/speech-separation-on-lrs2)](https://paperswithcode.com/sota/speech-separation-on-lrs2?p=scanet-a-self-and-cross-attention-network-for) \| [![PWC](https://img.shields.io/endpoint.svg?url=https://paperswithcode.com/badge/scanet-a-self-and-cross-attention-network-for/speech-separation-on-lrs3)](https://paperswithcode.com/sota/speech-separation-on-lrs3?p=scanet-a-self-and-cross-attention-network-for) \| [![PWC](https://img.shields.io/endpoint.svg?url=https://paperswithcode.com/badge/scanet-a-self-and-cross-attention-network-for/speech-separation-on-voxceleb2)](https://paperswithcode.com/sota/speech-separation-on-voxceleb2?p=scanet-a-self-and-cross-attention-network-for)

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Remote Sensing 2024</div><img src='https://www.mdpi.com/remotesensing/remotesensing-16-02899/article_deploy/html/images/remotesensing-16-02899-g004.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Towards Robust Pansharpening: A Large-Scale High-Resolution Multi-Scene Dataset and Novel Approach](https://www.mdpi.com/2072-4292/16/16/2899) Shiying Wang, Xuechao Zou, **Kai Li**, Junliang Xing, Tengfei Cao, Pin Tao. **Remote Sensing 2024.**

- PanBench, a high-resolution multi-scene dataset containing all mainstream satellites and comprising 5898 pairs of samples.

- <a href="https://github.com/XavierJiezou/Pansharpening"><img src="https://img.shields.io/github/stars/XavierJiezou/Pansharpening?style=social&amp;label=Code+Stars" alt=""></a> \| [![Huggingface-Dataset](https://img.shields.io/badge/Huggingface-Dataset-orange?logo=huggingface)](https://huggingface.co/datasets/XavierJiezou/pansharpening-datasets)

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ISMIR 2024</div><img src='./images/cinematic.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[The sound demixing challenge 2023–Cinematic demixing track.](https://arxiv.org/pdf/2308.06981) Stefan Uhlich, Giorgio Fabbro, Masato Hirano, Shusuke Takahashi, Gordon Wichern, Jonathan Le Roux, Dipam Chakraborty, Sharada Mohanty, **Kai Li**, Yi Luo, Jianwei Yu, Rongzhi Gu, Roman Solovyev, Alexander Stempkovskiy, Tatiana Habruseva, Mikhail Sukhovei, Yuki Mitsufuji. **ISMIR 2024.**

- This paper summarizes the cinematic demixing (CDX) track of the Sound Demixing Challenge 2023 (SDX’23). We provide a **comprehensive summary** of the challenge setup, detailing the structure of the competition and the datasets used.

- [![Sound Demixing Challenge](https://img.shields.io/badge/Sound%20Demixing-Challenge-blue?logo=audio&logoColor=white)](https://www.aicrowd.com/challenges/sound-demixing-challenge-2023/problems/cinematic-sound-demixing-track-cdx-23)

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICME 2024</div><img src='https://github.com/BastianChen/LEPrompter/raw/master/resources/leprompter_decoder.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[High-Fidelity Lake Extraction via Two-Stage Prompt Enhancement: Establishing a Novel Baseline and Benchmark.](https://arxiv.org/pdf/2308.08443) Ben Chen, Xuechao Zou, **Kai Li**, Yu Zhang, Junliang Xing, Pin Tao **ICME 2024. Niagra Falls, Canada**

- This paper presents LEPrompter, a **two-stage prompt-based** framework that enhances lake extraction from remote sensing imagery by using training prompts to improve segmentation accuracy and operating prompt-free during inference for efficient automated extraction.

- <a href="https://github.com/BastianChen/LEPrompter"><img src="https://img.shields.io/github/stars/BastianChen/LEPrompter?style=social&amp;label=Code+Stars" alt=""></a>

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">TPAMI 2024</div><img src='images/ctcnet.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[An Audio-Visual Speech Separation Model Inspired by Cortico-Thalamo-Cortical Circuits.](https://arxiv.org/abs/2212.10744) **Kai Li**, Fenghua Xie, Hang Chen, Kexin Yuan, Xiaolin Hu. **TPAMI 2024.**

- A **brain-inspired model** for audio-visual speech separation. The **state-of-the-art** model on this task.

-  [![Demo-Page](https://img.shields.io/badge/Demo_Page-Online-brightgreen)](./project/CTCNet) \| <a href="https://github.com/JusperLee/CTCNet"><img src="https://img.shields.io/github/stars/JusperLee/CTCNet?style=social&amp;label=Code+Stars" alt=""></a> \| [![Brain and Intelligence Laboratory](https://img.shields.io/badge/Brain%20and%20Intelligence%20Laboratory-脑与智能实验室-blue?logo=wechat)](https://mp.weixin.qq.com/s/Q51QOLswgVhdt2JBNI-hSQ)

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICLR 2024</div><img src='https://github.com/spkgyk/RTFS-Net/raw/master/docs/av-pipeline.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[RTFS-Net: Recurrent time-frequency modelling for efficient audio-visual speech separation.](https://arxiv.org/html/2309.17189v3) Samuel Pegg<sup>*</sup>, **Kai Li<sup>*</sup>**, Xiaolin Hu. **ICLR 2024. Vienna, Austria.**

- The core contribution of this paper is the development of the DiffCR framework, a novel **fast conditional diffusion model** for high-quality cloud removal from optical satellite images, which significantly outperforms existing models in both synthesis **quality and computational efficiency**.

- [![Demo-Page](https://img.shields.io/badge/Demo_Page-Online-brightgreen)](https://anonymous.4open.science/w/RTFS-Net/AV-Model-Demo.html) \| <a href="https://github.com/spkgyk/RTFS-Net"><img src="https://img.shields.io/github/stars/spkgyk/RTFS-Net?style=social&amp;label=Code+Stars" alt=""></a> \| [![Jiqizhixin Article](https://img.shields.io/badge/Jiqizhixin-Article-blue?logo=read-the-docs)](https://www.jiqizhixin.com/articles/2024-03-06)


</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">TGRS 2024</div><img src='https://github.com/XavierJiezou/DiffCR/raw/main/image/README/diffcr.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[DiffCR: A Fast Conditional Diffusion Framework for Cloud Removal From Optical Satellite Images.](https://arxiv.org/pdf/2308.04417) Xuechao Zou<sup>*</sup>, **Kai Li<sup>*</sup>**, Junliang Xing, Yu Zhang, Shiying Wang, Lei Jin, Pin Tao. **TGRS 2024.**

- The core contribution of this paper is the development of the DiffCR framework, a novel **fast conditional diffusion model** for high-quality cloud removal from optical satellite images, which significantly outperforms existing models in both synthesis **quality and computational efficiency**.

- [![Demo-Page](https://img.shields.io/badge/Demo_Page-Online-brightgreen)](https://xavierjiezou.github.io/DiffCR/) \| <a href="https://github.com/XavierJiezou/DiffCR"><img src="https://img.shields.io/github/stars/XavierJiezou/DiffCR?style=social&amp;label=Code+Stars" alt=""></a>

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICASSP 2024</div><img src='images/sub-to-go.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Subnetwork-to-go: Elastic Neural Network with Dynamic Training and Customizable Inference.](https://arxiv.org/pdf/2312.03464) **Kai Li**, Yi Luo. **ICASSP 2024. Seoul, Korea.**

- A method for training neural networks with **dynamic depth and width** configurations, enabling flexible extraction of subnetworks during inference **without additional training**.

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICASSP 2024</div><img src='images/leformer.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[LEFormer: A Hybrid CNN-Transformer Architecture for Accurate Lake Extraction from Remote Sensing Imagery.](https://arxiv.org/pdf/2308.04397) Ben Chen, Xuechao Zou, Yu Zhang, Jiayu Li, **Kai Li**, Pin Tao. **ICASSP 2024. Seoul, Korea.**

- The core contribution of this paper is the introduction of LEFormer, a **hybrid CNN-Transformer** architecture that effectively combines local and global features for high-precision lake extraction from remote sensing images, achieving **state-of-the-art performance and efficiency** on benchmark datasets.

- <a href="https://github.com/BastianChen/LEFormer"><img src="https://img.shields.io/github/stars/BastianChen/LEFormer?style=social&amp;label=Code+Stars" alt=""></a>

</div>
</div>

# 2023

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICIST 2023</div><img src='images/tdfnet.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[TDFNet: An Efficient Audio-Visual Speech Separation Model with Top-down Fusion.](https://arxiv.org/pdf/2401.14185) Samuel Pegg<sup>*</sup>, **Kai Li<sup>*</sup>**, Xiaolin Hu. **ICIST 2023. Cairo, Egypt.**

- TDFNet is a cutting-edge method in the field of audio-visual speech separation. It introduces a **multi-scale and multi-stage** framework, leveraging the strengths of TDANet and CTCNet. This model is designed to address the inefficiencies and limitations of existing multimodal speech separation models, particularly in real-time tasks.

- <a href="https://github.com/spkgyk/TDFNet"><img src="https://img.shields.io/github/stars/spkgyk/TDFNet?style=social&amp;label=Code+Stars" alt=""></a>

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ECAI 2023</div><img src='images/pmaa.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[PMAA: A Progressive Multi-scale Attention Autoencoder Model for High-Performance Cloud Removal from Multi-temporal Satellite Imagery.](https://arxiv.org/pdf/2303.16565.pdf) Xuechao Zou<sup>*</sup>, **Kai Li<sup>*</sup>**, Junliang Xing, Pin Tao<sup>#</sup>, Yachao Cui. **ECAI 2023. Kraków, Poland.**

- A **Progressive Multi-scale Attention Autoencoder (PMAA)** model for high-performance cloud removal from multi-temporal satellite imagery, which achieves **state-of-the-art performance** on benchmark datasets.
- [![Demo-Page](https://img.shields.io/badge/Demo_Page-Online-brightgreen)](https://xavierjiezou.github.io/PMAA/) \| <a href="https://github.com/XavierJiezou/PMAA"><img src="https://img.shields.io/github/stars/XavierJiezou/PMAA?style=social&amp;label=Code+Stars" alt=""></a>

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICLR 2023</div><img src='images/tdanet.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[An efficient encoder-decoder architecture with top-down attention for speech separation.](https://arxiv.org/pdf/2209.15200) **Kai Li**, Runxuan Yang, Xiaolin Hu. **ICLR 2023. Kigali, Rwanda.**

- **Top-down neural projections** are ubiquitous in the brain. We found that this kind of projections are very useful for solving the Cocktail Party Problem.

- [![知乎](https://img.shields.io/badge/知乎-TDANet(ICLR 2023)-0084FF.svg)](https://zhuanlan.zhihu.com/p/605100121) \| 
[![Demo-Page](https://img.shields.io/badge/Demo_Page-Online-brightgreen)](./project/TDANet) \| <a href="https://github.com/JusperLee/TDANet"><img src="https://img.shields.io/github/stars/JusperLee/TDANet?style=social&amp;label=Code+Stars" alt=""></a> <strong><span class='show_paper_citations' data='fHkHcMsAAAAJ:LkGwnXOMwfcC'></span></strong>

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">SDX Workshop 2023</div><img src='images/sdx.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[One-page Report for Tencent AI Lab’s CDX 2023 System.](https://sdx-workshop.github.io/papers/Li.pdf) **Kai Li**, Yi Luo. **SDX Workshop 2023. Paris, France.**

- We present the system of Tencent AI Lab for the Cinematic Sound Demixing Challenge 2023, which is based on a **novel neural network architecture and a new training strategy**.

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Interspeech 2023</div><img src='images/avlit.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Audio-Visual Speech Separation in Noisy Environments with a Lightweight Iterative Model.](https://arxiv.org/pdf/2306.00160) Héctor Martel, Julius Richter, **Kai Li**, Xiaolin Hu and Timo Gerkmann. **Interspeech 2023.  Dublin, Ireland.**

- An audio-visual **lightweight iterative model** for speech separation in noisy environments. AVLIT employs **Progressive Learning (PL)** to decompose the mapping between inputs and outputs into multiple steps, enhancing computational efficiency. 

- [![Demo-Page](https://img.shields.io/badge/Demo_Page-Online-brightgreen)](https://avlit-interspeech.github.io/) \| <a href="https://github.com/hmartelb/avlit"><img src="https://img.shields.io/github/stars/hmartelb/avlit?style=social&amp;label=Code+Stars" alt=""></a>

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Interspeech 2023</div><img src='images/s4m.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[A Neural State-Space Model Approach to Efficient Speech Separation.](https://arxiv.org/pdf/2305.16932) Chenchen, Chao-Han Huck Yang, **Kai Li**, Yuchen Hu, Pin-Jui Ku and Eng Siong Chng. **Interspeech 2023.  Dublin, Ireland.**

- We propose a **Neural State-Space Model (S4M)** for speech separation, which can **efficiently** separate multiple speakers.

- <a href="https://github.com/JusperLee/S4M"><img src="https://img.shields.io/github/stars/JusperLee/S4M?style=social&amp;label=Code+Stars" alt=""></a>

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICASSP 2023</div><img src='images/causal.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[On the Design and Training Strategies for RNN-based Online Neural Speech Separation Systems.](https://arxiv.org/pdf/2206.07340) **Kai Li**, Yi Luo. **ICASSP 2023. Melbourne, Australia.**

- The paper explores converting **RNN-based** offline neural speech separation systems to **online systems** with minimal performance degradation.

</div>
</div>

# 2022

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">InterSpeech 2022</div><img src='images/overss.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">
  
[On the Use of Deep Mask Estimation Module for Neural Source Separation Systems.](http://arxiv.org/pdf/2206.07347v1) **Kai Li**, Xiaolin Hu, Yi Luo. **InterSpeech 2022. Incheon, Korea.**

- We propose a **Deep Mask Estimation Module** for speech separation, which can **improve the performance** without additional computional complex.

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Neural Computation 2022</div><img src='images/nerualcom.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Inferring mechanisms of auditory attentional modulation with deep neural networks](./files/neural.pdf) Ting-Yu Kuo, Yuanda Liao, **Kai Li**, Bo Hong, Xiaolin Hu. **Neural Computation, 2022.**

- With the help of DNNs, we suggest that the projection of **top-down attention** signals to lower stages within the auditory pathway of the human brain plays a more significant role than the higher stages in solving the "cocktail party problem".

- <a href="https://github.com/liaoyd16/cocktail_lk"><img src="https://img.shields.io/github/stars/liaoyd16/cocktail_lk?style=social&amp;label=Code+Stars" alt=""></a><strong>

</div>
</div>

# 2021

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">NeurIPS 2021</div><img src='images/afrcnn.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Speech Separation Using an Asynchronous Fully Recurrent Convolutional Neural Network.](https://papers.nips.cc/paper/2021/file/be1bc7997695495f756312886f566110-Paper.pdf) Xiaolin Hu<sup>*, #</sup>, **Kai Li$^*$**, Weiyi Zhang, Yi Luo, Jean-Marie Lemercier, Timo Gerkmann. **NeurIPS 2021. Online.**

- This paper introduces an asynchronous updating scheme in a **bio-inspired recurrent neural network architecture**, significantly enhancing speech separation **efficiency and accuracy** compared to traditional synchronous methods.

- [![知乎](https://img.shields.io/badge/知乎-AFRCNN(NeuralPS 2021)-0084FF.svg)](https://zhuanlan.zhihu.com/p/508868699) \| [![Demo-Page](https://img.shields.io/badge/Sep_Demo_Page-Online-brightgreen)](./project/AFRCNN) \| [![Enh-Demo-Page](https://img.shields.io/badge/Enh_Demo_Page-Online-brightgreen)](./project/AFRCNN-Enh) \| <a href="https://github.com/JusperLee/AFRCNN-For-Speech-Separation"><img src="https://img.shields.io/github/stars/JusperLee/AFRCNN-For-Speech-Separation?style=social&amp;label=Code+Stars" alt=""></a> <strong><span class='show_paper_citations' data='fHkHcMsAAAAJ:zYLM7Y9cAGgC'></span></strong>

</div>
</div>

# 2020 and Prior


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">IET Image Processing 2020</div><img src='images/resolution_servey.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[A Survey of Single Image Super Resolution Reconstruction.](./files/A_Survey_of_Single_Image_Super_Resolution_Reconstr.pdf) **Kai Li**, Shenghao Yang, Runting Dong, Jianqiang Huang<sup>#</sup>, Xiaoying Wang. **IET Image Processing 2020.**

- This paper provides a comprehensive survey of **single image super-resolution reconstruction** methods, including **traditional methods** and **deep learning-based methods**.

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ISPA 2019</div><img src='images/lapras-GAN.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Single Image Super-resolution Reconstruction of Enhanced Loss Function with Multi-GPU Training.](./files/Single_Image_Super-Resolution_Reconstruction_of_Enhanced_Loss_Function_with_Multi-GPU_Training.pdf) Jianqiang Huang<sup>*, #</sup>, **Kai Li$^*$**, Xiaoying Wang.

- This paper proposes a **multi-GPU training** method for single image super-resolution reconstruction, which can significantly **reduce training time** and **improve performance**.

</div>
</div>

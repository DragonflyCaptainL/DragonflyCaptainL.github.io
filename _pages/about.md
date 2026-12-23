---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>

<style>
.pub-tag {
  display: inline-block;
  padding: 0.08em 0.52em;
  margin-right: 0.45em;
  border-radius: 0.38em;
  background: #eef6ff;
  color: #6fa4d8;
  font-size: 0.92em;
  font-weight: 600;
  white-space: nowrap;
}
</style>

<p style="font-size: 1.05em; line-height: 1.8;">
I am Jianwei Liu (刘建伟), an assistant researcher at Zhejiang University of Technology. I received the Ph.D. degree from the School of Cyber Science and Technology and College of Computer Science and Technology at Zhejiang University. I joined Prof. Jinsong Han’s research group in 2018, mainly focusing on Mobile computing & Wireless Sensing & IoT Security & Artificial Intelligence. I have co-authored 40+ papers in leading venues and journals, including USENIX Security, ACM MobiCom, ACM UIST, ACM SenSys, ACM MobiSys, IEEE INFOCOM, ACM UbiComp, IEEE JSAC, IEEE/ACM TON, IEEE TMC, and IEEE TDSC, with <a href='https://scholar.google.com/citations?user=X0RQ4XwAAAAJ&hl'><img src="https://img.shields.io/endpoint?url={{ url | url_encode }}&logo=Google%20Scholar&labelColor=f6f6f6&color=9cf&style=flat&label=citations"></a> over 950 citations.
<br>
If you have any questions about my research, or if you are interested in potential collaboration, please feel free to contact me via email: <u>jianweiliu@zju.edu.cn</u>.
</p>

# 🎓 Educations 

-  2021.09 - 2024.03, Ph.D. in College of Computer Science and Technology, Zhejiang University, <br>
   advised by [Prof. Jinsong Han](https://person.zju.edu.cn/en/hanjinsong).
-  2018.09 - 2021.06, Master Degree in Department of Computer Science and Technology, Xi'an Jiaotong University, <br>
   advised by [Prof. Jinsong Han](https://person.zju.edu.cn/en/hanjinsong).
-  2014.09 - 2018.06, B.E. in School of Computer Science, Northwestern Polytechnical University.

# 💼 Experience

- 2026.7 – Present, Assistant Researcher, Academy of Advanced Interdisciplinary Science and Technology, Zhejiang University of Technology.
- 2024.7 – 2026.6, Postdoctoral Researcher, College of Information Science and Electronic Engineering, Zhejiang University, and School of Information and Electrical Engineering, Hangzhou City University, working with [Prof. Guanding Yu](https://scholar.google.com/citations?hl=zh-CN&user=EMADq2wAAAAJ), [Prof. Jiantao Yuan](http://person.zucc.edu.cn/details?teacherId=8220), and Jiantao Yuan.

# ⭐ News

- 2026.12: BPB-YOLO was accepted by IEEE TMC.
- 2026.12: Heimdall and WiGen were accepted by IEEE INFOCOM 2027.
- 2026.11: ArgusEar was accepted by IEEE TDSC.
- 2026.08: SynthFi was accepted by ACM UIST 2026. We released the [<font color="blue"><u>code</u></font>](https://github.com/Percilot/SynthFi).
- 2026.04: RespirFi was accepted by IEEE IoT-J. We released the [<font color="blue"><u>demo video</u></font>](pdf/RespirFi_demo.mp4).


# 📝 Publications (\* co-first author &nbsp;&nbsp; # corresponding author)

## Conference
1. <span class="pub-tag"><font color="Red">[IEEE INFOCOM'27]</font></span> **Jianwei Liu**, Penghui Liu, Xiaoyu Wang, Xin-Wei Yao, Jinsong Han. “Towards Few-Shot WiFi Gesture Recognition via Physics-Informed High-Fidelity Data Generation”. [[<font color="blue"><u>PDF</u></font>]](pdf/.pdf) [[<font color="blue"><u>Code</u></font>]]() (CCF-A)
2. <span class="pub-tag"><font color="Red">[IEEE INFOCOM'27]</font></span> Jiyang Chen<sup>*</sup>, **Jianwei Liu<sup>*</sup>**, Rui Xiao, Leqi Zhao, Wei Gao, Jinsong Han. “Heimdall's Guard: Rooting Out Hidden Voice Recorders via Audio EM Signatures”. [[<font color="blue"><u>PDF</u></font>]](pdf/.pdf) [[<font color="blue"><u>Code</u></font>]]() (CCF-A)
1. <span class="pub-tag"><font color="Red">[ACM UIST'26]</font></span> **Jianwei Liu**, Jiatong Chen, Rui Xiao, Xing Fu, Xin-Wei Yao, Jinsong Han. “Boosting WiFi-based Gesture Recognition via High-fidelity and Behaviorally Diverse Data Synthesis”. [[<font color="blue"><u>PDF</u></font>]](pdf/SynthFi_UIST26_revision.pdf) [[<font color="blue"><u>Code</u></font>]](https://github.com/Percilot/SynthFi) (CCF-A)
2. <span class="pub-tag"><font color="Red">[IEEE INFOCOM'26]</font></span> Leqi Zhao, Luxin Shi, **Jianwei Liu<sup>#</sup>**, Rui Xiao<sup>#</sup>, Jinsong Han. “EchoFence: Non-Intrusive Forgery Detection in Video Conferencing via Ultrasonic Sensing”. [[<font color="blue"><u>PDF</u></font>]](pdf/EchoFence_INFOCOM26.pdf) (CCF-A)
3. <span class="pub-tag"><font color="Red">[IEEE GLOBECOM'25]</font></span> Qiqi Xiao, Ziqi Ye, Yinghui He, **Jianwei Liu**, Guanding Yu. “Meta-GLoc: GNN for Adaptive and Robust WiFi Localization with Meta-Learning”. [[<font color="blue"><u>PDF</u></font>]](pdf/MetaGLoc_GLOBECOM25.pdf) (CCF-C)
4. <span class="pub-tag"><font color="Red">[IEEE MASS'25]</font></span> Jiyang Chen, **Jianwei Liu**, Jinsong Han. "Argus-ear: Unconstrained-Vocabulary Sound Eavesdropping via μm-level mmWave Sensing". [[<font color="blue"><u>PDF</u></font>]](https://ieeexplore.ieee.org/abstract/document/11206040/references) (CCF C)
5. <span class="pub-tag"><font color="Red">[USENIX Security'25]</font></span> Weiye Xu, Danli Wen, **Jianwei Liu**, Zixin Lin, Yuanqing Zheng, Xian Xu, Jinsong Han. "DiskSpy: Exploring a Long-Range Covert-Channel Attack via mmWave Sensing of μm-level HDD Vibrations". [[<font color="blue"><u>PDF</u></font>]](pdf/DiskSpy_Security25.pdf) (CCF A)
6. <span class="pub-tag"><font color="Red">[CWSN'24]</font></span> Wenfan Song, **Jianwei Liu**, Jinsong Han. "EMLogger: Inferring Computer Activities via EM Side-Channel of Disks". [[<font color="blue"><u>PDF</u></font>]](pdf/EMLogger_cwsn25.pdf)
7. <span class="pub-tag"><font color="Red">[IEEE ICPADS'24]</font></span> Xinyue Fang, **Jianwei Liu**, Yike Chen, Jinsong Han. "UltraFace: Secure User-friendly Facial Authentication on Smartphones Using Ultrasound". [[<font color="blue"><u>PDF</u></font>]](pdf/UltraFace_ICPADS24.pdf) (CCF C)
8. <span class="pub-tag"><font color="Red">[ACM UbiComp'24]</font></span> Wenfan Song, **Jianwei Liu**, Jinsong Han. "PuppetMouse: Practical and Contactless Mouse Manipulation Attack via Intentional Electromagnetic Interference Injection". [[<font color="blue"><u>PDF</u></font>]](pdf/PuppetMouse_UbiComp24.pdf) [[<font color="blue"><u>Demo</u></font>]](https://files.catbox.moe/ou5xdw.mp4) (CCF A)
9. <span class="pub-tag"><font color="Red">[RAID'24]</font></span> Wenfan Song, **Jianwei Liu**, Yajie Liu, Jinsong Han. "Replay-resistant Disk Fingerprinting via Unintentional Electromagnetic Emanations". [[<font color="blue"><u>PDF</u></font>]](pdf/diskprint_raid24.pdf) (CCF B)
10. <span class="pub-tag"><font color="Red">[IEEE/ACM IWQoS'24]</font></span> Xinyue Fang, **Jianwei Liu**, Yike Chen, Xian Xu, Jinsong Han. "WristPass: Secure Wearable Continuous Authentication via Ultrasonic Sensing". [[<font color="blue"><u>PDF</u></font>]](pdf/WristPass_iwqos24.pdf) (CCF B)
11. <span class="pub-tag"><font color="Red">[IEEE/ACM IWQoS'24]</font></span> **Jianwei Liu**, Yinghui He, Weiye Xu, Yifan Xie, Jinsong Han. "Manipulating Semantic Communication by Adding Adversarial Perturbations to Wireless Channel". [[<font color="blue"><u>PDF</u></font>]](pdf/black_box_semantic_communication_iwqos24.pdf) (CCF B)
12. <span class="pub-tag"><font color="Red">[ACM MobiSys'24]</font></span> Leming Shen, Qiang Yang, Kaiyan Cui, Yuanqing Zheng, Xiaoyong Wei, **Jianwei Liu**, Jinsong Han. "FedConv: A Learning-on-Model Paradigm for Heterogeneous Federated Clients". [[<font color="blue"><u>PDF</u></font>]](pdf/FedConv_MobiSys24.pdf) [[<font color="blue"><u>Code</u></font>]](https://github.com/lemingshen/FedConv) (CCF B)
13. <span class="pub-tag"><font color="Red">[IEEE INFOCOM'24]</font></span> Leqi Zhao, Rui Xiao, **Jianwei Liu<sup>#</sup>**, Jinsong Han<sup>#</sup>. "One is Enough: Enabling One-shot Device-free Gesture Recognition with COTS WiFi". [[<font color="blue"><u>PDF</u></font>]](pdf/OneSense_infocom24.pdf) (CCF A)
14. <span class="pub-tag"><font color="Red">[IEEE MobiCom'23]</font></span> Yinghui He<sup>*</sup>, **Jianwei Liu<sup>*</sup>**, Mo Li, Guanding Yu, Jinsong Han, Kui Ren. "SenCom: Integrated Sensing and Communication with Practical WiFi". [[<font color="blue"><u>PDF</u></font>]](pdf/ISAC_mobicom23.pdf) [[Slides]](pdf/MobiCom23_isac_wifi.pptx) (CCF A)
15. <span class="pub-tag"><font color="Red">[IEEE/ACM IWQoS'23]</font></span> Xiang Zou<sup>*</sup>, **Jianwei Liu<sup>*</sup>**, Jinsong Han, Zhi Wang, Wei Xi. "WiHunter: Enabling Real-time Small Object Detection via Wireless Sensing". [[<font color="blue"><u>PDF</u></font>]](pdf/rat_IWQoS23.pdf) (CCF B)
16. <span class="pub-tag"><font color="Red">[IEEE INFOCOM'23]</font></span> Xinyue Fang<sup>*</sup>, **Jianwei Liu<sup>*</sup>**, Yike Chen, Jinsong Han, Kui Ren, Gang Chen. "Nowhere to Hide: Detecting Live Video Forgery via Vision-WiFi Silhouette Correspondence". [[<font color="blue"><u>PDF</u></font>]](pdf/Wisil_infocom23.pdf) (CCF A)
17. <span class="pub-tag"><font color="Red">[IEEE INFOCOM'23]</font></span> Xiang Zou<sup>*</sup>, **Jianwei Liu<sup>*</sup>**, Jinsong Han. "Breaking the Throughput Limit of LED-Camera Communication via Superposed Polarization". [[<font color="blue"><u>PDF</u></font>]](pdf/VLC_INFOCOM23.pdf) (CCF A)
18. <span class="pub-tag"><font color="Red">[IEEE CBD'22]</font></span> **Jianwei Liu**, Guozheng Yang, Cheng Zang, Jiajun Chen, Xianming Hu, Jingzhi Zhang, Yinghui He, Jinsong Han, Kui Ren. "Device-free Crowd Density Estimation with Off-the-shelf WiFi Traffic". [[<font color="blue"><u>PDF</u></font>]](pdf/crowd_density_estimation_CBD22.pdf)
19. <span class="pub-tag"><font color="Red">[ACM MobiCom'22]</font></span> Weiye Xu, Wenfan Song, **Jianwei Liu**, Yajie Liu, Xin Cui, Yuanqing Zheng, Jinsong Han, Xinhuai Wang, Kui Ren. "Mask Does Not Matter: Anti-Spoofing Face Authentication using mmWave without On-site Registration". [[<font color="blue"><u>PDF</u></font>]](pdf/mmface_mobicom22.pdf) (CCF A)
20. <span class="pub-tag"><font color="Red">[IEEE INFOCOM'22]</font></span> **Jianwei Liu**, Yinghui He, Chaowei Xiao, Jinsong Han, Le Cheng, Kui Ren. "Physical-World Attack towards WiFi-based Behavior Recognition". [[<font color="blue"><u>PDF</u></font>]](pdf/WiFi_attack_infocom22.pdf) (CCF A)
21. <span class="pub-tag"><font color="Red">[ACM SenSys'21]</font></span> Rui Xiao, **Jianwei Liu**, Jinsong Han, Kui Ren. "OneFi: One-Shot Recognition for Unseen Gesture via COTS WiFi". [[<font color="blue"><u>PDF</u></font>]](pdf/OneFi_SenSys21.pdf) [[<font color="blue"><u>Code</u></font>]](https://github.com/ruixiao24/onefi) (CCF A, **<font color="Red">Best Paper Award Candidate</font>**)
22. <span class="pub-tag"><font color="Red">[IEEE INFOCOM'21]</font></span> Weiye Xu, **Jianwei Liu**, Shimin Zhang, Yuanqing Zheng, Feng Lin, Jinsong Han, Fu Xiao, Kui Ren. "RFace: Anti-Spoofing Facial Authentication Using COTS RFID". [[<font color="blue"><u>PDF</u></font>]](pdf/RFace_infocom21.pdf) (CCF A, **<font color="Red">Best Paper Award Candidate</font>**)
23. <span class="pub-tag"><font color="Red">[IEEE/ACM IWQoS'21]</font></span> **Jianwei Liu**, Chaowei Xiao, Kaiyan Cui, Jinsong Han, Xian Xu, Kui Ren, Xufei Mao. "A Behavior Privacy Preserving Method towards RF Sensing". [[<font color="blue"><u>PDF</u></font>]](pdf/BPCloak_iwqos21.pdf) (CCF B)
24. <span class="pub-tag"><font color="Red">[IEEE ICDCS'21]</font></span> **Jianwei Liu**, Wenfan Song, Leming Shen, Jinsong Han, Xian Xu, Kui Ren. "MandiPass: Secure and Usable User Authentication via Earphone IMU". [[<font color="blue"><u>PDF</u></font>]](pdf/MANPass_icdcs21.pdf) (CCF B)
25. <span class="pub-tag"><font color="Red">[IEEE ICDCS'21]</font></span> **Jianwei Liu**, Xiang Zou, Feng Liu, Jinsong Han, Xian Xu, Kui Ren. "Hand-Key: Leveraging Multiple Hand Biometrics for Attack-Resilient User Authentication Using COTS RFID". [[<font color="blue"><u>PDF</u></font>]](pdf/hand_key_icdcs21.pdf) (CCF B)
26. <span class="pub-tag"><font color="Red">[CWSN'21]</font></span> Xiaobin Zhang, Yinghui He, **Jianwei Liu**, Hongzhe Xu. "Domain-Independent Behavior Recognition Using COTS WiFi". 
27. <span class="pub-tag"><font color="Red">[IEEE/ACM IWQoS'21]</font></span> **Jianwei Liu**, Xiang Zou, Jinsong Han, Feng Lin, Kui Ren. "BioDraw: Reliable Multi-Factor User Authentication with One Single Finger Swipe". [[<font color="blue"><u>PDF</u></font>]](pdf/BioDraw_iwqos20.pdf) (CCF B)

## Journal
1. <span class="pub-tag"><font color="Red">[IEEE TMC'26]</font></span> Md Mehedi Hassan Dorjoy, Xin-Wei Yao, XIng Fu, Qiang Li, **Jianwei Liu**, Xiangjie Kong. "BPB-YOLO: An Efficient Mobile Framework for Real-Time On-Device Road Damage Monitoring". [[<font color="blue"><u>PDF</u></font>]](pdf/BPB_TMC.pdf)
1. <span class="pub-tag"><font color="Red">[IEEE TDSC'26]</font></span> Jiyang Chen, **Jianwei Liu**, Jinsong Han. "Vocabulary-Unconstrained and Speaker-Robust Speech Eavesdropping via mmWave Sensing". [[<font color="blue"><u>PDF</u></font>]](pdf/TDSC_ArgusEar_R2_black.pdf)
1. <span class="pub-tag"><font color="Red">[IEEE IOT-J'26]</font></span> Hefei Wang, **Jianwei Liu<sup>#</sup>**, Yinghui He<sup>#</sup>, Guanding Yu, Jinsong Han. "High-Fidelity and Location-Robust Respiratory Waveform Monitoring with Single-Antenna WiFi". [[<font color="blue"><u>PDF</u></font>]](https://arxiv.org/pdf/2604.20397) [[<font color="blue"><u>Demo</u></font>]](pdf/RespirFi_demo.mp4) 
1. <span class="pub-tag"><font color="Red">[电子学报'26]</font></span> **刘建伟**, 陈佳彤, 姚信威, 韩劲松, “基于行为多样性数据增强的RFID手势识别技术”. [[<font color="blue"><u>PDF</u></font>]](https://www.ejournal.org.cn/previewFile?id=106574720&type=pdf&lang=zh) (CCF A)
1. <span class="pub-tag"><font color="Red">[IEEE TMC'25]</font></span> Ziqi Ye, Qiqi Xiao, **Jianwei Liu<sup>#</sup>**, Yinghui He<sup>#</sup>, Guanding Yu, Jinsong Han. "Practical WiFi Indoor Localization: Unleashing the Potential of GNNs for Accuracy and Robustness". [[<font color="blue"><u>PDF</u></font>]](https://www.researchgate.net/publication/398396057_Practical_WiFi_Indoor_Localization_Unleashing_the_Potential_of_GNNs_for_Accuracy_and_Robustness) (CCF A)
1. <span class="pub-tag"><font color="Red">[IEEE TCOM'25]</font></span> Qiqi Xiao, Ziqi Ye, Yinghui He, **Jianwei Liu**, Guanding Yu. “Meta-SimGNN: Adaptive and Robust WiFi Localization Across Dynamic Configurations and Diverse Scenarios”. [[<font color="blue"><u>PDF</u></font>]](https://arxiv.org/abs/2511.14076) (CCF B)
1. <span class="pub-tag"><font color="Red">[IEEE TDSC'25]</font></span> Wenfan Song, Weiye Xu, **Jianwei Liu**, Yuanqing Zheng, Xinhuai Wang, Xian Xu, Jinsong Han. “Anti-Spoofing and Mask-Supported Face Authentication using mmWave without On-site Registration”. [[<font color="blue"><u>PDF</u></font>]](https://ieeexplore.ieee.org/document/11176947) (CCF A)
2. <span class="pub-tag"><font color="Red">[IEEE TDSC'25]</font></span> **Jianwei Liu**, Wenfan Song, Yajie Liu, Jiantao Yuan, Guanding Yu, Jinsong Han. “Replay-resistant Few-shot Disk Authentication using Electromagnetic Fingerprint”. [[<font color="blue"><u>PDF</u></font>]](pdf/diskprint_TDSC25.pdf) (CCF A)
3. <span class="pub-tag"><font color="Red">[IEEE TMC'25]</font></span> Leming Sheng, Qiang Yang, Kaiyan Cui, Yuanqing Zheng, Xiao-Yong Wei, **Jianwei Liu**, Jinsong Han. “Hierarchical and Heterogeneous Federated Learning via a Learning-on-Model Paradigm”. [[<font color="blue"><u>PDF</u></font>]](pdf/FedConv__TMC25_.pdf) [[<font color="blue"><u>Code</u></font>]](https://github.com/lemingshen/FedConv) (CCF A)
4. <span class="pub-tag"><font color="Red">[IEEE JSAC'25]</font></span>  **Jianwei Liu**, Jiantao Yuan, Guanding Yu, Jinsong Han. “Efficient One-shot Gesture Recognition for WiFi ISAC via Aug-meta Learning”. [[<font color="blue"><u>PDF</u></font>]](pdf/OneSense_JSAC25.pdf) (CCF A)
5. <span class="pub-tag"><font color="Red">[IEEE TMC'24]</font></span> **Jianwei Liu**, Xinyue Fang, Yike Chen, Jiantao Yuan, Guanding Yu, Jinsong Han. “Real-Time Video Forgery Detection via Vision-WiFi Silhouette Correspondence". [[<font color="blue"><u>PDF</u></font>]](pdf/Wisil_TMC24.pdf) (CCF A)
6. <span class="pub-tag"><font color="Red">[IEEE JSAC'24]</font></span> Yinghui He<sup>*</sup>, **Jianwei Liu<sup>*</sup>**, Mo Li, Guanding Yu, Jinsong Han.  “Forward-Compatible Integrated Sensing and Communication for WiFi”. [[<font color="blue"><u>PDF</u></font>]](pdf/JSAC24_SenCom.pdf) (CCF A)
7. <span class="pub-tag"><font color="Red">[IEEE TMC'23]</font></span> Xiang Zou, **Jianwei Liu**, Jinsong Han, Zhi Wang. “Exploring Polarization in Hybrid Modulation for LED-Camera Communication”. [[<font color="blue"><u>PDF</u></font>]](pdf/VLC_TMC23.pdf) (CCF A)
9. <span class="pub-tag"><font color="Red">[IEEE TMC'23]</font></span> Weiye Xu, **Jianwei Liu**, Shimin Zhang, Yuanqing Zheng, Feng Lin, Fu Xiao, Jinsong Han. “Anti-Spoofing Facial Authentication Based on COTS RFID”. [[<font color="blue"><u>PDF</u></font>]](pdf/RFace_TMC23.pdf) (CCF A)
10. <span class="pub-tag"><font color="Red">[IEEE TDSC'23]</font></span> **Jianwei Liu**, Yinghui He, Chaowei Xiao, Jinsong Han, Kui Ren. “Time to think the security of WiFi-based behavior recognition systems”. [[<font color="blue"><u>PDF</u></font>]](https://ieeexplore.ieee.org/document/10080971) (CCF A)
11. <span class="pub-tag"><font color="Red">[ACM TOSN'23]</font></span> Xiaobin Zhang, Hongzhe Xu, **Jianwei Liu<sup>#</sup>**, Jinsong Han. “TomFi: Small Object Tracking Using Commodity WiFi”. [[<font color="blue"><u>PDF</u></font>]](https://dl.acm.org/doi/10.1145/3588772) (CCF B)
12. <span class="pub-tag"><font color="Red">[IEEE/ACM TON'22]</font></span> **Jianwei Liu**, Kaiyan Cui, Xiang Zou, Jinsong Han, Feng Lin, Kui Ren. “Reliable Multi-Factor User Authentication with One Single Finger Swipe”. [[<font color="blue"><u>PDF</u></font>]](pdf/BioDraw_ToN22.pdf) (CCF A)
13. <span class="pub-tag"><font color="Red">[IEEE TMC'22]</font></span> **Jianwei Liu**, Wenfan Song, Leming Shen, Jinsong Han, Kui Ren. “Secure User Verification and Continuous Authentication via Earphone IMU”. [[<font color="blue"><u>PDF</u></font>]](pdf/MANPass_TMC22.pdf) (CCF A)
14. <span class="pub-tag"><font color="Red">[IEEE TDSC'22]</font></span> **Jianwei Liu**, Xiang Zou, Leqi Zhao, Yusheng Tao, Sideng Hu, Jinsong Han, Kui Ren. “Privacy Leakage in Wireless Charging”. [[<font color="blue"><u>PDF</u></font>]](pdf/wireless_charging_TDSC22.pdf) [[<font color="blue"><u>Demo APP</u></font>]](https://github.com/403forbidden0/SecCharging) (CCF A)
15. <span class="pub-tag"><font color="Red">[IEEE TDSC'22]</font></span> **Jianwei Liu**, Chaowei Xiao, Kaiyan Cui, Jinsong Han, Xian Xu, Kui Ren. “Behavior Privacy Preserving in RF Sensing”. [[<font color="blue"><u>PDF</u></font>]](pdf/BPCloak_TDSC22.pdf) [[<font color="blue"><u>Code</u></font>]](https://github.com/DragonflyCaptainL/RF_behavior_privacy_preserving) (CCF A)
16. <span class="pub-tag"><font color="Red">[CCF Transactions on Pervasive Computing and Interaction'21]</font></span> Yike Chen, Ming Gao, Yajie Liu, **Jianwei Liu**, Xian Xu, Le Cheng, Jinsong Han. “Implement of a secure selective ultrasonic microphone jammer”. [[<font color="blue"><u>PDF</u></font>]](https://link.springer.com/article/10.1007/s42486-021-00074-2)



# 🏅 Honors and Awards
- 2025.12, Selected for the **Young Talent Support Program of the Zhejiang Association for Science and Technology (2026-2028)** (2026-2028年度浙江省科协青年人才托举培养项目)
- 2024.3，**Outstanding Graduate of the Class of 2024, Zhejiang University** (浙江大学2024届优秀毕业生)
- 2022-2023, **Guorui Scholarship, China Electronics Technology Group Corporation No.14 Research Institute** (中国电科十四所国睿奖学金)
- 2022-2023, **First-Class Academic Scholarship, Zhejiang University** (浙江大学一等学业奖学金) 
- 2022-2023, **Outstanding Graduate Student, Zhejiang University** (浙江大学优秀研究生)
- 2022, **Third Prize (Team), East China Regional, “GigaDevice Cup” 17th China Graduate Electronic Design Contest** (“兆易创新杯”第十七届中国研究生电子设计竞赛华东分赛区团队三等奖)
- 2022.8, **Second Prize, East China Regional, China Collegiate Computing Contest – Network Technology Challenge (2022)** (中国高校计算机大赛2022网络技术挑战赛华东赛区二等奖)
- 2021-2022, **National Scholarship for Doctoral Students, Zhejiang University** (浙江大学博士生国家奖学金)
- 2021-2022, **First-Class Academic Scholarship, Zhejiang University** (浙江大学一等学业奖学金) 
- 2021-2022, **Outstanding Graduate Student, Zhejiang University** (浙江大学优秀研究生)
- 2021.10, **First Prize, National Finals, China Collegiate Computing Contest – Network Technology Challenge (2021)** (中国高校计算机大赛2021网络技术挑战赛总决赛一等奖)
- 2021.05, **Best Paper Candidate**, IEEE INFOCOM
- 2021.11, **Best Paper Candidate**, ACM SenSys 
  
# 🤝 Professional Service
- Guest editor for Electronics.
- Reviewer for leading journals including IEEE JSAC, IEEE TMC, ACM TIOT, ACM TKDD, IEEE IoT-J, EAAI, and Computer Networks.
- Reviewer for international conferences including ACM CHI 2027, ACM UbiComp Demo 2026, ACM MM 2025, IEEE GLOBECOM 2024, IEEE ICPADS 2025, MSN 2024, CSAE 2023.


  

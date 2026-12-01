# Literature Review

**Unit:** MIT653 Research Methods | **Week 3 Group Work**

**Group research topic:** Internet of Things (IoT) and Smart Cities: How Cyber Security can be used in Smart Transportation Systems

**Research focus:** Intrusion detection in IoT-based traffic management systems

**Group members:** Nigel khan and abdul rehman

---

## Key Literature (Member 1)

1. Thamilarasu, G. and Chawla, S. (2019). *Towards Deep-Learning-Driven Intrusion Detection for the Internet of Things.* Sensors, 19(9), 1977. https://doi.org/10.3390/s19091977
2. Rajeh, W., Aborokbah, M., Manimurugan, S., Albalawi, U., Aljuhani, A., Younes, O. S. A. and Periyasami, K. (2025). *Improved smart city security using a deep maxout network-based intrusion detection system with walrus optimization.* PeerJ Computer Science, 11, e2743. https://doi.org/10.7717/peerj-cs.2743
3. Tariq, U. and Ahanger, T. A. (2025). *Employing SAE-GRU deep learning for scalable botnet detection in smart city infrastructure.* PeerJ Computer Science, 11, e2869. https://doi.org/10.7717/peerj-cs.2869

## Key Literature (Member 2)
Gyamfi, E. and Jurcut, A. (2022). Intrusion Detection in Internet of Things Systems: A Review on Design Approaches Leveraging Multi-Access Edge Computing, Machine Learning, and Datasets. Sensors, 22(10), 3744. https://doi.org/10.3390/s22103744
Banaamah, A. M. and Ahmad, I. (2022). Intrusion Detection in IoT Using Deep Learning. Sensors, 22(21), 8417. https://doi.org/10.3390/s22218417
Al-Matarneh, F. M. and Al-Hameli, B. A. (2026). Optimization-driven machine learning intrusion detection systems for resource-constrained Internet of Things challenges: a systematic review and future directions. PeerJ Computer Science. https://doi.org/10.7717/peerj-cs.4048

## Summary of Key Insights (Member 1)

| # | Paper | Type / Year | Method | Key findings | Research gap | Contribution to our topic |
|---|-------|-------------|--------|--------------|--------------|---------------------------|
| 1 | Thamilarasu & Chawla, *Towards Deep-Learning-Driven Intrusion Detection for the IoT* | Foundational, 2019 | Anomaly-based IDS using a deep learning algorithm, independent of IoT protocol and network structure | Detects malicious IoT traffic in near real time without prior knowledge of threats; experiments show real intrusions are detected effectively | Built for IoT in general, not for transportation; does not cover newer datasets or edge-device limits | Gives the basic idea of deep learning + anomaly detection for protecting IoT networks |
| 2 | Rajeh et al., *Improved smart city security using a deep maxout network-based IDS with walrus optimization* | Recent advancement, 2025 | Recursive feature elimination + Deep Maxout Network tuned by Walrus Optimization; CIC-IDS-2018, CIC-DDoS-2019 and real Raspberry Pi data from a public transport network (Tabuk, Saudi Arabia) | About 98.06% accuracy, 98.50% detection rate, 98.81% precision, 98.24% specificity, 98.57% F1-score | Public datasets not clearly IoT/smart-city specific; delay and energy use not reported in detail; mainly DDoS attacks | Closest paper to our question: a working IDS for smart public transport that stays light for small devices |
| 3 | Tariq & Ahanger, *Employing SAE-GRU deep learning for scalable botnet detection in smart city infrastructure* | Key challenges (scalability, efficiency), 2025 | Stacked Autoencoder + GRU hybrid; pruning, weight quantization, truncated backpropagation; tested in an emulated smart city network | Scalable, resource-efficient botnet detection with low delay; resilient to new (zero-day) attacks | Tested in an emulation, not a live transport system; botnet focus; adaptive security left as future work | Shows how to make deep learning detection fast and light for networks with many small IoT devices |
| 4 | Gyamfi & Jurcut, Intrusion Detection in IoT Systems: A Review on Design Approaches Leveraging MEC, ML, and Datasets | Foundational review, 2022 | Review of network intrusion detection systems and security practices for IoT, based on multi-access edge computing and machine learning; reviews datasets and metrics | Gives an overview of IoT NIDS approaches, datasets and metrics, and proposes a security framework for resource-constrained IoT using edge computing | A review and framework, not a tested system; not focused on traffic management | Background, datasets and the edge-based design idea for our topic | | 5 | Banaamah & Ahmad, Intrusion Detection in IoT Using Deep Learning | Experimental comparison, 2022 | CNN, LSTM and GRU models evaluated on a standard IoT intrusion dataset and compared with existing approaches | Compares the deep learning methods and identifies the best one for IoT intrusion detection | Single benchmark dataset; no transportation traffic; device limits not covered | Helps choose and justify the model for the detection part of our research | 
| 6 | Al-Matarneh & Al-Hameli, Optimization-driven ML IDS for resource-constrained IoT: a systematic review | Recent challenges review, 2026 | Systematic review of 118 articles on ML/DL intrusion detection with optimization algorithms for feature selection | Detection is strong, but deployment is limited by computing load, energy use and real-time needs | General IoT, not smart transportation; no system tested by the authors | Shows the main challenges and future directions our research question should keep in mind |
## Common Themes Across the Papers
 
| Theme | Paper 1 | Paper 2 | Paper 3 | Paper 4 | Paper 5 | Paper 6 |
|-------|:---:|:---:|:---:|:---:|:---:|:---:|
| Deep learning / ML for intrusion detection | Yes | Yes | Yes | Yes | Yes | Yes |
| Lightweight / resource-friendly design | Partly | Yes | Yes | Yes (edge) | No | Yes |
| Real-time detection | Yes | Yes | Yes | Partly | No | Yes |
| Smart city / transportation context | General IoT | Yes | Yes | Mentioned | No | General IoT |
| Datasets and evaluation | No | Yes | No | Yes | Yes | Partly |
| Gap: no live transport data, delay/energy not reported, unknown attacks | Yes | Yes | Yes | Yes | Yes | Yes |
 
---

## Literature Map

```mermaid
flowchart TD
    T["Intrusion detection for IoT-based smart transportation systems"]
 
    T --> A["Theme 1: Deep learning / ML for IDS"]
    T --> B["Theme 2: Lightweight, resource-friendly design"]
    T --> C["Theme 3: Real-time detection"]
    T --> D["Theme 4: Smart city and transport context"]
    T --> F["Theme 5: Datasets, evaluation and edge deployment"]
    T --> E["Theme 6: Common gaps"]
 
    A --> P1["Thamilarasu and Chawla (2019)"]
    A --> P2["Rajeh et al. (2025)"]
    A --> P3["Tariq and Ahanger (2025)"]
    A --> P5["Banaamah and Ahmad (2022)"]
    A --> P4["Gyamfi and Jurcut (2022)"]
    A --> P6["Al-Matarneh and Al-Hameli (2026)"]
 
    B --> P2
    B --> P3
    B --> P4
    B --> P6
 
    C --> P1
    C --> P2
    C --> P3
    C --> P6
 
    D --> P2
    D --> P3
 
    F --> P4
    F --> P5
    F --> P2
 
    E --> G["Research gap: IDS tested on real transport data with low delay and energy use, and able to catch new attacks"]
    P1 -.-> E
    P2 -.-> E
    P3 -.-> E
    P4 -.-> E
    P5 -.-> E
    P6 -.-> E
```
 

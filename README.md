<div align="center">

```mermaid
flowchart LR
    ML["Machine Learning"]

    ML --> SL["Supervised Learning"]
    ML --> UL["Unsupervised Learning"]
    ML --> SSL["Semi-Supervised Learning"]
    ML --> SELF["Self-Supervised Learning"]
    ML --> RL["Reinforcement Learning"]

    SL --> SL1["Classification"]
    SL --> SL2["Regression"]

    UL --> UL1["Clustering"]
    UL --> UL2["Dimensionality Reduction"]
    UL --> UL3["Association Mining"]

    SSL --> SSL1["Label Propagation"]
    SSL --> SSL2["Pseudo-Labeling"]
    SSL --> SSL3["Consistency Regularization"]

    SELF --> SELF1["Contrastive Learning"]
    SELF --> SELF2["Masked Prediction"]
    SELF --> SELF3["Predictive Pretraining"]

    RL --> RL1["Value-Based Methods"]
    RL --> RL2["Policy-Based Methods"]
    RL --> RL3["Actor-Critic Methods"]

    classDef root fill:#263238,color:#fff,stroke:#111,stroke-width:2px
    classDef paradigm fill:#1565C0,color:#fff
    classDef task fill:#E3F2FD,color:#111,stroke:#1565C0

    class ML root
    class SL,UL,SSL,SELF,RL paradigm
    class SL1,SL2,UL1,UL2,UL3,SSL1,SSL2,SSL3,SELF1,SELF2,SELF3,RL1,RL2,RL3 task
```

# **`Awesome`** Machine Learning Resources
</div>

[![YouTube](https://img.shields.io/badge/YouTube-%23FF0000.svg?style=for-the-badge&logo=YouTube&logoColor=white)]() 
[![Reddit](https://img.shields.io/badge/Reddit-FF4500?style=for-the-badge&logo=reddit&logoColor=white)]()

<p align="center">
    <a href="https://github.com/cybersecurity-dev/"><img height="25" src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/github.svg" alt="GitHub"></a>
    &nbsp;
    <a href="https://www.youtube.com/@CyberThreatDefence"><img height="25" src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/youtube.svg" alt="YouTube"></a>
    &nbsp;
    <a href="https://cyberthreatdefence.com/my_awesome_lists"><img height="20" src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/blog.svg" alt="My Awesome Lists"></a>
    <img src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/bar.gif">
</p>

## 📖 Contents
- [Books](#books)
- [Courses](#courses)
- [Videos](#videos)
- [Blogs](#blogs)
- [My Other Awesome Lists](#my-other-awesome-lists)
- [Contributing](#contributing)
- [Contributors](#contributors)

> Supervised Learning
```mermaid
flowchart LR
    A["Labeled Dataset<br/>(X, Y)"]
    --> B["Model Training"]

    B --> C["Trained Model"]

    D["New Input X"]
    --> C

    C --> E{"Prediction Type"}

    E --> F["Classification<br/>Discrete Label"]
    E --> G["Regression<br/>Continuous Value"]

    F --> H["Benign / Malware"]
    G --> I["Predicted Traffic Volume"]

    style A fill:#1565C0,color:#fff
    style B fill:#00897B,color:#fff
    style C fill:#6A1B9A,color:#fff
    style E fill:#FFF3E0,color:#111
```
### Books
* [AI Engineering: Building Applications with Foundation Models](https://www.amazon.com/AI-Engineering-Building-Applications-Foundation/dp/B0DWHRL19D)
* [Machine Learning with PyTorch and Scikit-Learn: Develop machine learning and deep learning models with Python](https://www.amazon.com/Machine-Learning-PyTorch-Scikit-Learn-learning/dp/1801819319)
* [Hands-On Machine Learning with Scikit-Learn, Keras, and TensorFlow: Concepts, Tools, and Techniques to Build Intelligent Systems](https://www.amazon.com/Hands-Machine-Learning-Scikit-Learn-TensorFlow/dp/1098125975)
* [Designing Machine Learning Systems: An Iterative Process for Production-Ready Applications](https://www.amazon.com/Designing-Machine-Learning-Systems-Production-Ready/dp/1098107969)

> Unsupervised Learning
```mermaid
flowchart TD
    A["Unlabeled Dataset"]
    --> B{"Learning Objective"}

    B --> C["Clustering"]
    B --> D["Dimensionality Reduction"]
    B --> E["Association Mining"]
    B --> F["Anomaly Detection"]

    C --> C1["K-Means"]
    C --> C2["DBSCAN"]
    C --> C3["HDBSCAN"]

    D --> D1["PCA"]
    D --> D2["UMAP"]
    D --> D3["Autoencoder"]

    E --> E1["Apriori"]
    E --> E2["FP-Growth"]

    F --> F1["Isolation Forest"]
    F --> F2["Local Outlier Factor"]

    classDef main fill:#263238,color:#fff
    classDef category fill:#00897B,color:#fff
    classDef method fill:#E0F2F1,color:#111

    class A main
    class B category
    class C,D,E,F category
    class C1,C2,C3,D1,D2,D3,E1,E2,F1,F2 method
```

### Courses
* [Introduction to Machine Learning by `Google`](https://developers.google.com/machine-learning/intro-to-ml) - Introduction to Machine Learning. This course introduces machine learning (ML) concepts. This course does not cover how to implement ML or work with data.
* [Machine Learning for Beginners - A Curriculum by `Microsoft`](https://github.com/microsoft/ML-For-Beginners) - 12 weeks, 26 lessons, 52 quizzes, classic Machine Learning for all.
* [Machine Learning Crash Course by `Google`](https://developers.google.com/machine-learning/crash-course) - Google's fast-paced, practical introduction to machine learning, featuring a series of animated videos, interactive visualizations, and hands-on practice exercises.
* [Machine Learning Glossary: ML Fundamentals by `Google`](https://developers.google.com/machine-learning/glossary/fundamentals)
* [Text Classification by `Google`](https://developers.google.com/machine-learning/guides/text-classification)

> Semi-Supervised Learning
```mermaid
flowchart LR
    A["Small Labeled Dataset"]
    --> C["Semi-Supervised Training"]

    B["Large Unlabeled Dataset"]
    --> C

    C --> D["Learned Model"]

    D --> E["Classification / Prediction"]

    style A fill:#1565C0,color:#fff
    style B fill:#EF6C00,color:#fff
    style C fill:#00897B,color:#fff
    style D fill:#6A1B9A,color:#fff
```

### Videos
- [Introduction to Machine Learning by MIT OpenCourseWare](https://youtu.be/h0e2HAPTGF4?si=A2_rYyQqxRi5te_v)


> Self-Supervised Learning
```mermaid
flowchart LR
    A["Unlabeled Data"]
    --> B["Pretext Task"]

    B --> C["Self-Supervised Training"]

    C --> D["Pretrained Encoder"]

    D --> E["Learned Representations"]

    E --> F["Downstream Task"]

    F --> G["Classification"]
    F --> H["Clustering"]
    F --> I["Anomaly Detection"]

    style A fill:#455A64,color:#fff
    style B fill:#1565C0,color:#fff
    style C fill:#00897B,color:#fff
    style D fill:#6A1B9A,color:#fff
```

### Blogs



##

### My Other Awesome Lists
You can access the my other awesome lists [here](https://cyberthreatdefence.com/my_awesome_lists)

### Contributing
[Contributions of any kind welcome, just follow the guidelines](contributing.md)!

### Contributors
[Thanks goes to these contributors](https://github.com/cybersecurity-dev/awesome-machine-learning-resources/graphs/contributors)!

### License
[![CC0](http://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](http://creativecommons.org/publicdomain/zero/1.0)

[🔼 Back to top](#awesome-machine-learning-resources)

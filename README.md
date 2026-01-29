# Domain Adversarial Networks based on Prototype Learning for EEG-based Cross-Corpus Decision Boundary Optimization
*   A Pytorch implementation of our under reviewed paper "Domain Adversarial Networks based on Prototype Learning for EEG-based Cross-Corpus Decision Boundary Optimization".
# Installation
*   Python 3.8
*   Pytorch 2.0.0
*   NVIDIA CUDA 11.8
*   NVIDIA CUDNN 8700
*   Numpy 1.24.3
*   Scikit-learn 0.22.1
*   scipy 1.5.2 
*   GPU NVIDA GeForce RTX 3090
# Databases
*   [SEED](https://bcmi.sjtu.edu.cn/~seed/index.html ""), [SEED-IV](https://bcmi.sjtu.edu.cn/~seed/seed-iv.html ""), [SEED-V](https://bcmi.sjtu.edu.cn/~seed/seed-v.html ""), [MDD](https://figshare.com/articles/dataset/EEG_Data_New/4244171/1 "") 
# Training
*   Data Process Module: DataProcess.py
*   Basic architecture definition file: Basic_Architecture.py
*   Implementation of domain adversarial training: adversarial.py
*   LoP module definition file : LoP.py
*   CoP module definition file: Cop.py
*   Pipeline of the LoP and CoP: Operation_LoP_CoP.py
*   Mcd_PL model definition file: MaP.py
*   Pipeline of the Mcd_PL : Operation_MaP.py
*   Trained module in MaP (source domain: SEED,target domain: SEED_V): model.pth, ada_Classifity.pth and rms_Classifity.pth
# Usage
*   After modify setting (path, etc), just run the main function in the Operation_LoP_CoP.py or Operation_MaP.py

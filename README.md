# FedNODE

Code of the IEEE TPAMI paper:  
**"Hierarchical Information Embeddings with Neural ODEs for Personalized Federated Learning"**

---

## 🔧 Requirements

### 1. PyTorch Installation

FedNODE is developed with **PyTorch 1.11.0 (CUDA 11.3)**.  
It is also compatible with **PyTorch 2.0+**.

#### Option 1: pip installation
```bash
pip install torch==1.11.0+cu113 torchvision==0.12.0+cu113 torchaudio==0.11.0 \
--extra-index-url https://download.pytorch.org/whl/cu113
```

#### Option 2: conda installation
```bash
conda install pytorch==1.11.0 torchvision==0.12.0 torchaudio==0.11.0 \
cudatoolkit=11.3 -c pytorch
```

---

### 2. Other Dependencies

Install the following packages:

- absl-py  
- cachetools  
- calmsize  
- google-auth  
- google-auth-oauthlib  
- grpcio  
- markdown  
- memory-profiler  
- oauthlib  
- opacus  
- opencv-python  
- pandas  
- protobuf  
- psutil  
- pyasn1  
- pyasn1-modules  
- pytorch-memlab  
- pytz  
- requests-oauthlib  
- rsa  
- seaborn  
- tensorboard  
- tensorboard-data-server  
- tensorboard-plugin-wit  
- torch  
- torch-tb-profiler  
- torchvision  
- ttach  
- urllib3  
- werkzeug  
- torchdiffeq  
- einops  
- torchviz  

---

## 📂 Dataset Preparation

Please prepare the following datasets before running the code:

- Fashion-MNIST  
- CIFAR-10  
- CIFAR-100  
- Tiny-ImageNet  

---

## 🚀 Running the Code

```bash
screen -S f1
conda activate fl
cd ./system
python main.py -data Cifar10 -m cnn -algo FedNODE -nb 10 -gr 2000 -did 0
```

---

## 📚 Code References

This project builds upon and is inspired by the following repositories:

- https://github.com/rtqichen/torchdiffeq  
- https://github.com/huggingface/transformers  
- https://github.com/lxcnju/FedRepo  
- https://github.com/TsingZ0/FedALA  
- https://github.com/AvivSham/pFedHN  
- https://github.com/yuetan031/FedProto  
- https://github.com/TsingZ0/PFLlib  

# NNCF Quick Start

### Installation
```
cd ~
git clone https://github.com/vuiseng9/openvino_training_extensions
conda activate py369
cd ${HOME}/openvino_training_extensions/pytorch_toolkit/nncf
pip install -e .
# do verify installation, test import of nncf in ipython
```

### Reproduce Examples
```
# Warning: some configs use mobilenetv2 name which doesn't have a corresponding pretrained model. 
# Please change to mobilenet_v2

cd ${HOME}/openvino_training_extensions/pytorch_toolkit/nncf/examples/classification

# Quantizing Mobilenet_v2
python main.py \
    -m train \
    --pretrained \
    --config configs/quantization/mobilenetv2_imagenet_int8.json \
    --data /data/datasets/imagenet_jpeg/ilsvrc2012/torchvision/

# Pruning Mobilenet_v2
python main.py \
    -m train \
    --pretrained \
    --config configs/sparsity/mobilenetv2_imagenet_const_sparsity.json \
    --data /data/datasets/imagenet_jpeg/ilsvrc2012/torchvision/
```

# SD_generation

## Install environment
---
```bash
conda env create -f environment.yml
---
## Train SDXL
Change the data path (export TRAIN_DIR=datapath) in full_finetune_SDXL.sh 
```bash
bash full_finetune_SDXL.sh

## Generation image
After training, edit your configuration or script to set the lora_path to the checkpoint produced by training.
For example:

lora_path = "./checkpoints/sdxl_lora/checkpoint-20000"
```bash
python test_text_lora.py

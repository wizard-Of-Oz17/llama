# Llama-3B Voice Ordering Intent & Entity Trainer

A clean, minimal project for fine-tuning Llama-3B using QLora PEFT for intent classification and entity labeling on voice ordering data.

## Project Structure

```
llama3b-intent-entity-trainer/
├── src/
│   ├── config.py                    # Training configuration
│   ├── data_processor.py            # Generic data processor  
│   ├── voice_data_processor.py      # Voice ordering data processor
│   ├── model_utils.py               # Model setup and training utilities
│   └── inference.py                 # Inference utilities
├── data/                            # Sample data files
├── notebooks/                       # Jupyter notebooks (if needed)
├── results/                         # Training outputs
├── requirements.txt                 # Dependencies
├── train.py                         # Generic training script
├── train_voice_ordering.py          # Voice ordering training script
└── README.md                        # This file
```

## Installation

1. Install dependencies:
```bash
pip install -r requirements.txt
```

## Voice Ordering Data Format

The project expects data in the following format:
- `intent_label.txt`: List of intent labels
- `slot_label.txt`: List of slot labels (BIO format)
- `train/dev/test/` folders each containing:
  - `seq.in`: Input text (one sentence per line)
  - `label`: Intent labels (one per line)
  - `seq.out`: Slot labels (BIO format, space-separated tokens)

## Usage

### Training with Voice Ordering Data

```bash
python train_voice_ordering.py
```

This will:
1. Load the voice ordering dataset
2. Setup quantization and LoRA configuration
3. Train the model
4. Save the fine-tuned model to `./results`
5. Test inference on sample data

### Training with Custom Data

For custom CSV data with columns `[text, intent, entities]`:

```bash
python train.py
```

## Configuration

Modify `src/config.py` to adjust training parameters:

- **Model**: `model_name = "meta-llama/Llama-3B"`
- **LoRA**: `lora_r`, `lora_alpha`, `lora_dropout`
- **Training**: `num_train_epochs`, `learning_rate`, `batch_size`
- **Quantization**: 4-bit quantization settings

## Features

- **QLora PEFT Training**: Efficient fine-tuning with 4-bit quantization
- **Voice Ordering Support**: Built-in support for BIO slot labeling
- **GPU Memory Optimization**: Gradient checkpointing and memory clearing
- **Flexible Data Processing**: Support for both generic and voice-specific formats
- **Easy Inference**: Simple interface for intent and entity extraction

## Requirements

- Python 3.8+
- CUDA-compatible GPU
- 8GB+ VRAM recommended

## Model Output Format

```
Intent: place_order
Entities: [
  {"entity": "SELLER", "value": "bharat sons"},
  {"entity": "QUANTITY", "value": "57"},
  {"entity": "PRODUCT", "value": "fresho - lemoni (250ml x 24)"}
]
```

## Voice Ordering Intents

- `add_to_cart`: Add items to cart
- `cancel_order`: Cancel existing order
- `edit_order`: Modify existing order  
- `place_order`: Create new order
- `repeat_order`: Repeat previous order

## Entity Types

- `BRAND`: Product brand
- `PRODUCT`: Product name/description
- `QUANTITY`: Item quantity
- `SELLER`: Seller/vendor name# llama

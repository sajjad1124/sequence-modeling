# Bangla Text Generation with LSTM

A character-level LSTM model built with PyTorch to generate Bangla (Bengali) poetry in the style of Rabindranath Tagore.

This project demonstrates how recurrent neural networks — specifically LSTMs — can learn complex Unicode-based character dependencies and generate stylistically coherent Bangla text.

---

## ✨ Project Overview

Bangla script contains:

- Complex Unicode characters (U+0980–U+09FF)
- Vowel diacritics (মাত্রা)
- Conjunct characters (যুক্তাক্ষর)
- Long-range grammatical dependencies

Vanilla RNNs struggle with vanishing gradients.  
LSTMs solve this using memory cells and gated mechanisms:

Embedding → Dropout → 2-Layer LSTM → Dropout → Linear

The model is trained at the **character level**, allowing it to learn:

- Poetic rhythm
- Structural patterns
- Stylistic flow
- Bangla orthographic rules

---

## 📂 Dataset

The dataset consists of selected poems by **Rabindranath Tagore**, repeated to increase training size (~14K+ characters).

Example training text:

আমার সোনার বাংলা, আমি তোমায় ভালোবাসি...
আলো আমার আলো ওগো আলো ভুবন ভরা...
যদি তোর ডাক শুনে কেউ না আসে তবে একলা চলো রে...

---

## 🧠 Model Architecture

```text
Input (character IDs)
    ↓
Embedding Layer (128)
    ↓
Dropout (0.35)
    ↓
2-Layer LSTM (Hidden size: 512)
    ↓
Dropout
    ↓
Linear Layer → Vocabulary logits

# African Dish Classifier

A CNN-based image classification model that recognizes African dishes using transfer learning. Deployed as an interactive web demo on Hugging Face Spaces.

## Model Performance

- **Accuracy**: 98%
- **Architecture**: ResNet50 (transfer learning fine-tuned)
- **Inference**: <100ms per image on CPU

## Features

- Real-time image classification via web interface
- Transfer learning approach (pre-trained backbone, task-specific head)
- Production-ready inference serving
- Mobile-friendly interactive demo

## Tech Stack

- **Framework**: PyTorch
- **Training**: Custom fine-tuning pipeline
- **Deployment**: Hugging Face Spaces
- **Frontend**: Gradio

## Demo

Try it live: [African Dish Classifier on Hugging Face](https://bigembee-african-food-classifier.hf.space)

## What I Learned

This project reinforced how transfer learning can achieve high accuracy with reasonable datasets. Key takeaway: understanding when to use pre-trained weights vs. training from scratch is crucial for practical ML systems.

## Repository

[View code on GitHub](https://github.com/bigembee)

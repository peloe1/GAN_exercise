# I designed this exercise set as a teaching assistant for the course ''Deep Generative Models" at Aalto University last year.

# GAN Exercise Set – DCGAN, LSGAN & cGAN (MNIST)

A curated, hands-on exercise set exploring **Generative Adversarial Networks (GANs)** through practical implementation and experimentation.

This project showcases structured exercises I designed to teach and demonstrate:

- Conditional GAN (CGAN)
- Deep Convolutional GAN (DCGAN)
- Least Squares GAN (LSGAN)

All models are trained and evaluated on the **MNIST** handwritten digit dataset.

---

## Overview

This repository is designed as a learning-oriented deep dive into GAN architectures and training behavior.

Each exercise focuses on:

- Understanding adversarial objectives
- Stabilizing GAN training
- Architecture design choices
- Loss function variants
- Conditional generation
- Convolutional generator/discriminator design

The exercises progressively build intuition about why different GAN variants behave differently.

---

## Implemented Architectures



---

### 1. Deep Convolutional GAN (DCGAN)

- Convolutional generator and discriminator
- Batch normalization
- Strided convolutions
- Stable training heuristics
- No fully connected hidden layers

Implements the architectural guidelines from the original DCGAN paper (https://arxiv.org/pdf/1511.06434).

---

### 2. Least Squares GAN (LSGAN)

- Replaces BCE loss with least-squares loss
- Reduces vanishing gradients
- Produces smoother training dynamics
- Often yields higher-quality samples on MNIST

### 3. Conditional GAN (CGAN)

- Label-conditioned generator and discriminator
- Embedding of class labels
- Controlled digit generation
- Demonstrates conditional adversarial learning

---

## Dataset

All experiments use:

- MNIST (28×28 grayscale handwritten digits)
- 60,000 training images
- 10,000 test images
- 10 classes (digits 0–9)

---

## Learning Objectives

This exercise set helps develop understanding of:

- Adversarial training dynamics
- Mode collapse
- Loss landscape differences
- Stability improvements across GAN variants
- Generator vs discriminator capacity balancing
- Conditioning mechanisms

---

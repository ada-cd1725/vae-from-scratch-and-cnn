# Variational Autoencoder (VAE)

This project presents a theoretical and practical implementation of a
Variational Autoencoder (VAE), developed as part of the APST2 course
at École Centrale de Nantes.

## Overview

The project covers:

- Classical autoencoders and their limitations
- Probabilistic formulation of VAEs
- Variational inference and ELBO derivation
- Reparameterization trick
- Practical VAE training
- CNN-based encoder/decoder architecture
- Image generation experiments
- Limitations and comparison with GANs

## Theoretical Foundations

The VAE framework is based on:

- Latent variable modeling
- Bayesian inference
- Variational approximation of intractable posteriors
- Evidence Lower Bound (ELBO) maximization

The objective is to maximize:

L(x) = E_q(z|x)[log p(x|z)] − KL(q(z|x) || p(z))

## Implementation

The notebook includes:

- Encoder and decoder neural networks
- Gaussian latent space modeling
- Reparameterization trick implementation
- ELBO-based loss optimization
- Image reconstruction and generation
- CNN-based architecture for structured data

## Results

The model demonstrates:

- Structured latent space learning
- Image reconstruction capability
- Generative sampling from latent space

Limitations discussed include:

- Blurry reconstructions
- KL–reconstruction trade-off
- Comparison with GAN performance

## Project Structure

- notebooks/ : Training and experimentation
- report/ : Final presentation slides

## Authors

Pierre Dobeli
Camille Davoine
Mathieu Faessel

APST2 – École Centrale de Nantes

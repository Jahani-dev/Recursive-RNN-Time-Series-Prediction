# Recursive RNN Signal Prediction - Time Series Forecasting

This project demonstrates how to use a simple Recurrent Neural Network (RNN) to **predict future values** of a noisy sine wave through **recursive forecasting**.

---

## Overview

We simulate a clean sinusoidal signal, add Gaussian noise, and train an RNN model to learn the underlying trend. The RNN is then used to recursively predict future values, feeding each prediction back into the model.

---

## What is Recursive Forecasting?

Unlike one-shot prediction, recursive forecasting generates one step at a time and feeds that prediction back as input to predict the next step.

This allows the model to:
- Predict **multiple steps into the future**
- Operate in **real-time or streaming** scenarios

---

## Model Architecture

- **Input**: Sequence of `window_size` time steps
- **RNN**: Single-layer `SimpleRNN` with 50 units
- **Output**: 1 neuron (next time step)
- **Loss**: Mean Squared Error (MSE)
- **Optimizer**: Adam

---

## Results Visualization

![Recursive_RNN_Prediction](Recursive_RNN_Prediction.png)
- The model is trained on 70% of the data and predicts the future 350 steps recursively. The plot shows:
- Gray: True signal
- Blue: Recursive predictions
- Light curve: Noisy input

This showcases how well the RNN can track the original signal over time.

--- 

## Author

Sahar Jahani
GitHub: @Jahani-de

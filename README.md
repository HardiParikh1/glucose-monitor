# Non-Invasive Glucose Tracker

A wrist-worn prototype that estimates blood glucose **using near-infrared light instead of needles**.

## How it works

- Glucose absorbs NIR light, so **higher glucose means less light reflected back** (strongest around 940 nm)
- The device reads **18 light channels (410–940 nm)** every 5 minutes and streams them over Bluetooth
- ML models learn to map those readings to real glucose values from a CGM

## Results

- **SVR** performed best, reaching **R² = 0.70** on the initial data
- Accuracy dropped with more, noisier data (R² 0.25), so better hardware is the next step

## Tech

Python · pandas · scikit-learn · TensorFlow/Keras · matplotlib · Bluetooth (nRF Connect)

## Contents

- `non-invasive-glucose-tracking.ipynb`: analysis and models
- `Device/`: device files
- `FinalPresentation.pdf`: final presentation

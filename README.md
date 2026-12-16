# Predicting the steering angle from a dashcam

A neural network that looks at a single road image and predicts how far to turn the steering wheel. It uses the architecture from NVIDIA's end-to-end driving work.

![A steering wheel turning with the predicted angle](self_driving_car_gif.gif)

This is an adaptation of [SullyChen/Autopilot-TensorFlow](https://github.com/SullyChen/Autopilot-TensorFlow), and most of the code comes from there. The original is MIT licensed, copyright (c) 2016 Sully Chen.

## How it works

- **Input:** the bottom 150 rows of each frame, resized to 200 x 66.
- **Network:** five convolutional layers, then fully connected layers, with one output: the steering angle.
- **Training:** 30 epochs with Adam, on the first 80% of the drive. The last 20% is kept for testing.

## Run it

This is 2018 code. It needs TensorFlow 1 and a SciPy version older than 1.3, because newer ones removed the image functions it uses.

1. Download "Dataset 1" from [driving-datasets](https://github.com/SullyChen/driving-datasets) and unpack it as `driving_dataset/`. The newer 2018 dataset adds timestamps, which this code cannot read.
2. Train the model, which is saved in `save/`:

   ```bash
   python train.py
   ```

3. See the predictions next to the real angles on the test part of the drive:

   ```bash
   python run_dataset.py
   ```

`python run.py` does the same with a live camera. Press `q` to stop either one.

No trained model is included, so train first. This is a learning project, not something to use in a real car.

## Papers

- [End to End Learning for Self-Driving Cars](https://arxiv.org/abs/1604.07316)
- [Explaining How a Deep Neural Network Trained with End-to-End Learning Steers a Car](https://arxiv.org/abs/1704.07911)

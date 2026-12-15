![Nikita Kulikov · Applied AI at NSU · Cobalt glass trefoil, a custom portfolio illustration](portfolio-glass.svg)

# Nikita Kulikov

I study Applied AI at Novosibirsk State University. I’m interested in applied machine learning and in testing what a model or algorithm actually does. I like projects where I can trace the result all the way from the input to the output.

[**Portfolio & résumé**](https://resumenikitakulikov.royydol.workers.dev/) · [**DVS demo**](https://github.com/Nek1tos01/dvs-emulator/blob/main/notebooks/demo.ipynb) · [**MNIST experiment**](https://github.com/Nek1tos01/symbol-classification-c#пример-обучения-на-mnist) · [**Software projects**](#software-projects)

## Selected projects

### Machine learning

#### 01 · [DVS Emulator](https://github.com/Nek1tos01/dvs-emulator)

**Python · NumPy · OpenCV · PyTorch**

I implemented an emulator that reads ordinary video, detects brightness changes, and emits ON/OFF events. It saves the events in chunks and can feed them into a leaky integrate-and-fire layer for a forward pass on CPU. The timing is limited by the source frame rate; this demo does not train a classifier or validate the fidelity of a real event camera.

[![A moving disk next to the corresponding ON and OFF events](https://raw.githubusercontent.com/Nek1tos01/dvs-emulator/main/dvs-preview.gif)](https://github.com/Nek1tos01/dvs-emulator)

*Left: synthetic video. Right: green marks pixels getting brighter, red marks pixels getting darker.*

[Demo notebook](https://github.com/Nek1tos01/dvs-emulator/blob/main/notebooks/demo.ipynb) · [Event generation code](https://github.com/Nek1tos01/dvs-emulator/blob/main/dvs.py)

#### 02 · [MNIST digit classifier in C](https://github.com/Nek1tos01/symbol-classification-c)

**C11 · Backpropagation · SGD**

I implemented the forward pass, backpropagation and SGD without an ML framework. The architecture is configurable, and the project exports learning curves and hidden-layer activations. It also has a synthetic-data mode for testing the pipeline without MNIST.

[![Training and validation accuracy across 20 epochs on MNIST subsets](https://raw.githubusercontent.com/Nek1tos01/symbol-classification-c/main/mnist-accuracy.svg)](https://github.com/Nek1tos01/symbol-classification-c#пример-обучения-на-mnist)

**457 / 500 correct after 20 epochs** in one run trained on the first 2,000 training examples and checked on the first 500 test-file examples. This is a subset experiment, not a full MNIST benchmark.

[Training implementation](https://github.com/Nek1tos01/symbol-classification-c/blob/main/src/nn.c) · [Metrics by epoch](https://github.com/Nek1tos01/symbol-classification-c/blob/main/mnist-metrics.csv)

### Software projects

#### 03 · [PersonalExpenses](https://github.com/Nek1tos01/PersonalExpenses)

**C++11 · OOP · CMake / CTest**

A console expense tracker with a CSV repository and interchangeable report classes. Changes are committed to the in-memory journal only after the CSV write succeeds. The forecasting report compares last-month, three-month mean and weighted-mean baselines using historical MAE.

[Architecture and build](https://github.com/Nek1tos01/PersonalExpenses#код-и-материалы) · [Console tests](https://github.com/Nek1tos01/PersonalExpenses/blob/main/tests/console_regression.cmake)

#### 04 · [Budget](https://github.com/Nek1tos01/Budget)

**React · TypeScript · C++20 / WebAssembly**

A budgeting PWA for one or two people, with category limits, on-device receipt OCR and offline sync. The demo mode opens with sample data, so you can explore the interface without adding personal information.

[Local demo instructions](https://github.com/Nek1tos01/Budget#локальный-запуск) · [iPhone demo screenshot](https://github.com/Nek1tos01/Budget/blob/main/docs/screenshots/demo/iphone-dark.png)

## Background

**Novosibirsk State University** · BSc Applied Artificial Intelligence · expected 2029

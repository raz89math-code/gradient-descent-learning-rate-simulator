# Gradient Descent Learning Rate Simulator

## Project Overview

The Gradient Descent Learning Rate Simulator is an interactive educational tool designed to help students understand how the learning rate affects gradient descent. The prototype uses the quadratic loss function

L(x) = (x - 3)^2

which has a minimum at x = 3.

Students can choose a starting value and a learning rate, perform gradient descent one step at a time, and observe how the point moves toward or away from the minimum.

## Mathematical Foundations

The simulator uses the following mathematical ideas:

### Loss Function

L(x) = (x - 3)^2

### Derivative

L'(x) = 2(x - 3)

### Gradient Descent Update Rule

x_new = x_old - alpha * L'(x_old)

where alpha is the learning rate.

### Convergence Condition

For this quadratic loss function, gradient descent converges when

0 < alpha < 1

The simulator uses this result to provide feedback about whether the selected learning rate converges slowly, converges normally, oscillates while converging, or diverges.

## Current Features

- Adjustable learning rate
- Adjustable starting point
- Step-by-step gradient descent updates
- Display of the current x-value
- Display of the loss value
- Display of the gradient
- Adaptive feedback based on the learning rate
- Visualization of the quadratic loss function
- Reset control

## Technologies Used

- HTML
- CSS
- JavaScript

## Running the Prototype

1. Download or clone this repository.
2. Open `index.html` in a web browser.
3. Select a starting point and learning rate.
4. Click the Step button to perform gradient descent updates.
5. Observe the graph, numerical output, and feedback message.

## Verification

The mathematical implementation is tested using learning rates with known behavior:

- alpha = 0.25: stable convergence
- alpha = 0.50: reaches the minimum in one step
- alpha = 0.75: oscillating convergence
- alpha = 1.10: divergence

Expected values are calculated by hand and compared with the output produced by the prototype.

## Project Structure

```text
gradient-descent-learning-rate-simulator/
├── index.html
├── README.md
└── screenshots/
```

## Development Status

The core mathematical model and basic prototype are being implemented. Remaining work includes interface refinement, additional testing, documentation, and final validation.

## Author

Rachid Aziz  
MATH-5389-115 AI Mathematics  
Texas A&M University-Central Texas  
Instructor: Dr. Mienie Roberts

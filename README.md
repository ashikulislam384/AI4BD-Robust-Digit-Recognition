# Robust Handwritten Digit Recognition Under Noisy Input

## 1. Research Question

How can a lightweight AI model remain reliable when input becomes noisy?

## 2. Project Overview

This project investigates lightweight handwritten digit recognition using the Scikit-learn Digits dataset. It compares a baseline Logistic Regression model with a proposed model trained using Gaussian noise augmentation.
## 3.Research References
Thahiruddin, M., Khotijah, S., Fajar, M., & Farras, A. E. (2025).
   A Robustness Study of Multi-Layer Perceptrons and Logistic
   Regression to Data Perturbation: MNIST Dataset.
   Zeta - Math Journal, 10(1), 39-50.
   https://doi.org/10.31102/zeta.2025.10.1.39-50

## 4. Dataset

- Dataset: Scikit-learn Digits
- Total samples: 1,797
- Image dimensions: 8 × 8 grayscale
- Number of classes: 10 (digits 0–9)
- Features: 64
- Pixel normalization: Original pixel values divided by 16.

### Data Split

| Dataset | Samples |
|---|---:|
| Training | 1,077 |
| Validation | 360 |
| Test | 360 |
| Total | 1,797 |

Stratified splitting was performed with random state 42.

## 5. Research Reference

**Dataset documentation:**  
https://scikit-learn.org/stable/modules/generated/sklearn.datasets.load_digits.html

**Logistic Regression documentation:**  
https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LogisticRegression.html

These technical references explain the dataset and the baseline classification algorithm.

## 6. Hypothesis

Adding Gaussian noise to the training data will improve the model's robustness to noisy handwritten digit images while maintaining reasonable accuracy on clean images.

## 7. Methodology

### Baseline Model
- Algorithm: Logistic Regression
- max_iter: 1000
- random_state: 42

### Proposed Model
- Algorithm: Logistic Regression
- Training data: Original clean data + Gaussian-noisy copies
- Gaussian noise standard deviation: 0.20
- Pixel values clipped to [0, 1].

Both models were evaluated on the same clean and noisy validation and test datasets.

## 8. Experimental Results

| Metric | Baseline | Proposed |
|---|---:|---:|
| Validation Clean Accuracy | 97.22% | 96.39% |
| Validation Noisy Accuracy | 91.39% | 92.22% |
| Test Clean Accuracy | 95.56% | 95.28% |
| Test Noisy Accuracy | 92.22% | 92.78% |

### Key Findings

- Noisy test accuracy improved by 0.56 percentage points.
- Clean test accuracy decreased by 0.28 percentage points.
- The proposed method showed a small improvement in noisy-input robustness.
- The improvement was modest and involved a small clean-accuracy trade-off.

## 9. Failure Analysis

Three validation cases were inspected:

| Case ID | Actual | Clean Prediction | Noisy Prediction |
|---:|---:|---:|---:|
| 17 | 7 | 7 | 4 |
| 77 | 2 | 1 | 7 |
| 1 | 1 | 1 | 1 |

These cases demonstrate that noise can affect predictions differently across handwritten digits.

## 10. Reusable Inference Component

The inference function:
- Accepts a normalized 8×8 image.
- Returns the predicted digit.
- Returns a confidence score.
- Returns ACCEPT or REVIEW.
- Rejects invalid image shapes and invalid pixel values.

Selected confidence threshold: **0.92**

Validation threshold results:
- Accepted predictions: 261
- Review predictions: 99
- Incorrect accepted predictions: 0

The zero-error observation applies only to this validation set.

## Research Understanding

### Main Idea
The project uses a lightweight Logistic Regression classifier to recognize handwritten digits from the Scikit-learn Digits dataset.

### Problem Addressed
The main problem is that noisy input images can reduce the accuracy of handwritten digit recognition models. Noise may change important pixel patterns and lead to incorrect predictions.

### Research Hypothesis
Adding Gaussian noise to the training data may improve the model's robustness to noisy handwritten digit images.

### Experimental Observation
The baseline model achieved 92.22% noisy test accuracy, while the proposed model achieved 92.78%. This represents a small improvement of 0.56 percentage points. However, clean test accuracy decreased slightly from 95.56% to 95.28%.

### Understanding and Conclusion
The experiment suggests that Gaussian noise augmentation can provide a modest improvement in noisy-input recognition. However, the improvement is limited, and further experiments with different noise levels and datasets would be needed.

### References
1. Scikit-learn Digits Dataset: https://scikit-learn.org/stable/modules/generated/sklearn.datasets.load_digits.html
2. Scikit-learn Logistic Regression: https://scikit-learn.org/stable/modules/linear_model.html#logistic-regression
## 11. CPU Latency Benchmark

A warm-up prediction was performed before measuring the first 20 clean validation images individually.

| Metric | Result |
|---|---:|
| Number of images | 20 |
| Mean latency | 1.5994 ms |
| Minimum latency | 0.4031 ms |
| Maximum latency | 7.1994 ms |
### Noisy Validation Review Analysis

The proposed model was evaluated on 360 noisy validation images using a confidence threshold of 0.92.

| Metric | Result |
|---|---:|
| Total Validation Cases | 360 |
| Accepted Predictions | 204 |
| Sent to Review | 156 |
| Incorrect Accepted Predictions | 1 |

The review mechanism helps identify uncertain predictions. Out of 360 noisy validation cases, 156 were sent for review and 204 were accepted. Only 1 accepted prediction was incorrect.

## 12. Limitations

- Only the Scikit-learn Digits dataset was used.
- Images are small 8×8 grayscale samples.
- Only Gaussian noise with standard deviation 0.20 was evaluated.
- The noisy accuracy improvement was modest.
- Confidence scores are not guaranteed to be calibrated probabilities.
- Real-world handwriting and other noise types were not tested.
- Latency was measured on only 20 validation images.

## 13. Dependencies

- Python
- NumPy
- Scikit-learn
- Matplotlib

Install dependencies:

```bash
pip install numpy scikit-learn matplotlib
```

## 14. How to Run

1. Open `AI4BD_Research_Assessment.ipynb` in Google Colab.
2. Select a CPU runtime.
3. Run the notebook cells in order.
4. Review the baseline, proposed model, evaluation, inference and latency outputs.

## 15. AI Use Disclosure

AI assistance was used for learning, understanding concepts, debugging code, and organizing project documentation. The code was executed and the reported results were obtained from the experiments conducted in Google Colab.

## 16. Conclusion

Gaussian noise augmentation produced a small improvement in noisy test accuracy, while slightly reducing clean test accuracy. The experiment demonstrates a practical trade-off between clean-input performance and robustness to noisy input in a lightweight classification model.

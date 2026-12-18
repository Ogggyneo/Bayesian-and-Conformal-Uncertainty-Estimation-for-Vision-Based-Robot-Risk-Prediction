# Bayesian-and-Conformal-Uncertainty-Estimation-for-Vision-Based-Robot-Risk-Prediction

This study investigates whether approximate Bayesian inference improves uncertainty estimation in frame-level robotic risk classification and whether split conformal prediction provides reliable and efficient prediction sets. A lightweight convolutional neural network (CNN) is evaluated using deterministic inference and Monte Carlo (MC) Dropout on simulated driving images. Experimental results show that MC Dropout reduces negative log-likelihood by 21.50% and expected calibration error by 28.48%, while maintaining comparable classification accuracy of 83.43% against 83.73% for the deterministic baseline. Incorrect predictions exhibit approximately 2.13 times the mean epistemic uncertainty of correct predictions. At 90% target conformal coverage, deterministic inference and MC Dropout achieve empirical coverage of 91.12% and 91.22%, with average prediction set sizes of 1.2014 and 1.2083, respectively. These findings suggest that Bayesian inference improves predictive calibration without demonstrating a clear advantage in conformal prediction efficiency.
Temporal dependence and related scenario configurations remain limitations for generalization and theoretical coverage guarantees. 

Inspired by Fu and Chen , I aim to simplify the original spatiotemporal risk
object identification problem into a frame-level risk classification task. Rather
than reproducing the complete risk tube framework, this project focuses on
Bayesian uncertainty quantification.

The project investigates two experimental questions:

• Experiment 1: Can approximate Bayesian inference improve predictive uncertainty and calibration without sacrificing classification performance?

• Experiment 2: Can conformal prediction provide reliable and efficient prediction sets when combined with Bayesian inference?

This report presents the baseline model and Experiment 1 and Experiment 2.

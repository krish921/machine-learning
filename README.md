Overview
This repository accompanies the tutorial “Early Stopping as a Regularisation Technique in Neural Networks.” The project investigates how early stopping improves generalisation by preventing overfitting during neural network training. Using the MNIST handwritten digit dataset, the tutorial combines theoretical explanation, mathematical foundations, and empirical experiments to demonstrate early stopping as an implicit regularisation method.

The repository contains all materials required to reproduce the experiments, generate figures, and evaluate results discussed in the tutorial.

Tutorial Focus
The tutorial focuses on analysing how early stopping affects training dynamics, validation performance, and generalisation. Instead of modifying the loss function, early stopping limits the optimisation process itself, acting as a constraint on model complexity. Different patience values are compared to highlight the practical trade-offs between aggressive and relaxed stopping strategies.

Dataset
The MNIST dataset is used for all experiments. It contains 70,000 grayscale images of handwritten digits (0–9), each with a resolution of 28 × 28 pixels. The dataset is split into 60,000 training samples and 10,000 test samples. Input features are normalised to the range [0, 1], and a validation subset is used to monitor validation loss during training.

Repository Structure

Saikrishna_ml.ipynb
Contains the full, runnable Jupyter notebook used to train all models, generate learning curves, compute evaluation metrics, and produce confusion matrices.

Saikrishna_machinelearning.pdf
The final tutorial report, submitted as part of the coursework assignment.

figures/
Contains all figures referenced in the tutorial, including validation loss curves and confusion matrices for different early stopping configurations.

README.md
Provides an overview of the project, instructions for use, and dataset information.

LICENSE
Specifies the terms under which the code and materials may be reused.

Running the Notebook
To reproduce the results, ensure that Python and the required dependencies are installed. Open the Jupyter notebook and run all cells sequentially. The notebook will:

• Train a neural network without early stopping
• Train networks with early stopping using different patience values
• Generate validation loss curves
• Produce confusion matrices
• Compute accuracy, precision, recall, and weighted F1-scores

All figures and results used in the tutorial are produced by this notebook.

Evaluation Metrics
Model performance is measured using accuracy, precision, recall, and weighted F1-score. Confusion matrices are used to provide class-level interpretation, while validation loss curves illustrate training dynamics and the impact of early stopping.

Accessibility Considerations
To support inclusive learning, all plots use high-contrast, colour-blind-safe palettes. Figures include descriptive captions suitable for screen readers, and tables are designed to be readable without reliance on colour. Headings follow a clear hierarchical structure to improve navigability.

Licence
This project is released under the MIT License. Users are free to reuse, modify, and distribute the code and materials, provided appropriate attribution is given.

References
All scientific references cited in the tutorial are listed in the bibliography section of the accompanying PDF.

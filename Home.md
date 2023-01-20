Welcome to the knowledge-injection-cnn wiki!

# Project Description
Improve the current method in which a feedforward fully-connected NN is trained to solve the PLS completion problem. The training is performed in a supervised fashion: given a partial solution as input, the NN is trained to extend it by making a single global feasible assignment. Since the PLS has a grid-like structure, Convolutional architecture can easily exploit this kind of structure. The aim of the project is to experiment with CNNs to check whether they can outperform feedforward fully-connected NN in term of feasibility ratio or convergence rate. In addition (or as a follow-up), the candidate can evaluate the capability of the model to generalize to different problem dimensions using a masking input representation or with fine-tuning of the model trained on a single problem dimension.

Try to investigate whether the CNN architecture would be effective. Try to reason about which type of CNN architecture would be effective?

- Kernel size
- Which type of padding should you use?
- Number of features of kernel to learn
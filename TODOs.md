
**Source**: [Tips and tricks to make GANs work](https://github.com/soumith/ganhacks#6-use-soft-and-noisy-labels)
- [x] Normalize the inputs
- [x] A modified loss function: use max(LogD) [#BCELoss](https://pytorch.org/docs/stable/generated/torch.nn.BCELoss.html#torch.nn.BCELoss)
- [x] Use a spherical Z: sample from a gaussian distribution
- [x] BatchNorm
- [x] Avoid Sparse Gradients: ReLU, MaxPool
- [ ] Use Soft and Noisy Labels --> Randomize
- [x] DCGAN / Hybrid Models
- [ ] Use stability tricks from RL
- [x] Use the ADAM Optimizer
- [x] Track failures early
- [ ] Add noise to inputs, decay over time
- [ ] Use Dropouts in G in both the train and test phase
- [ ] Find d_C and d_M values to generate videos that have motion and content as desired
- [ ] Try other GAN models such as FlowGAN
- [ ] Add another discriminator that discriminates using the flow vectors of the video




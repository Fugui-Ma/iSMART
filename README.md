# iSMART

The Python code implementing the paper is as follows:
**iSMART: An Iterative Sampling-and-Regression Technique for Solving Martingale-Based PDEs**

> [!IMPORTANT]  
> **Status:** The code is currently being cleaned up and organized. It will be fully released upon the acceptance of the paper. Stay tuned!

## 📖 Abstract
We propose iSMART, an iterative sampling-and-regression technique for solving martingale-based partial differential equations (PDEs). By leveraging the L2-projection property of conditional expectation and adopting the stop-gradient technique, iSMART reformulates the continuous martingale condition derived from PDEs into a sequence of tractable sampling-regression problems within an iterative framework. This approach relies solely on standard SDE path simulation and plain squared-error loss minimization, completely bypassing the need for adversarial optimization or nested expectation estimation in previous methods. iSMART accommodates linear, semi-linear, and fully nonlinear martingale-based PDEs within a unified iterative procedure. In particular, for fully nonlinear Hamilton-Jacobi-Bellman (HJB) equations, a freezing-and-compensating technique is introduced to strategically shift a portion of the nonlinearity into the SDE drift, thereby improving the convergence behavior of the iterations. Numerous numerical experiments on linear reaction-diffusion equations with sharp gradients, semilinear Burgers-type equations, and fully nonlinear HJB equations demonstrate the accuracy, efficiency, and robustness of the proposed approach in various high dimensions. 

## 🚀 Coming Soon
Once the paper is accepted, this repository will include:
- [ ] Source code for the iSMART algorithm.
- [ ] Scripts to reproduce the numerical experiments.
- [ ] Pre-trained models and evaluation tools.

## 📝 Citation
If you find this work useful, please consider citing our paper:

```bibtex
@article{ma2026ismart,
  title={iSMART: An Iterative Sampling-and-Regression Technique for Solving Martingale-Based PDEs},
  author={Li, Tiejun and Li, Xiaoguang and Ma, Fugui},
  journal={arXiv preprint arXiv:2607.29470},
  year={2026}
}

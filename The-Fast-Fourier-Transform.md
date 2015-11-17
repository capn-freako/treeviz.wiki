The Fast Fourier Transform (FFT) is an optimized implementation of the more general Discrete Fourier Transform (DFT), which is used, typically, to transform a series of uniformly spaced samples of some time varying function into the frequency domain, so that its spectral properties may be assessed.

The DFT is defined, as follows:

![DFT Equation](https://github.com/capn-freako/treeviz/blob/master/wiki_images/Eqn_DFT.png)

By splitting the sum, above, into two parts: taking the even and odd members of the original list, respectively, we get:

![FFT Equation 1](https://github.com/capn-freako/treeviz/blob/master/wiki_images/Eqn_FFT_1.png)

which can be rewritten (by a simple change of variable):

![FFT Equation 2](https://github.com/capn-freako/treeviz/blob/master/wiki_images/Eqn_FFT_2.gif)


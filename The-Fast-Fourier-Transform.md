The Fast Fourier Transform (FFT) is an optimized implementation of the more general Discrete Fourier Transform (DFT), which is used, typically, to transform a series of uniformly spaced samples of some time varying function into the frequency domain, so that its spectral properties may be assessed.

The DFT is defined, as follows:

![DFT Equation](https://github.com/capn-freako/treeviz/blob/master/wiki_images/Eqn_DFT.png)

By splitting the sum, above, into two parts: taking the even and odd members of the original list, respectively, we get:

![FFT Equation 1](https://github.com/capn-freako/treeviz/blob/master/wiki_images/Eqn_FFT_1.png)
![FFT Equation 2](https://github.com/capn-freako/treeviz/blob/master/wiki_images/Eqn_FFT_2.png)

which can be rewritten (by a simple change of variable):

![FFT Equation 3](https://github.com/capn-freako/treeviz/blob/master/wiki_images/Eqn_FFT_3.png)

where _N'_ = _N/2_ and _x<sup>e</sup>_ and _x<sup>o</sup>_ are the sequences formed by taking the even and odd samples, respectively, of the original input sequence.

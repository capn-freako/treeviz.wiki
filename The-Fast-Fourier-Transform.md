The [Fast Fourier Transform (FFT)](https://en.wikipedia.org/wiki/Fast_Fourier_transform) is an optimized implementation of the more general [Discrete Fourier Transform (DFT)](https://en.wikipedia.org/wiki/Discrete_Fourier_transform), which is used, typically, to transform a series of uniformly spaced samples of some time varying function into the frequency domain, so that its spectral properties may be assessed.

The DFT is defined, as follows:

![DFT Equation](https://github.com/capn-freako/treeviz/blob/master/wiki_images/Eqn_DFT.png)

Inspection of the above expression reveals that the DFT, when evaluated in a straightforward manner, has operational order, O(_N_<sup>2</sup>), where _N_ is the length of both the input and output sequences. However, it turns out that there is much redundancy in evaluating the DFT in the most straightforward manner.

By splitting the sum, above, into two parts: taking the even and odd members of the original list, respectively, we get:

![FFT Equation 1](https://github.com/capn-freako/treeviz/blob/master/wiki_images/Eqn_FFT_1.png)
![FFT Equation 2](https://github.com/capn-freako/treeviz/blob/master/wiki_images/Eqn_FFT_2.png)

which can be rewritten (by a simple change of variable):

![FFT Equation 3](https://github.com/capn-freako/treeviz/blob/master/wiki_images/Eqn_FFT_3.png)

where _N'_ = _N/2_ and _x<sup>e</sup>_ and _x<sup>o</sup>_ are the sequences formed by taking the even and odd samples, respectively, of the original input sequence.

With the exception of the added phase factor multiplying the second sum, we have reduced the computation of an N-point DFT to a sum of two N/2-point DFTs. In the process, we've reduced the operational order of our computation from O(_N_<sup>2</sup>) to O(2*(N/2)<sup>2</sup>) = O(N<sup>2</sup>/2), cutting the work required to complete the computation in half. And, if we continue applying this technique recursively until we can divide no further, we'll find that we've reduced the operational order of the DFT to O(N log<sub>2</sub>N), as was shown by Cooley and Tukey in [their 1965 paper](http://www.ams.org/journals/mcom/1965-19-090/S0025-5718-1965-0178586-1/S0025-5718-1965-0178586-1.pdf).
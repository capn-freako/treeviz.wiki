Welcome to the treeviz wiki!

## Contents
- [Introduction](#introduction)
- [Getting Started](https://github.com/capn-freako/treeviz/wiki/Getting-Started)
- [The Fast Fourier Transform](https://github.com/capn-freako/treeviz/wiki/The-Fast-Fourier-Transform)

## Introduction
The _TreeViz_ project started as an attempt to automate the drawing of certain diagrams, which show the flow of data through various different implementations of the Fast Fourier Transform (FFT) computation. It has since grown into an attempt to automate the search for more efficient implementations of the FFT computation in massively parallel programmable hardware, using the _Circat_ / _Lambda-CCC_ machinery of Conal Elliott. As such, the development of TreeViz has become intimately intertwined with the development of Conal's machinery. In fact, it was Conal's talk on increasing the efficiency of implementation of parallel scan that prompted Dave to start the TreeViz project.

The following figure shows some example output from TreeViz.

![Tree image](https://github.com/capn-freako/treeviz/blob/master/wiki_images/tree.png)
![Legend image](https://github.com/capn-freako/treeviz/blob/master/wiki_images/legend.png)

The approximate time line of events, which conspired to launch and then steer the TreeViz project, is as follows:

| Date       |Event|
|:----------:|:----|
|Oct 24, 2013|Conal delivers his [parallel scan talk](http://conal.net/talks/understanding-parallel-scan.pdf) at the [Mtn. View Haskell Meetup](http://www.meetup.com/haskellhackersathackerdojo/).|
|Nov  8, 2013|Dave posts the first release of _TreeViz_ to GitHub.                  |
|Feb  1, 2014|Dave delivers [_Visualizing Computation Decomposition_](https://github.com/capn-freako/treeviz/blob/master/talks/Visualizing_Decomposition.pdf) talk at the Mtn. View Haskell Meetup.|
|Jan  1, 2015|Dave & Conal begin exploring the use of Conal's [_LambdaCCC_](https://github.com/conal/lambda-ccc) / [_Circat_](https://github.com/conal/circat) machinery to explore FFT computation.|
|Oct 15, 2015|Dave delivers [_FFT via Circat_](https://github.com/capn-freako/treeviz/blob/master/talks/FFT_via_Circat.pdf) talk at the Mtn. View Haskell Meetup.|
|Nov 12, 2015|Dave delivers [_FFT via Circat 2_](https://github.com/capn-freako/treeviz/blob/master/talks/FFT_via_Circat_2.pdf) talk at the [San Francisco Haskell Meetup](http://www.meetup.com/Bay-Area-Haskell-Users-Group/).|
|Nov 13, 2015|Ryan Orendorff joins the effort, interested in extending the work to [_non-uniform_ FFT calculations](http://people.ee.duke.edu/~qhliu/Presentations/NUFFT_UMD_2004.pdf), very useful in medical imaging.|
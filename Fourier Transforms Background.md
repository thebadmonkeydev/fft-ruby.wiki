## So what is a Fourier anyway?
A "Fourier Transform" is a method of analyzing a sinusoidal function to determine the underlying makeup of pure sine frequencies.  Each of these composite waves is combined with it's own amplitude and frequency to produce the complex sinusoid we're analyzing and a Fourier transform allows us to break the wave apart.

The idealized Fourier transform is accomplished with the following integral:

```math
\int_{-\infty}^{\infty} f(x) e^{-i2 \Pi F x}
```

```math
\sum\limits_{n=0}^{N-1} x_n e^{ \frac{-2 \Pi i}{N} n k}
```

However, in the real world we never have a perfect functional definition for complex sinusoid and thus must resort to analyzing a "Descrete" analysis as in analyzing descrete samples of data (similar to what audio data is represented as, a sampling of voltages from a sinusoidal analog signal.

The general approach to a descrete analysis is to analyze all composite wave frequencies for each data point, resulting in a complexity of $O(n^2)$ which is neat from an educational purpose, but most real data sets contain massive amounts of data points (audio for example is commonly sampled at 44.1 kHz) and this kind of complexity isn't feasible for large calculations.

Cooley and Tukey developed a method of reducing the mathematical need for calculations and thus were able to achieve an algorithm with complexity $O(n\log{n})$

# Changelog

All notable changes to this package. Versions follow semver, independent of the Nabi toolchain.

## 0.2.0 (2026-12-10)

- Builds with the Nabi 0.2 series (`toolchain: "0.2"`). Projects on 0.1
  keep resolving the 0.1 releases.

## 0.1.1 (2026-11-22)

- The crate docs now carry the signals and spectra tutorial (test
  signals, the FFT, Welch spectra, filtering, peaks, convolution), moved
  from the Nabi docs site; its examples run as doc tests.
- `stats` is a dev dependency, for the noise in the Welch example.

## 0.1.0 (2026-11-21)

First release.

- `fft`: FFTs of any length (mixed radix, Bluestein), real and n-d
  transforms, plans, DCT and DST, frequency helpers.
- `conv`: convolution and correlation, direct, FFT, overlap-add and 2-d.
- `window`: Hann, Hamming, Blackman, Bartlett, Kaiser, Tukey, Gaussian.
- `filter`: FIR and IIR design (Butterworth, Chebyshev I and II, Bessel, as
  second-order sections), causal and zero-phase filtering, frequency
  response, resampling, decimation, detrending.
- `spectral`: Welch, periodogram, STFT and inverse, spectrograms, Hilbert
  transform and envelope; `peaks::find_peaks`.
- `ops` (`⊛`, `⋆`) and `units` (`10hz`, `5ms`) notation.
- API and defaults follow `scipy.signal` and `scipy.fft`. Pure Nabi, every
  target including wasm. Needs Nabi 0.1 or later; depends on `linalg`.

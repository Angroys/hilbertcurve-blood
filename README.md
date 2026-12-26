# hilbertcurve-blood: a port of the Python library hilbertcurve in Blood

hilbertcurve-blood is an independent port of part of the Python library [hilbertcurve](https://github.com/galtay/hilbertcurve) 2.0.5 to [Blood](https://github.com/anomalyco/blood), called from Python. What the library is for: positions along a Hilbert curve, in any number of dimensions. Blood is pre-alpha, so keep the original installed.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood) · [Similar libraries](https://github.com/Angroys/mac-on-blood/blob/main/libraries/topics/algorithms.md) · [Port](port.py) · [Tests and benchmarks](suite.py)

## What it covers

`HilbertCurve` with all four conversions between distances and points

**Limits:** Curves with p * n up to 64 bits, `n_procs=0`, and lists or tuples but no NumPy arrays. The single conversions refuse values outside the curve, where the original returns a meaningless number.

## Use

You need Blood 0.0.23, Clang 16 or later and Python 3.11 or later. It is not on PyPI yet.

```sh
git clone https://github.com/Angroys/hilbertcurve-blood.git
cd hilbertcurve-blood
python3 run.py build
```

Then, from Python in that folder:

```python
import mor_ffi
port = mor_ffi.load("hilbertcurve")
```

## Tests

4 tests in Blood, and 322 cases with the same result as the original. The port refused 2 more cases, because it does not cover them.

To run them yourself, and the benchmarks too:

```sh
pip install -r requirements.txt   # the original
python3 run.py all
```

## Benchmarks

Processor time in milliseconds. Lower is better.

| Task | Python | Blood | Result |
| --- | ---: | ---: | --- |
| Distances of 1,000 points in two dimensions | 13.1 | 0.607 | 21 times faster |
| 1,000 distances to points in three dimensions | 7.16 | 0.454 | 16 times faster |
| Distances of 1,000 points, one call each | 12.6 | 3.34 | 3.8 times faster |

Linux x86_64, Python 3.11.2. [How it was measured](https://github.com/Angroys/mac-on-blood/blob/main/libraries/README.md#how-the-ports-were-measured)

## Questions

### Can hilbertcurve-blood replace the Python library hilbertcurve?

Only for the part it covers: `HilbertCurve` with all four conversions between distances and points. Curves with p * n up to 64 bits, `n_procs=0`, and lists or tuples but no NumPy arrays. The single conversions refuse values outside the curve, where the original returns a meaningless number. For input it does not cover it stops with an error. You build it yourself, and importing hilbertcurve still loads the original.

### Is hilbertcurve-blood faster than hilbertcurve?

In the main task (Distances of 1,000 points in two dimensions) this project measured 13.1 ms for the original and 0.607 ms for the Blood version, which is 21 times faster. No measured task was slower.

### Does hilbertcurve-blood run on Linux and macOS?

It was built and tested on Linux x86-64 and on a Mac with Apple silicon. The speed was measured on Linux only. Windows was not tried.

## License

The original is under MIT, and its license text is in [LICENSE](LICENSE). The port keeps that license. This project is not affiliated with the original project.

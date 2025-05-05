# Notes

## Commands used
```bash
python /Users/raf/source/repos/mwa-demo/demo/04_ssins.py /Users/raf/source/repos/mwa-demo/demo/data//1121334536/raw/1121334536.metafits /Users/raf/source/repos/mwa-demo/demo/data//1121334536/raw/1121334536_20150719094841_gpubox20_00.fits
```


## Tools used
- memory_profiler (mprof)
- Scalene - better identification of offending lines of code



## Results so far
After running mprof with 0.1 sampling interval the following results were obtained:

![memory profiling spikes](profile.png)

Profiling spikes are multiples of the underlying FITS file size but the spikes occur predominantly in pyuvdata.

### Scalene
Scalene provided the following general summary after executing the code above with the following command:
```bash
scalene --no-browser <python script above>
```

Here are the raw results:
```text
│       │       │       │        │       │               │       │function summary for /Users/raf/source/repos/mwa-demo/demo/04_ssins.py
44 │       │       │       │        │       │               │       │get_parser
351 │       │       │       │        │       │               │     2 │get_gps_times
511 │    3% │    8% │       │        │ 4.24G │█████████  34% │   131 │plot_spectrum
674 │   22% │   47% │   4%  │   2%   │ 7.46G │█████████  65% │  1592 │read_raw
864 │    2% │    2% │       │  51%   │  129M │█████████      │    17 │main
   ╵       ╵       ╵       ╵        ╵       ╵               ╵       ╵
Top AVERAGE memory consumption, by line:
(1)   681: 10804 MB
(2)   513:  4345 MB
(3)   910:   129 MB
(4)    39:    50 MB
(5)    35:    20 MB
Top PEAK memory consumption, by line:
(1)   681:  7641 MB
(2)   513:  4345 MB
(3)   910:   129 MB
(4)    39:    50 MB
(5)    35:    20 MB
```

The most offending line of code is line 681:
```python
uvd.read([metafits, *raw_fits], read_data=True, **read_kwargs)
```


uvd is a UVData object from the [pyuvdata library](https://pyuvdata.readthedocs.io/en/latest/uvdata.html)
With the specific parameters of read documented here:
[read function](https://pyuvdata.readthedocs.io/en/latest/uvdata.html#pyuvdata.UVData.read)

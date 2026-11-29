# ull-pulse-ox

`no_std` heart rate and SpO2 estimation from PPG samples.

Input is raw red and IR light readings at a known sample rate, for example the
FIFO output of [`ull-max30101`](https://github.com/ullnorse/ull-drivers-rs).
The crate does no I/O and has no `embedded-hal` dependency, so it can be tested
on the host with recorded data.

Status: skeleton; no estimators yet.

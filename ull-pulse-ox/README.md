# ull-pulse-ox

`no_std` heart rate and SpO2 estimation from PPG (photoplethysmography)
samples.

Status: skeleton. No estimators yet.

## Input

Raw red and IR light readings at a known sample rate, as produced by pulse
oximeter front ends such as the MAX30101. The crate takes plain numbers, not
driver types, so the caller converts its sensor's samples. The first target is
the MAX30101 on the MikroE Heart rate 4 click; nothing here should depend on
that part.

## How it will work

- **Heart rate:** remove the slow baseline from the IR signal, smooth it, find
  each pulse peak, and turn the time between peaks into beats per minute.
- **SpO2:** for each beat, compare the pulsing (AC) part to the steady (DC)
  part of red and IR. The ratio `R = (AC_red / DC_red) / (AC_ir / DC_ir)`
  maps to SpO2 through a calibration curve.
- Both report "no reading" when there is no finger, the signal is clipped, or
  beats are too irregular to trust.

## Plan

1. Record raw red/IR data from real hardware (finger on, finger off, moving).
2. Build and test the estimators on the host against those recordings.
3. Run on the device, fed by the app in the platform repo.

The SpO2 calibration curve from generic references is not medically
accurate. Results are for experiments, not diagnosis.

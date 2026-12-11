# Low-Profile Microstrip Patch Antenna (HFSS)

HFSS model of the shorting-pin loaded patch antenna proposed by N.-W. Liu et al., "Low-profile microstrip patch antenna with simultaneous enhanced bandwidth, beamwidth, and cross-polarisation under dual resonance", *IET Microwaves, Antennas & Propagation*, 2020. [doi:10.1049/iet-map.2019.0565](https://doi.org/10.1049/iet-map.2019.0565)

The antenna design belongs to the authors; this repository is a course project reproducing it.

## Model
- Substrate: F4B (relative permittivity 2.2, thickness 3 mm)
- Lumped port feed, 2-4 GHz frequency sweep
- File: `Antenna.aedt`

## Results
Consistent with the paper: about 12% impedance bandwidth (|S11| < -10 dB) and about 6.5 dBi gain.

#BER Simulator for Narrowband Channels

# Project Overview
A MATLAB simulation of a realistic narrowband wireless channel that models key propagation effects encountered in mobile communications.
The simulator generates performance metrics and comparative analysis between impaired channels and ideal AWGN conditions.

#Key Features
- Realistic Channel Modeling: Implements correlated Rayleigh fading with multiple scatterers
- Doppler Effect Simulation: Models frequency shifts due to receiver mobility
- Flat Fading: Simulates amplitude and phase variations over time
- Multipath Propagation: Considers multiple scattering paths with random angles and phases
- Comprehensive BER Analysis: Compares narrowband channel performance against theoretical benchmarks
- Channel Estimation Error: Incorporates practical receiver imperfections

# Technical Specifications
- Modulation Scheme: Binary Phase Shift Keying (BPSK)
- Channel Model: Narrowband with correlated Rayleigh fading
- Scatterers: Configurable number (default: 20)
- Carrier Frequency: 2.4 GHz (configurable)
- Mobile Velocity: 50 km/h (configurable)
- Simulation Bits: 100,000 bits for statistical reliability

## Mathematical Model
The channel impulse response is generated using:

H(t) = (1/√K) × Σ exp(j × [2πfₘₐₓcos(αₖ)t + ψₖ])

where:
- K: Number of scatterers
- fₘₐₓ: Maximum Doppler frequency
- αₖ: Random angle of arrival
- ψₖ: Random phase

#Output Analysis
The simulation generates five comprehensive plots:
1. BER Performance: Narrowband vs AWGN channels with theoretical comparisons
2. Channel Magnitude: Time-varying amplitude response
3. Channel Phase: Phase variations over time
4. Doppler Spectrum: Power spectral density of Doppler shifts
5. Magnitude Distribution: Statistical distribution compared to Rayleigh PDF


This simulation provides insights into real-world wireless channel behavior.

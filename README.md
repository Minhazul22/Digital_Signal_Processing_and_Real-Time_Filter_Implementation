# Digital Signal Processing & Real-Time Filter Implementation

**Academic Engineering Project | HAW Hamburg | Summer Semester 2025**

## Project Overview

This project explores the mathematical foundations, numerical simulation and real-time implementation of Digital Signal Processing (DSP) algorithms.

Completed as part of the B.Sc. Information Engineering programme at Hamburg University of Applied Sciences (HAW Hamburg), the project consists of four laboratory sessions combining mathematical modelling, MATLAB simulations, embedded C programming, hardware-based measurements and computational performance evaluation.

The primary objective is to investigate the relationship between numerical accuracy, computational efficiency and real-time system performance.

## Technologies & Tools

| Technology | Application |
|---|---|
| MATLAB | Mathematical modelling, simulation and filter design |
| ANSI C | Real-time algorithm implementation |
| Code Composer Studio | Embedded development, debugging and profiling |
| UniDAQ2 DSP Board | Hardware-based signal processing |
| TMS320C6747 | Digital signal processor |
| R&S UPV Audio Analyzer | Frequency response measurements |
| Oscilloscope | Experimental signal analysis |
| Function Generator | Test signal generation |

## Laboratory Sessions

### 1. Sampling and Quantization

Investigation of digital signal representation, numerical precision and hardware-based signal acquisition.

**Key activities:**

- Analog-to-digital and digital-to-analog conversion (ADC/DAC).
- Interrupt-based signal processing.
- Sampling frequency and aliasing analysis.
- Fixed-point arithmetic and bit manipulation.
- Numerical overflow investigation.
- Comparison of 1-bit, 4-bit and 8-bit quantization.
- Hardware debugging and signal measurements.

**Engineering focus:** Numerical precision, data representation and computational limitations.

### 2. Radix-2 FFT and Real-Time Spectrum Analysis

Implementation of an efficient Fast Fourier Transform (FFT) algorithm for real-time frequency-domain analysis.

**Key activities:**

- Discrete Fourier Transform (DFT) and Fast Fourier Transform (FFT).
- Radix-2 butterfly algorithm analysis.
- Extension of an 8-point FFT to a 64-point FFT.
- Complex-valued signal processing.
- Bit-reversal and twiddle factor calculations.
- Fixed-point scaling and overflow prevention.
- Real-time spectrum analyser implementation.
- Comparison of DSP calculations with MATLAB reference results.

**Engineering focus:** Efficient numerical algorithms, frequency-domain transformation and real-time computation.

### 3. FIR Filter Design and Implementation

Mathematical design, simulation and hardware implementation of Finite Impulse Response (FIR) filters.

**Key activities:**

- MATLAB-based filter design using `firpmord()` and `firpm()`.
- Low-pass, high-pass, band-pass and band-stop filter design.
- Impulse and frequency response analysis.
- Filter coefficient quantization.
- Comparison of 8-bit and 16-bit coefficient precision.
- Fixed-point implementation in ANSI C.
- Circular buffer implementation.
- Experimental frequency response measurements.
- CPU clock-cycle profiling.

**Engineering focus:** Mathematical modelling, numerical simulation, algorithm optimisation and experimental validation.

### 4. IIR Filter Design and Implementation

Design and real-time implementation of Infinite Impulse Response (IIR) filters using recursive mathematical models.

**Key activities:**

- Chebyshev Type I and Type II filter design.
- Transfer function analysis.
- Second-order section (SOS) decomposition.
- Biquad filter implementation.
- Direct Form I architecture.
- Fixed-point coefficient scaling.
- Hardware-based frequency response validation.
- Computational performance profiling.
- Estimation of theoretical maximum sampling rates.

**Engineering focus:** Dynamic system modelling, recursive numerical algorithms and computational efficiency.

## Engineering Methodology

The project follows a structured engineering development and validation workflow:

```text
Mathematical Modelling
         |
         v
MATLAB Design & Simulation
         |
         v
Numerical Precision Analysis
         |
         v
C Algorithm Implementation
         |
         v
Real-Time DSP Execution
         |
         v
Experimental Measurements
         |
         v
Model Validation
         |
         v
Computational Performance Evaluation
```

## Mathematical and Computational Foundations

The project applies concepts from engineering mathematics, signals and systems, numerical computing and embedded software development.

| Domain | Applied Concepts |
|---|---|
| Mathematical Modelling | Transfer functions, difference equations, dynamic systems |
| Numerical Computing | Fixed-point arithmetic, scaling, quantization |
| Signal Transformation | DFT, FFT, frequency-domain analysis |
| System Analysis | Impulse response, frequency response, pole-zero representation |
| Algorithm Optimisation | Circular buffers, in-place computation, efficient numerical algorithms |
| Model Validation | Reference simulations and experimental measurements |
| Performance Analysis | Clock-cycle profiling and real-time execution constraints |

## Computational Performance Evaluation

An important component of the project is evaluating the trade-off between computational accuracy and execution efficiency.

Performance evaluation includes:

- CPU clock-cycle requirements.
- Numerical precision and quantization effects.
- Overflow prevention.
- Memory-efficient algorithm implementation.
- Theoretical maximum sampling rates.
- Real-time processing constraints.
- Comparison of simulated and measured system responses.

## Key Competencies Demonstrated

- Mathematical and numerical modelling
- Scientific computing with MATLAB
- Engineering simulation
- Dynamic system analysis
- Numerical algorithm implementation
- Embedded C programming
- Computational optimisation
- Experimental data analysis
- Model verification and validation
- Technical documentation
- Structured engineering problem-solving

## Relevance to Engineering and Scientific Computing

The methods explored in this project provide transferable foundations for:

- Computational engineering
- Scientific software development
- Reduced Order Modelling (ROM)
- System-level simulation
- Digital twin development
- Real-time control systems
- Scientific machine learning
- Numerical algorithm optimisation
- Engineering research and development

Although the project focuses on digital signal processing rather than CFD or reduced order modelling directly, its emphasis on mathematical representation, computational efficiency and model validation is relevant to these disciplines.

## Academic Context

**University:** Hamburg University of Applied Sciences (HAW Hamburg)

**Degree:** B.Sc. Information Engineering

**Module:** Digital Signal Processing Laboratory

**Semester:** Summer Semester 2025

**Project Type:** Academic Engineering Laboratory

## Author

**Minhazul Islam**

B.Sc. Information Engineering Student  
Hamburg University of Applied Sciences, Germany

- [GitHub](https://github.com/Minhazul22)
- [LinkedIn](https://www.linkedin.com/in/minhazul-islam-imraan/)

## Acknowledgements

This project was completed as part of the Digital Signal Processing Laboratory at HAW Hamburg, based on laboratory instructions prepared by Andrea Kupke, Prof. Dr.-Ing. Ulrich Sauvagerd and Prof. Dr.-Ing. Lutz Leutelt.

The original university laboratory materials and provided starter code remain subject to their respective copyright and usage conditions.

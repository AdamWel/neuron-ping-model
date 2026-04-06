# Biologically Plausible PING Network in NEURON

This project implements a **Pyramidal-Interneuron Network Gamma (PING)** model using Python and the **NEURON simulation environment**. The model demonstrates how high-frequency gamma oscillations (30–80 Hz) naturally emerge from the interaction between excitatory pyramidal cells and inhibitory interneurons.

## 1. Project Overview
The "PING" mechanism is a classic model in computational neuroscience. It relies on a "ping-pong" effect:
1. **Pyramidal cells** fire due to external noise.
2. They "ping" the **Interneurons**, causing them to fire synchronously.
3. The interneurons release **GABA**, silencing the pyramidal cells.
4. Once the inhibition decays, the cycle repeats.



## 2. Network Architecture
The network is organized in a 3D spatial grid with the following parameters:
* **Excitatory Population:** 64 Pyramidal cells (8x8 grid).
* **Inhibitory Population:** 16 Interneurons (4x4 grid).
* **Biophysics:** Hodgkin-Huxley ($Na^+$, $K^+$, $L$) dynamics for all cells.
* **Connectivity:** Stochastic synapses using `Exp2Syn` (AMPA/GABA kinetics) with Euclidean distance-based conduction delays (2 m/s).

## 3. Biophysical Equations
The model solves the membrane voltage equation for every segment:

$$C_m \frac{dV}{dt} = - (I_{Na} + I_{K} + I_{L}) + I_{syn} + I_{ext}$$

Where synaptic current ($I_{syn}$) is calculated using bi-exponential conductance:
$$G(t) = \text{weight} \cdot A \left( e^{-t/\tau_2} - e^{-t/\tau_1} \right)$$

## 4. Results & Analysis

### Raster Plot & EEG
The simulation produces a clear rhythmic "bursting" pattern. The approximated EEG (sum of all synaptic currents) shows high-amplitude oscillations.

## 5. How to Run
1. Install dependencies: `pip install neuron numpy matplotlib scipy`
2. Run the simulation: `python ping_model.py`
3. The script will output a dashboard containing the Raster Plot, Voltage Traces, and the PSD analysis.

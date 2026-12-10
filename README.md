# 🧠 Brain Modelling — Izhikevich Spiking Neuron & Cortical Network Simulation

![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-Numerical%20Integration-013243?logo=numpy&logoColor=white)
![SymPy](https://img.shields.io/badge/SymPy-Symbolic%20Analysis-3B5526?logo=sympy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib%20%26%20ipywidgets-Interactive%20Viz-11557c)

A computational neuroscience project analyzing the **Izhikevich spiking neuron model** across both single-neuron nonlinear dynamics and large-scale cortical network activity. Combining dynamical systems theory, symbolic critical-point computation, interactive parameter exploration, and numerical simulation, the notebook reproduces canonical cortical firing patterns and emergent network synchronization.

---

## 📌 Project Overview

The Izhikevich model captures biologically realistic spiking and bursting behaviors of cortical neurons while preserving the computational efficiency required for large-scale neural simulations.

### Mathematical Formulation
The single-neuron membrane potential $v(t)$ and recovery variable $u(t)$ evolve according to the coupled 2D system of nonlinear ordinary differential equations:

$$\frac{dv}{dt} = 0.04v^2 + 5v + 140 - u + I$$

$$\frac{du}{dt} = a(bv - u)$$

with discrete after-spike resetting whenever $v \ge 30\text{ mV}$:

$$v \leftarrow c, \qquad u \leftarrow u + d$$

---

## 📂 Repository Structure

```text
Izhikevich-Brain-Modelling/
├── docs/
│   └── Report_Montini_Suardi.pdf       # Project report covering theory & findings
├── Izhikevich_Brain_Modelling.ipynb    # Main Jupyter/Colab notebook with simulations & plots
├── requirements.txt                    # Python dependencies
└── README.md                           # Project documentation
```

---

## 🛠️ Methodology & Key Modules

### 1. Single-Neuron Firing Regimes
Simulates and visualizes membrane potential traces $V(t)$ under step current stimuli across six canonical cortical neuron types:
* **Regular Spiking (`RS`)** — tonic repetitive spiking with constant firing frequency
* **Intrinsically Bursting (`IB`)** — initial stereotypic burst followed by repetitive single spikes
* **Chattering (`CH`)** — high-frequency bursts of closely spaced spikes
* **Fast Spiking (`FS`)** — periodic trains of high-frequency action potentials
* **Low-Threshold Spiking (`LTS`)** — high-frequency firing with pronounced spike-frequency adaptation
* **Resonator (`RZ`)** — damped or sustained subthreshold oscillations sensitive to input timing

### 2. Phase-Plane & Bifurcation-Oriented Analysis
* Computes the analytical $V$-nullcline ($\dot{V} = 0$) and $u$-nullcline ($\dot{u} = 0$) alongside normalized 2D vector fields (`quiver`).
* Solves symbolically for equilibrium/critical points via **SymPy** (`sympy.solve`) and overlays full state-space trajectories $(V(t), u(t))$.

### 3. Interactive Parameter Explorer (`ipywidgets`)
* Provides real-time sliders for intrinsic parameters ($a, b, c, d$), external input current ($I_{\text{ext}}$), and initial conditions ($V_{\text{rest}}, u_0$), dynamically updating time traces and phase-plane geometry inside Jupyter/Colab.

### 4. Spiking Cortical Network Simulation ($N = 1,000$ Neurons)
* Models a heterogeneous cortical population with a **4:1 excitatory-to-inhibitory ratio** ($N_e = 800$ heterogeneous `RS`–`CH` neurons, $N_i = 200$ heterogeneous `FS`–`LTS` neurons).
* Generates a $1000 \times 1000$ random synaptic weight matrix $S$ (visualized via heatmap) driven by noisy thalamic input over $1,000\text{ ms}$.
* Visualizes collective network dynamics via **Spike Raster Plots** and **Population Firing Rate Histograms** ($10\text{ ms}$ bins), highlighting emergent synchronization bursts.

### 5. Frequency-Current $f(I)$ Curve Analysis
* Evaluates firing rate $f(I) = N_{\text{spikes}} / T$ across external input currents $I \in [0, 20]$, identifying the rheobase threshold current $I_{\text{th}}$ and nonlinear gain above threshold.

---

## 🚀 How to Run

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/Ale09Mont30/Izhikevich-Brain-Modelling.git](https://github.com/Ale09Mont30/Izhikevich-Brain-Modelling.git)
   cd Izhikevich-Brain-Modelling
   ```
2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
3. **Run the notebook:**
   Open `Izhikevich_Brain_Modelling.ipynb` in Google Colab, Jupyter Notebook, or JupyterLab and run all cells. *(Note: Static GitHub previews render all saved plots; run the notebook in Colab or Jupyter to interact live with the `ipywidgets` parameter sliders.)*

---

## 👥 Authors

* **Alessandro Montini** — GitHub: [@Ale09Mont30](https://github.com/Ale09Mont30)
* **Leonardo Suardi**

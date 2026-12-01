# Yashwant Sinha - Opamp Simulations

An interactive browser-based learning simulator for common operational-amplifier circuits. Adjust circuit and signal parameters, run an analysis, and inspect the resulting waveforms.

## Circuit presets

- Inverting amplifier
- Non-inverting amplifier
- Voltage follower
- Summing amplifier
- Integrator
- Differentiator

## Analyses

- Transient response
- AC frequency sweep
- DC operating point

The simulator uses an ideal op-amp model with configurable output rails. It is designed for instruction and does not perform transistor-level SPICE simulation.

## Run locally

Open `index.html` in a browser, or serve this folder with a local HTTP server:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Hosted simulator

[Open the hosted simulator](https://opamp-circuit-analyzer.yashwant-sin-5026.chatgpt.site/). Access follows the current Site permissions.

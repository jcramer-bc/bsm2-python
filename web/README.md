# BSM1 Wastewater Treatment Simulator (Pyodide)

A fully browser-based, interactive wastewater treatment simulator built on the
**BSM1** (IWA Benchmark Simulation Model 1) standard. It runs entirely
in-browser via [Pyodide](https://pyodide.org/) — no server, no installation
required.

## Open the simulator

Simply open `bsm1_simulator.html` in a modern web browser **served over HTTP**
(not as a `file://` URL, because Pyodide requires an HTTP context):

```bash
# From the repo root:
python -m http.server -d web 8080
# Then open: http://localhost:8080/bsm1_simulator.html
```

Or deploy the `web/` folder to any static web host (GitHub Pages, Netlify,
etc.).

## What it simulates

The simulator implements the **BSM1** plant layout:

```
Influent → R1 (anoxic) → R2 (anoxic) → R3 (aerobic) → R4 (aerobic) → R5 (aerobic)
   ↑                                                                         ↓
   └──────────── Internal recirculation (3 × Qin) ◄────────────────────────┘
                                                                              ↓
                                                                  [Secondary Settler]
                                                                    ↙           ↘
                                                               Return sludge  Effluent
```

- **Biological model:** ASM1 (Activated Sludge Model No. 1, Alex et al. 2018)
- **Settling model:** Simplified Takács algebraic mass balance
- **ODE solver:** `scipy.integrate.solve_ivp` (RK45), running in-browser via Pyodide

## User-adjustable parameters

| Control | Range | Default | Description |
|---------|-------|---------|-------------|
| KLa₃ | 0–360 d⁻¹ | 240 | Oxygen transfer coefficient, reactor 3 |
| KLa₄ | 0–360 d⁻¹ | 240 | Oxygen transfer coefficient, reactor 4 |
| KLa₅ | 0–360 d⁻¹ | 84 | Oxygen transfer coefficient, reactor 5 |
| DO Setpoint | 0.5–8 mg/L | 2.0 | Target dissolved oxygen in reactor 4 |
| PID Control | toggle | off | Enables PID control of KLa₄ to hit DO setpoint |
| Q_in | 8,000–30,000 m³/d | 18,446 | Influent flow rate |
| Q_r | 5,000–30,000 m³/d | 18,446 | Return sludge flow rate |
| Q_w | 100–600 m³/d | 385 | Waste sludge flow rate |
| Duration | 3–21 days | 14 | Simulation period |

## Outputs

- Time-series charts: effluent SNH, SNO, TSS, COD, DO in reactors R3/R4/R5
- Final bar chart of dissolved oxygen in all five reactors
- Performance metrics: SNH, SNO, TSS, COD, Total N, simplified EQI

## Technical notes

- Runs entirely in the browser; no data is sent to any server
- First load downloads Pyodide (~10 MB) and scipy (~5 MB) from CDN
- Simulation speed: ~10–20 s for a 14-day run at 1-hour timestep
- ASM1 kinetic equations are translated directly from the `bsm2-python` source
  with all Numba decorators removed for Pyodide compatibility
- The Takács settler is simplified to an algebraic mass balance (non-settleable
  fraction model); the full 10-layer ODE settler from `bsm2-python` is not
  used because it is too computationally intensive for in-browser use

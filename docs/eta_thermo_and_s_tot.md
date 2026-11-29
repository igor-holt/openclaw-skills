# η_thermo and S-ToT

Core pillars of Genesis Conductor thermodynamic AI orchestration.

## η_thermo (Thermodynamic Efficiency Ratio)

Standardized metric that normalizes the energy expenditure of agentic AI systems (particularly LLM orchestration in the LID-LIFT Orchestrator) against the fundamental Landauer limit.

Landauer’s principle: minimum energy to erase one bit is

\[ E_{\min} = k_B T \ln 2 \]

The ratio is:

\[ \eta_{\rm thermo} = \frac{N_{\rm bits} \cdot k_B T \ln 2}{E_{\rm practical}} \]

Higher values indicate closer to the physical limit. Used for arbitration between accuracy and thermodynamic cost in the ARBITRATE phase (Landauer Context, Zenodo DOI 10.5281/zenodo.17784836).

## S-ToT (Seismic Tree-of-Thoughts)

Topological reasoning and verification framework that extends classic Tree-of-Thoughts.

Validates reasoning paths/model outputs through structural invariance testing under adversarial “seismic” stress (thermal Langevin noise / energy perturbations on energy-based models) rather than probabilistic confidence.

### 4-phase loop
1. Quantum Branching — generate orthogonal candidate paths/states.
2. Seismography — apply shock (Langevin injection).
3. Crystallization — re-anneal and measure divergence; classify CRYSTALLINE (invariant), SHATTERED, or DUCTILE.
4. Cold Snap — prune shattered branches; synthesize from crystalline.

Implemented in the genesis-seismic-log repository with JAX wrappers, Ed25519 attestation. Truth is structural invariance under stress.

These form part of the stack: η_therm · S-ToT · Diamondnode · Landauer Context.

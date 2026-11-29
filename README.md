# Window Foil Aerodynamics

A mathematical exploration of why wind can press lightweight aluminum foil against a screened window, even when the outdoor wind is approximately parallel to the screen.

## Explore the tutorial

**[Launch the interactive tutorial →](https://az9713.github.io/window-foil-aerodynamics/)**

You can also open `index.html` locally in a browser. The page contains:

- Navier–Stokes, Euler, Bernoulli and vorticity derivations, including counterexamples to naive Bernoulli reasoning.
- Building pressure fields, streamline curvature and the pressure Poisson equation.
- An analytical potential-flow solution around a cylinder with an interactive pressure-coefficient plot.
- A two-opening ventilation network, exact surface traction integral and reduced-order foil-force equation.
- An interactive coupled simulator, force-versus-wind-speed graph and mechanical equilibrium analysis.
- A proposed differential-pressure and force measurement experiment.

The principal model is `F = 0.5 rho U^2 A eta [K1^2/(K1^2+K2^2)] (Cp1-Cp2)`. Positive force is toward the screen. The coefficients are illustrative and unmeasured; this is not a validated CFD simulation of a particular property.

## Privacy

The tutorial contains no photographs, only mathematical diagrams and interactive simulations. The original user photographs and their metadata are not included. An unused AI-generated illustration remains in the repository; it is not displayed on the page.

## Files

- `index.html` — responsive dark-mode tutorial and two browser-based interactive models.
- `synthetic-experiment.jpg` — unused synthetic illustration (not displayed in the tutorial).
- `README.md` — project documentation.
- `.nojekyll` — serve static files without Jekyll processing.

MathJax is loaded from a CDN to typeset equations. Numerical interactions use vanilla JavaScript and do not transmit data.

## GitHub Pages

- Website: [Window Foil Aerodynamics](https://az9713.github.io/window-foil-aerodynamics/)
- Deployment source: **Deploy from a branch → `main` → `/` (root)** (configured by the repository owner).
- Updates to `main` are published by GitHub Pages after a successful deployment.

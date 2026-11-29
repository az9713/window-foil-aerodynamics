# Window Foil Aerodynamics

A mathematical exploration of why wind can press lightweight aluminum foil against a screened window, even when the outdoor wind is approximately parallel to the screen.

## Explore the tutorial

Open `index.html` in a browser, or serve the repository with GitHub Pages. The page contains:

- Navier–Stokes, Euler, Bernoulli and vorticity derivations, including counterexamples to naive Bernoulli reasoning.
- Building pressure fields, streamline curvature and the pressure Poisson equation.
- An analytical potential-flow solution around a cylinder with an interactive pressure-coefficient plot.
- A two-opening ventilation network, exact surface traction integral and reduced-order foil-force equation.
- An interactive coupled simulator, force-versus-wind-speed graph and mechanical equilibrium analysis.
- A proposed differential-pressure and force measurement experiment.

The principal model is `F = 0.5 rho U^2 A eta [K1^2/(K1^2+K2^2)] (Cp1-Cp2)`. Positive force is toward the screen. The coefficients are illustrative and unmeasured; this is not a validated CFD simulation of a particular property.

## Privacy

`synthetic-experiment.jpg` is an AI-generated illustration of the experimental configuration, not an original user photograph. The original photos and their metadata are not included. The generated JPEG is re-encoded without EXIF metadata.

## Files

- `index.html` — responsive dark-mode tutorial and two browser-based interactive models.
- `synthetic-experiment.jpg` — illustrative reconstruction.
- `README.md` — project documentation.
- `.nojekyll` — serve static files without Jekyll processing.

MathJax is loaded from a CDN to typeset equations. Numerical interactions use vanilla JavaScript and do not transmit data.

## GitHub Pages

In [repository Pages settings](https://github.com/az9713/window-foil-aerodynamics/settings/pages), choose **Deploy from a branch → main → / (root)** and save. The expected site after successful deployment is [Window Foil Aerodynamics](https://az9713.github.io/window-foil-aerodynamics/).

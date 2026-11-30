# Random-Walk Diffusion Explorer

Interactive browser demo of a lattice random-walk model of diffusion.

## What it shows

- 1 600 dye molecules (adjustable) start in a compact drop
- Each time step every molecule hops to one of four neighbours with probability \(p\), otherwise stays
- Walls are no-flux (moves that would leave the domain are refused)
- Live measurement of mixing via the slowest cosine mode:
  \[
  A = \langle \cos(\pi y / L) \rangle, \quad
  \%\text{ mixed} = 1 - A(t)/A(0)
  \]
- Comparison with the analytic first-order curve \(1 - e^{-\pi^2 \mathrm{Fo}}\)

## Run locally

Just open `index.html` in any modern browser. No build step required.

## Host on GitHub Pages

1. Create a new repository (or use an existing one).
2. Copy the contents of this folder into the repo root (or into a `/docs` folder).
3. In the repo settings → Pages → Source, choose the branch and folder that contain `index.html`.
4. After a minute the site will be live at  
   `https://<username>.github.io/<repo>/`

## Parameters

| Control | Meaning |
|---------|---------|
| Hop probability \(p\) | Probability a molecule attempts a hop each tick |
| Particles | Number of independent walkers |
| Speed | Simulation steps advanced per animation frame |

Diffusivity on the lattice:
\[
D = \frac{p\, a^2}{4\,\Delta t}
\]
Fourier number:
\[
\mathrm{Fo} = \frac{D t}{L^2} = \frac{n\, p}{4 N^2}
\]
where \(N\) is the number of cells along one side.

## Project context

This demo accompanies an AI-assisted slide deck comparing outputs from different language models for a transport-phenomena course project.


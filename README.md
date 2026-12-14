# 波導模態求解 Waveguide Mode Solver

Single-file interactive teaching site (zero external dependencies, zh-Hant).

- Symmetric slab waveguide TE/TM guided modes: transcendental eigenvalue
  equation tan(u - m*pi/2) = C*w/u solved per mode by bracketing + bisection
  (mode m exists iff V > m*pi/2), effective indices, confinement factor,
  field profiles, and waveguide dispersion n_eff(lambda) with group index.
- Step-index fiber LP01/LP11 modes (weak-guidance): Bessel J (series) and
  K (integral representation) eigenvalue equation; LP11 cutoff V = 2.4048.

Simplifications are labelled on the page: fixed material indices (no
material dispersion), TM confinement approximated from the main field
component, LP approximation for the fiber.

Open `index.html` in a browser. Non-profit educational use.

# GBW · Power · Area — The Analog Trade-off Triangle

Interactive, single-file explorer for the classic analog design trade-off between
**gain-bandwidth (speed)**, **power (efficiency)**, and **area (compactness)** — the
gm/ID methodology, made draggable.

- Slide the **gm/ID inversion knob**, or **drag the operating dot** directly on the
  Power–Area Pareto front.
- Every point on the curve meets the *same* GBW spec; you only choose whether the
  budget is spent on silicon area (weak inversion, efficient) or current (strong
  inversion, small & fast).
- A live three-axis radar mirrors the hand sketch; presets encode the design-target
  table (Minimize Area vs. Lowest Power).

**Model:** first-order single-stage OTA on a 180 nm-class node (SKY130, 1.8 V):
`gm = 2π·GBW·C_L`, `P ∝ 1/(gm/ID)`, `Area ∝ e^{+gm/ID}`, `fT` ceiling falls toward
weak inversion. Absolute numbers are illustrative; the *slopes* are the physics.

Live: https://borenw.github.io/gbw-power-area-tradeoff/

Built with Claude Code.

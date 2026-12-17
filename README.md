<!-- ak-author -->
<p align="center">
  <a href="https://eng-amer-karim.vercel.app"><img src="author.png" width="88" height="88" alt="Eng. Amer Karim"></a><br>
  <a href="https://eng-amer-karim.vercel.app"><b>Eng. Amer Karim</b> — Senior 2027 · One Day or Day One</a>
</p>

---

# Chaos

A double pendulum, integrated live, nine times over.

## What it does

- **Real equations of motion** - the coupled equations for two masses on massless rods, solved with fourth-order Runge-Kutta at 480 steps per simulated second
- **Nine copies** - every copy starts a thousandth of a radian from the next, so you can watch a difference too small to see grow until the copies are doing completely different things
- **Energy readout** - total mechanical energy and the drift from its starting value, so you can see the integrator holding on (about one part in ten million over twenty seconds)
- **Spread readout** - the largest angle difference between any two copies, wrapped to a half turn
- **Mass, rod length, release angle, gravity and damping** - all rebuild the system live
- **Glowing 3D trails** - the path of each lower bob, fading behind it

## Controls

- Drag to orbit, scroll to zoom
- Release, pause, and trails on or off

## Built with

JavaScript, Three.js and WebGL. The physics, the integrator and the readouts are written for this project.

## Author

Amer Karim

## Run it

Open index.html in a browser, or visit the GitHub Pages link.

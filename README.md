# Lissajous Curve Tracer

A modern, interactive visualization of Lissajous curves built with HTML5 Canvas and JavaScript. This application allows you to explore the beautiful mathematical patterns created by the intersection of two sinusoidal curves.

- **Real-time Visualization**: Watch Lissajous figures evolve instantly as you adjust parameters.
- **Frequency X (a) & Y (b)**: Control the oscillation frequency on each axis.

## The Math

The curves are generated using the parametric equations:

$$ x(t) = A \sin(a \cdot t + \delta) $$
$$ y(t) = B \sin(b \cdot t) $$

Where:

- $A, B$ are the amplitudes (scaled to canvas size).
- $a, b$ are the frequencies.
- $\delta$ is the phase shift.
- $t$ is time.

## License

This project is open source and available for personal and educational use.

# rt

A CPU ray tracer written in Rust. It renders spheres, cubes, cylinders and planes with diffuse lighting and shadows. The vector maths, intersections and image output are written by hand; the only dependency is `clap`, for command-line options.

| | |
|---|---|
| ![Green sphere](docs/scene1.png) | ![Red cube on a grey plane](docs/scene2.png) |
| ![All four shapes](docs/scene3.png) | ![The same scene from another angle](docs/scene4.png) |

## Run it

```bash
git clone https://github.com/mmahmood233/rt.git
cd rt
cargo run --release -- --scene 3 --output scene3.ppm
```

The output is a PPM image. Preview on macOS and GIMP can open it, or convert it with ImageMagick: `magick scene3.ppm scene3.png`.

## Options

| Option | Meaning | Default |
|---|---|---|
| `--scene <1-4>` | Which built-in scene to render | 1 |
| `--width`, `--height` | Image size in pixels | 800 × 600 |
| `--brightness <n>` | Light multiplier | 1.0 |
| `--fov <degrees>` | Camera field of view | 45 |
| `--output <file>` | Output file | standard output |

`--aa`, `--reflect` and `--mt` are accepted but do nothing yet. They are placeholders for antialiasing, reflections and multithreading.

## How it works

For each pixel, the camera casts a ray into the scene and finds the closest object it hits. A second ray goes from that point to the light. If something blocks it, the point is in shadow; otherwise its brightness depends on the angle between the surface and the light (Lambertian shading).

## Tests

```bash
cargo test    # 11 tests
```

## Build your own scene

[docs/GUIDE.md](docs/GUIDE.md) is a step-by-step guide to adding objects, moving the camera and changing the light.

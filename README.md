# CPU Ray Tracer

A simple but correct CPU ray tracer implemented in Rust that outputs PPM P3 ASCII images with realistic lighting and hard shadows.

## Table of Contents
- [Quick Start](#quick-start)
- [Features](#features)
- [How to Use](#how-to-use)
- [Creating Objects](#creating-objects)
- [Adjusting Brightness and Lighting](#adjusting-brightness-and-lighting)
- [Camera Control](#camera-control)
- [Understanding Coordinates](#understanding-coordinates)
- [Creating New Scenes](#creating-new-scenes)
- [Troubleshooting](#troubleshooting)
- [Technical Details](#technical-details)

---

## 🎓 Complete Beginner's Guide

**New to this project?** This section will teach you everything you need to know, step by step.

### What This Ray Tracer Does

This program creates 3D images by simulating how light bounces off objects. You can:
- Create 3D shapes (spheres, cubes, cylinders, planes)
- Position them anywhere in 3D space
- Add lights and shadows
- Move the camera to view from different angles
- Save the result as an image file

### Your First Scene - Step by Step

Let's create a simple scene with one red sphere. Follow these exact steps:

#### Step 1: Open the Code File

1. Navigate to the project folder: `cd rt`
2. Open `src/main.rs` in any text editor (VS Code, Sublime, Notepad++, etc.)
3. Find line 59 where it says `match args.scene {`

#### Step 2: Add Your Scene

Scroll down to find the `_ => {` line (around line 192). **Before** that line, add this code:

```rust
5 => {
    // Scene 5: My first custom scene!
    
    // Set background color (light blue sky)
    scene.background_color = Vec3::new(0.5, 0.7, 1.0);
    
    // Add a gray floor
    scene.add_object(Box::new(Plane::horizontal(-1.5, Material::gray())));
    
    // Add a red sphere in the center
    scene.add_object(Box::new(Sphere::new(
        Vec3::new(0.0, 0.0, -3.0),  // Position: center, 3 units away
        1.0,                        // Radius: 1.0 units
        Material::red(),            // Color: red
    )));
    
    // Add a light above and to the side
    scene.add_light(Light::white_light(
        Vec3::new(2.0, 3.0, -1.0),  // Light position
        args.brightness,             // Brightness
    ));
    
    // Set up the camera
    camera = Camera::new(
        Vec3::new(0.0, 1.0, 0.0),    // Camera position: slightly above
        Vec3::new(0.0, 0.0, -3.0),   // Looking at: the sphere
        Vec3::unit_y(),              // Up direction: Y axis
        args.fov,                    // Field of view
        args.width as f64 / args.height as f64,  // Aspect ratio
    );
}
```

#### Step 3: Save and Build

1. Save the file (Ctrl+S or Cmd+S)
2. In terminal, run: `cargo build --release`
3. Wait for it to compile (takes ~10-30 seconds first time)

#### Step 4: Generate Your Image

```bash
cargo run --release -- --scene 5 --output my_first_scene.ppm
```

#### Step 5: View Your Image

Open `my_first_scene.ppm` in your web browser or image viewer. You should see a red sphere on a gray floor with a blue sky!

### Now Let's Modify It!

#### Make the Sphere Blue

Change this line:
```rust
Material::red(),            // Color: red
```
To:
```rust
Material::blue(),           // Color: blue
```

Rebuild and run again to see the change!

#### Add a Second Sphere

After the first sphere code, add:
```rust
// Add a green sphere to the left
scene.add_object(Box::new(Sphere::new(
    Vec3::new(-2.0, 0.0, -4.0),  // Position: left side, farther back
    0.7,                         // Radius: smaller
    Material::green(),           // Color: green
)));
```

#### Add a Cube

Add this after the spheres:
```rust
// Add a blue cube on the right
scene.add_object(Box::new(Cube::new(
    Vec3::new(1.5, -1.5, -4.0),  // Bottom-left-back corner
    Vec3::new(2.5, -0.5, -3.0),  // Top-right-front corner
    Material::blue(),            // Color: blue
)));
```

#### Make It Brighter

When running, add the brightness flag:
```bash
cargo run --release -- --scene 5 --brightness 2.0 --output bright_scene.ppm
```

#### Change Camera Angle

Change the camera position to view from the side:
```rust
camera = Camera::new(
    Vec3::new(4.0, 2.0, -1.0),   // Camera position: far right and above
    Vec3::new(0.0, 0.0, -3.0),   // Still looking at center
    Vec3::unit_y(),
    args.fov,
    args.width as f64 / args.height as f64,
);
```

**That's it!** You now know the basics. Keep reading for detailed explanations of each feature.

---

## Quick Start

### Installation
```bash
# Clone or navigate to the project directory
cd rt

# Build the project (optimized)
cargo build --release
```

### Generate the Four Pre-Made Scenes
```bash
# Scene 1: Bright green sphere with blue background
cargo run --release -- --scene 1 --output scene1.ppm

# Scene 2: Red cube on gray plane with shadows
cargo run --release -- --scene 2 --output scene2.ppm

# Scene 3: All primitives (sphere, cylinder, cube) on plane
cargo run --release -- --scene 3 --output scene3.ppm

# Scene 4: Same as Scene 3, different camera angle
cargo run --release -- --scene 4 --output scene4.ppm
```

### View Your Images
The images are saved as `.ppm` files. You can open them with:
- **Web browsers** (Chrome, Firefox, Safari) - just drag and drop
- **GIMP** (free image editor)
- **IrfanView** (Windows)
- **Preview** (macOS)
- **ImageMagick** to convert: `convert scene1.ppm scene1.png`

---

## Features

✅ **Four Geometric Primitives**
- Sphere (with radius)
- Cube (axis-aligned bounding box)
- Plane (infinite horizontal or vertical)
- Cylinder (finite with caps)

✅ **Realistic Rendering**
- Lambertian diffuse shading
- Hard shadows via shadow rays
- Ambient lighting
- Configurable light brightness

✅ **Camera System**
- Movable camera position
- Adjustable look-at target
- Field of view (FOV) control
- Aspect ratio support

✅ **Flexible Configuration**
- Command-line interface (CLI)
- Adjustable resolution (default 800×600)
- Brightness control
- Multiple pre-configured scenes

✅ **Output Format**
- ASCII PPM (P3) format
- Compatible with most image viewers
- Easy to convert to PNG/JPEG

---

## How to Use

### Basic Command Structure
```bash
cargo run --release -- [OPTIONS]
```

### CLI Options
| Option | Description | Default |
|--------|-------------|---------|
| `--width <WIDTH>` | Image width in pixels | 800 |
| `--height <HEIGHT>` | Image height in pixels | 600 |
| `--scene <SCENE>` | Scene number (1-4) | 1 |
| `--brightness <BRIGHTNESS>` | Light brightness multiplier | 1.0 |
| `--fov <FOV>` | Camera field of view (degrees) | 45.0 |
| `--output <OUTPUT>` | Output file path | stdout |
| `--aa <AA>` | Antialiasing samples (future) | - |
| `--reflect` | Enable reflections (future) | - |
| `--mt` | Enable multithreading (future) | - |

### Examples
```bash
# High resolution image
cargo run --release -- --scene 3 --width 1920 --height 1080 --output hd_scene3.ppm

# Brighter lighting
cargo run --release -- --scene 2 --brightness 1.5 --output bright_scene2.ppm

# Wider field of view
cargo run --release -- --scene 4 --fov 75 --output wide_scene4.ppm

# Output to stdout and pipe to file
cargo run --release -- --scene 1 > my_scene.ppm
```

---

## Code Examples

### Creating Objects

```rust
use rt::math::Vec3;
use rt::material::Material;
use rt::shapes::{Sphere, Cube, Plane, Cylinder};

// Create a red sphere
let sphere = Sphere::new(
    Vec3::new(0.0, 0.0, -3.0),  // center
    1.0,                        // radius
    Material::red(),            // material
);

// Create a blue cube
let cube = Cube::new(
    Vec3::new(-1.0, -2.0, -4.0), // min corner
    Vec3::new(1.0, 0.0, -2.0),   // max corner
    Material::blue(),
);

// Create a horizontal plane (floor)
let plane = Plane::horizontal(-2.0, Material::gray());

// Create a green cylinder
let cylinder = Cylinder::new(
    Vec3::new(0.0, -2.0, -6.0), // center
    0.8,                        // radius
    2.0,                        // height
    Material::green(),
);
```

### Materials and Colors

```rust
use rt::material::Material;
use rt::math::Vec3;

// Predefined materials
let red_material = Material::red();
let green_material = Material::green();
let blue_material = Material::blue();
let white_material = Material::white();
let gray_material = Material::gray();

// Custom material with specific albedo (color)
let custom_material = Material::new(Vec3::new(0.8, 0.4, 0.2)); // Orange-ish

// Materials with specular highlights (for future Phong shading)
let shiny_material = Material::with_specular(
    Vec3::new(0.7, 0.7, 0.9), // albedo
    0.5,                      // specular coefficient
    32.0,                     // shininess
);
```

## Adjusting Brightness and Lighting

### 💡 Quick Brightness Control (CLI)

The easiest way to change brightness is using the `--brightness` flag:

```bash
# Make Scene 1 twice as bright
cargo run --release -- --scene 1 --brightness 2.0 --output bright.ppm

# Make Scene 2 half as bright
cargo run --release -- --scene 2 --brightness 0.5 --output dim.ppm

# Very bright Scene 3
cargo run --release -- --scene 3 --brightness 3.0 --output very_bright.ppm
```

### 🔧 Changing Light in Code

To modify lighting in `src/main.rs`, find your scene and edit the `add_light` section:

```rust
// BRIGHT SCENE (like Scene 1)
scene.add_light(Light::white_light(
    Vec3::new(0.0, 0.0, 1.0),  // light position
    args.brightness * 2.0,      // very bright (2x multiplier)
));

// DIM SCENE (like Scene 2)
scene.add_light(Light::white_light(
    Vec3::new(2.0, 3.0, -1.0),  // light position
    args.brightness * 0.6,      // dimmer (0.6x multiplier)
));

// MEDIUM SCENE (like Scene 3)
scene.add_light(Light::white_light(
    Vec3::new(2.0, 4.0, -1.0),  // light position
    args.brightness * 0.8,      // medium (0.8x multiplier)
));
```

### 🎨 Understanding Light Values

**Brightness multipliers:**
- `0.0` = completely dark (no light)
- `0.5` = half brightness (dim)
- `1.0` = normal brightness
- `2.0` = twice as bright
- `3.0` = very bright

**Light position affects shadows:**
```rust
// Light from above creates downward shadows
Vec3::new(0.0, 5.0, 0.0)

// Light from the side creates side shadows
Vec3::new(5.0, 2.0, -2.0)

// Light from front avoids shadows (like Scene 1)
Vec3::new(0.0, 0.0, 1.0)
```

### 📝 Step-by-Step: Make Scene 2 Brighter

1. Open `src/main.rs`
2. Find the line `2 =>` (Scene 2)
3. Find this line:
   ```rust
   args.brightness * 0.6, // Dimmer than scene 1
   ```
4. Change `0.6` to a higher number like `1.2`:
   ```rust
   args.brightness * 1.2, // Brighter now
   ```
5. Save and run:
   ```bash
   cargo run --release -- --scene 2 --output brighter_scene2.ppm
   ```

### Camera Positioning and Rotation

```rust
use rt::camera::Camera;
use rt::math::Vec3;

// Default camera (looking down -Z axis)
let camera = Camera::new(
    Vec3::new(0.0, 0.0, 0.0),   // look_from (camera position)
    Vec3::new(0.0, 0.0, -1.0),  // look_at (target point)
    Vec3::unit_y(),             // up vector (Y up)
    45.0,                       // fov (field of view in degrees)
    16.0 / 9.0,                 // aspect_ratio (width/height)
);

// Camera positioned to the side and above
let side_camera = Camera::new(
    Vec3::new(4.0, 2.0, -1.0),  // position: to the right and above
    Vec3::new(0.0, -1.0, -4.0), // target: looking at scene center
    Vec3::unit_y(),             // up vector
    36.0,                       // narrower field of view
    16.0 / 9.0,                 // aspect ratio
);

// Camera looking from behind and above
let overhead_camera = Camera::new(
    Vec3::new(0.0, 5.0, 2.0),   // position: high and behind
    Vec3::new(0.0, -2.0, -4.0), // target: looking down at scene
    Vec3::unit_y(),             // up vector
    60.0,                       // wider field of view
    4.0 / 3.0,                  // different aspect ratio
);
```

## Creating Objects - Step by Step

All objects are created in `src/main.rs`. To modify a scene, find the corresponding `match` case (e.g., `1 =>` for Scene 1).

### 🔵 Create a Sphere

**What you need:** Center position (x, y, z) and radius

```rust
// Basic green sphere
scene.add_object(Box::new(Sphere::new(
    Vec3::new(0.0, 0.0, -3.0),  // center (x, y, z)
    1.2,                        // radius
    Material::green(),          // color
)));
```

**Step-by-step:**
1. Open `src/main.rs`
2. Find the scene you want to modify (e.g., `1 =>` for Scene 1)
3. Add or modify the `Sphere::new()` call
4. Change the numbers:
   - First 3 numbers = position (x, y, z)
   - Fourth number = radius (size)
   - Last parameter = color

**Examples:**
```rust
// Move sphere to the right and make it bigger
scene.add_object(Box::new(Sphere::new(
    Vec3::new(2.0, 0.0, -3.0),  // moved right (positive X)
    1.5,                        // bigger radius
    Material::red(),            // red color
)));

// Small blue sphere on the left
scene.add_object(Box::new(Sphere::new(
    Vec3::new(-1.5, 0.5, -2.5), // left and up
    0.5,                        // small
    Material::blue(),
)));
```

### 🔴 Create a Cube

**What you need:** Two opposite corners (min and max)

```rust
// Basic red cube
scene.add_object(Box::new(Cube::new(
    Vec3::new(-0.5, -1.5, -3.7), // bottom-left-back corner
    Vec3::new(0.5, -0.5, -2.7),  // top-right-front corner
    Material::red(),
)));
```

**Step-by-step:**
1. Open `src/main.rs`
2. Find your scene section
3. Add `Cube::new()` with two corner positions
4. The cube will fill the space between these two points

**Examples:**
```rust
// Bigger cube to the right
scene.add_object(Box::new(Cube::new(
    Vec3::new(1.0, -1.5, -4.0),  // start corner
    Vec3::new(3.0, 0.5, -2.0),   // end corner
    Material::blue(),
)));

// Tall thin cube (tower)
scene.add_object(Box::new(Cube::new(
    Vec3::new(-0.3, -1.5, -3.0), // narrow base
    Vec3::new(0.3, 1.5, -2.5),   // tall height
    Material::green(),
)));
```

### ⬜ Create a Plane (Ground/Floor)

**What you need:** Y-coordinate for horizontal plane height

```rust
// Horizontal ground plane at y = -1.5
scene.add_object(Box::new(Plane::horizontal(-1.5, Material::gray())));
```

**Step-by-step:**
1. Open `src/main.rs`
2. Add `Plane::horizontal()` with the Y height
3. Negative Y = below origin, Positive Y = above origin

**Examples:**
```rust
// Floor at ground level
scene.add_object(Box::new(Plane::horizontal(-2.0, Material::gray())));

// Ceiling above objects
scene.add_object(Box::new(Plane::horizontal(3.0, Material::white())));
```

### 🔵 Create a Cylinder

**What you need:** Bottom center position, radius, and height

```rust
// Vertical blue cylinder
scene.add_object(Box::new(Cylinder::new(
    Vec3::new(0.0, -1.5, -4.5), // bottom center (x, y, z)
    0.6,                        // radius (thickness)
    2.5,                        // height
    Material::blue(),
)));
```

**Step-by-step:**
1. Open `src/main.rs`
2. Add `Cylinder::new()` with position, radius, and height
3. The cylinder grows upward (in +Y direction) from the bottom center

**Examples:**
```rust
// Thick short cylinder (like a can)
scene.add_object(Box::new(Cylinder::new(
    Vec3::new(1.0, -1.5, -3.0), // position
    0.8,                        // thick
    1.0,                        // short
    Material::red(),
)));

// Thin tall cylinder (like a pole)
scene.add_object(Box::new(Cylinder::new(
    Vec3::new(-2.0, -1.5, -5.0), // position
    0.3,                         // thin
    3.0,                         // tall
    Material::green(),
)));
```

## 📝 How to Modify Existing Scenes - Complete Examples

### Example 1: Make Scene 1 Have Two Spheres

**Goal:** Add a second blue sphere next to the green one in Scene 1.

**Step-by-step:**

1. Open `src/main.rs`
2. Find line 60: `1 => {` (Scene 1)
3. Find the existing sphere code (around line 64-68)
4. **After** the existing sphere, add this:

```rust
// Add a second blue sphere to the right
scene.add_object(Box::new(Sphere::new(
    Vec3::new(2.0, 0.0, -3.5),  // Position: to the right
    0.8,                        // Radius: slightly smaller
    Material::blue(),           // Color: blue
)));
```

5. Save, rebuild: `cargo build --release`
6. Run: `cargo run --release -- --scene 1 --output scene1_two_spheres.ppm`

**Result:** You'll now see a green sphere and a blue sphere side by side!

### Example 2: Add a Cylinder to Scene 2

**Goal:** Add a tall blue cylinder next to the cube in Scene 2.

**Step-by-step:**

1. Open `src/main.rs`
2. Find line 84: `2 => {` (Scene 2)
3. Find where the cube is added (around line 89-93)
4. **After** the cube code, add:

```rust
// Add a blue cylinder
scene.add_object(Box::new(Cylinder::new(
    Vec3::new(1.5, -1.5, -3.0),  // Bottom center position
    0.4,                         // Radius
    2.0,                         // Height
    Material::blue(),            // Color: blue
)));
```

5. Save, rebuild, and run:
```bash
cargo build --release
cargo run --release -- --scene 2 --output scene2_with_cylinder.ppm
```

**Result:** Scene 2 now has a cube AND a cylinder!

### Example 3: Change Scene 3 Camera to Top-Down View

**Goal:** View Scene 3 from directly above, looking down.

**Step-by-step:**

1. Open `src/main.rs`
2. Find line 109: `3 => {` (Scene 3)
3. Find the camera setup (around line 142-148)
4. **Replace** the camera code with:

```rust
camera = Camera::new(
    Vec3::new(0.0, 8.0, -3.0),   // Camera HIGH above the scene
    Vec3::new(0.0, -1.5, -4.0),  // Looking DOWN at the floor
    Vec3::new(0.0, 0.0, -1.0),   // Up direction: toward -Z
    70.0,                        // Wider FOV to see more
    args.width as f64 / args.height as f64,
);
```

5. Save, rebuild, and run:
```bash
cargo build --release
cargo run --release -- --scene 3 --output scene3_topdown.ppm
```

**Result:** You're now looking down at the scene from above, like a bird's eye view!

### Example 4: Make Scene 2 Much Brighter

**Goal:** Make Scene 2 as bright as Scene 1.

**Step-by-step:**

1. Open `src/main.rs`
2. Find line 84: `2 => {` (Scene 2)
3. Find the light setup (around line 96-99)
4. Find this line:
   ```rust
   args.brightness * 0.6, // Dimmer than scene 1
   ```
5. **Change** `0.6` to `2.0`:
   ```rust
   args.brightness * 2.0, // Now very bright!
   ```

6. Save, rebuild, and run:
```bash
cargo build --release
cargo run --release -- --scene 2 --output scene2_bright.ppm
```

**Result:** Scene 2 is now super bright!

### Example 5: Add Multiple Objects to Scene 1

**Goal:** Create a scene with 3 spheres, 1 cube, and 1 cylinder.

**Complete code to add after the existing Scene 1 sphere:**

```rust
// Blue sphere on the left
scene.add_object(Box::new(Sphere::new(
    Vec3::new(-2.5, 0.0, -3.5),
    0.7,
    Material::blue(),
)));

// Red sphere on the right
scene.add_object(Box::new(Sphere::new(
    Vec3::new(2.5, 0.0, -3.5),
    0.7,
    Material::red(),
)));

// Small cube in front
scene.add_object(Box::new(Cube::new(
    Vec3::new(-0.5, -0.5, -2.0),
    Vec3::new(0.5, 0.5, -1.0),
    Material::gray(),
)));

// Tall cylinder in back
scene.add_object(Box::new(Cylinder::new(
    Vec3::new(0.0, -1.0, -5.0),
    0.5,
    3.0,
    Material::blue(),
)));
```

**Result:** A complex scene with 5 objects total!

### Example 6: Change Light Position to Remove Shadows

**Goal:** Move the light in Scene 2 to be in front, eliminating shadows.

**Step-by-step:**

1. Open `src/main.rs`
2. Find Scene 2 light (around line 96-99)
3. Find this line:
   ```rust
   Vec3::new(2.0, 3.0, -1.0),
   ```
4. **Change** to:
   ```rust
   Vec3::new(0.0, 0.0, 1.0),  // Light from front (behind camera)
   ```

5. Save, rebuild, and run

**Result:** No more shadows! The light is now coming from the camera's direction.

### Example 7: Create a Close-Up View

**Goal:** Get a close-up view of the sphere in Scene 1.

**Step-by-step:**

1. Find Scene 1 camera (around line 76-82)
2. **Change** the camera position:

```rust
camera = Camera::new(
    Vec3::new(0.0, 0.0, -1.0),   // Move camera MUCH closer
    Vec3::new(0.0, 0.0, -3.0),   // Still looking at sphere
    Vec3::unit_y(),
    args.fov,
    args.width as f64 / args.height as f64,
);
```

**Result:** The sphere fills most of the frame - a close-up shot!

## Scene Descriptions

### Scene 1: Bright Green Sphere
- **Objects**: Single green sphere
- **Plane**: None
- **Lighting**: Very bright (2.0x multiplier), positioned in front to avoid shadows
- **Camera**: Front view at origin
- **Background**: Light blue sky
- **Purpose**: Brightest scene, demonstrates basic sphere rendering without shadows

### Scene 2: Red Cube with Shadows
- **Objects**: Red cube on gray plane
- **Plane**: Horizontal at y = -1.5
- **Lighting**: Dimmer (0.6x multiplier), positioned to cast shadows
- **Camera**: Slightly elevated front view
- **Background**: Light blue sky
- **Purpose**: Shows cube intersection, plane rendering, hard shadows, and brightness control

### Scene 3: All Primitives Together
- **Objects**: Green sphere (left), blue cylinder (center), red cube (right), all on gray plane
- **Plane**: Horizontal at y = -1.5
- **Lighting**: Medium brightness (0.8x), positioned above and to the side
- **Camera**: Elevated and pulled back (60° FOV) to show all objects
- **Background**: Light blue sky
- **Purpose**: Demonstrates all four primitive types with proper shadows and composition

### Scene 4: Different Camera Angle
- **Objects**: Identical to Scene 3
- **Lighting**: Same as Scene 3
- **Camera**: Side view from (-4.0, 0.5, -1.0) with wider 65° FOV
- **Background**: Light blue sky
- **Purpose**: Shows how camera positioning dramatically changes the view of the same scene

## Technical Implementation

### Ray Tracing Pipeline
1. **Ray Generation**: Camera generates rays through each pixel
2. **Intersection Testing**: Test ray against all scene objects
3. **Shading**: Calculate Lambertian diffuse lighting at hit points
4. **Shadow Rays**: Cast rays toward lights to check for occlusion
5. **Color Output**: Convert final color to RGB and write to PPM

### Coordinate System
- **Right-handed**: X right, Y up, Z forward (toward viewer)
- **Camera Default**: Positioned at origin, looking down -Z axis
- **World Units**: Arbitrary units, objects positioned in negative Z

## 📍 Understanding Coordinates (X, Y, Z)

### The Basics

Think of the coordinate system like this:
- **X axis**: Left/Right movement (Negative = left, Positive = right)
- **Y axis**: Up/Down movement (Negative = down, Positive = up)  
- **Z axis**: Forward/Backward depth (Negative = in front of camera, Positive = behind camera)

### ⚠️ Critical Rule: Objects Must Have Negative Z!

For objects to be visible, they **must** be in front of the camera (negative Z).

### 🎯 Safe Position Ranges

| Axis | Safe Range | Meaning |
|------|------------|----------|
| X | -3.0 to +3.0 | Left to right across screen |
| Y | -2.0 to +2.0 | Bottom to top of screen |
| Z | -0.5 to -6.0 | Close to far from camera |

### Intersection Algorithms
- **Sphere**: Analytic solution using quadratic formula
- **Plane**: Point-normal form intersection
- **Cube**: Slab method for axis-aligned bounding boxes (AABB)
- **Cylinder**: Finite cylinder with caps, quadratic + linear intersections

### Shadow Implementation
- **Hard Shadows**: Binary shadow test (fully lit or fully shadowed)
- **Shadow Rays**: Cast from hit points toward each light source
- **EPSILON Bias**: 1e-4 offset to prevent self-intersection artifacts
- **Ambient Light**: Small ambient term (10%) prevents completely black shadows

## Performance Notes

- **Single-threaded**: Clean, readable implementation
- **No Optimization**: Focus on correctness over speed
- **Memory Usage**: Minimal allocations, stack-based ray tracing
- **Render Times**: ~1-2 seconds for 800×600 on modern hardware

## File Structure

```
src/
├── main.rs           # CLI interface and scene definitions
├── math.rs           # Vec3, Ray, and mathematical operations
├── camera.rs         # Camera with adjustable position/FOV
├── material.rs       # Material properties and predefined colors
├── ppm.rs            # PPM P3 format writer
├── render.rs         # Ray tracing and shading logic
├── scene.rs          # Scene management and lighting
└── shapes/
    ├── mod.rs        # Shape traits and transforms
    ├── sphere.rs     # Sphere primitive
    ├── plane.rs      # Plane primitive
    ├── cube.rs       # Cube (AABB) primitive
    └── cylinder.rs   # Cylinder primitive
```

## 🆕 Creating New Scenes

Want to add Scene 5? Here's how:

1. Open `src/main.rs` and find `match args.scene {` (around line 59)
2. Before the `_ => {` line, add:

```rust
5 => {
    scene.background_color = Vec3::new(0.5, 0.7, 1.0);
    scene.add_object(Box::new(Plane::horizontal(-1.5, Material::gray())));
    
    // Add your objects here
    scene.add_object(Box::new(Sphere::new(
        Vec3::new(0.0, 0.0, -3.0),
        1.0,
        Material::red(),
    )));
    
    scene.add_light(Light::white_light(
        Vec3::new(2.0, 3.0, -1.0),
        args.brightness,
    ));
    
    camera = Camera::new(
        Vec3::new(0.0, 1.0, 0.0),
        Vec3::new(0.0, 0.0, -3.0),
        Vec3::unit_y(),
        args.fov,
        args.width as f64 / args.height as f64,
    );
}
```

3. Test it: `cargo run --release -- --scene 5 --output scene5.ppm`

## 🚨 Troubleshooting

### Can't see my object?
- ✅ Check Z coordinate is negative (e.g., `-3.0` not `3.0`)
- ✅ Check object is within view range (X: -3 to +3, Y: -2 to +2)
- ✅ Check object size isn't too small

### Scene too dark?
```bash
cargo run --release -- --scene 1 --brightness 2.0
```

### Scene too bright?
```bash
cargo run --release -- --scene 1 --brightness 0.5
```

### No shadows visible?
- Light might be in front (like Scene 1)
- Add a plane to receive shadows
- Move light to side/above: `Vec3::new(2.0, 4.0, -1.0)`

### Cube looks wrong?
Make sure min corner < max corner:
```rust
// Correct
Cube::new(
    Vec3::new(-1.0, -1.0, -4.0), // min (smaller values)
    Vec3::new(1.0, 1.0, -2.0),   // max (larger values)
    Material::red(),
)
```

## Limitations

- **Single-threaded**: No parallel ray tracing
- **No Antialiasing**: Aliasing artifacts may be visible
- **No Reflection/Refraction**: Only diffuse materials
- **No Textures**: Solid colors only
- **No Acceleration**: Brute force intersection testing

## Future Enhancements

The codebase is designed for easy extension:

- **Multithreading**: Add Rayon for parallel pixel rendering
- **Antialiasing**: Implement supersampling with multiple rays per pixel
- **Reflection**: Add recursive ray tracing for mirrors
- **Textures**: UV mapping and procedural textures
- **Acceleration**: BVH or spatial partitioning for complex scenes

## Dependencies

- `clap`: Command-line argument parsing
- Standard library only (no external math or image libraries)

## License

This project is a learning implementation of ray tracing fundamentals.

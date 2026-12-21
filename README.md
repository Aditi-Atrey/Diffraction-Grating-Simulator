# 🌈 Optical Diffraction Grating & Spectrum Simulator

An interactive, two-way wave-optics simulation built with HTML5 Canvas and Vanilla JavaScript. It models polychromatic light dispersion through a plane transmission diffraction grating and calculates unknown wavelengths from measured diffraction angles in real time.

🔗 **Live Demo:** https://aditi-atrey.github.io/Diffraction-Grating-Simulator/

---

## 🔬 Scientific Principle

When light passes through a plane transmission diffraction grating with slit spacing `d`, constructive interference occurs at specific diffraction angles `θ` governed by the grating equation:

**`d · sin(θ) = n · λ`**

Where:
* **`d`** = Grating element (`0.0254 m / LPI`)
* **`θ`** = Angle of diffraction (in degrees)
* **`n`** = Order of the spectrum (`1, 2, 3...`)
* **`λ`** = Wavelength of light (in Angstroms, `Å`, where `1 Å = 10⁻¹⁰ m`)

### Two-Way Calculation Modes
1. **Forward Mode (Solve `θ`):** `θ = arcsin((n · λ) / d)`
2. **Inverse Spectrometer Lab Mode (Solve `λ`):** `λ = (d · sin(θ)) / n`

---

## ✨ Features

* **Forward Spectrum Mode (Solve `θ`):** Simulates polychromatic white light dispersing into seven VIBGYOR spectral bands (`4100 Å` Violet to `6500 Å` Red) and flags physical limits where `sin(θ) > 1` (diffraction angle exceeds `90°`).
* **Spectrometer Lab Mode (Solve `λ`):** Replicates a physical optical spectrometer lab experiment—adjust grating density (`d`), diffraction order (`n`), and measured angle (`θ`) to dynamically compute `λ` in Angstroms and classify it into Ultraviolet, Visible (VIBGYOR), or Infrared bands.
* **Real-Time Optical Ray Tracing:** Renders the incident beam, central maximum (`n = 0`), and symmetric upper/lower diffracted rays on an HTML5 Canvas.
* **Zero Dependencies:** Runs natively in any modern web browser with no external frameworks or build tools.

---

## 🎮 How to Use

1. Open the [Live Demo](https://github.io) in your browser.
2. Select your mode from the top-right toggle:
   * **Forward Spectrum (Solve θ):** Move the **Grating Density (LPI)** and **Diffraction Order (n)** sliders to observe how angular spread changes across the spectrum.
   * **Spectrometer Lab (Solve λ):** Move the **Measured Angle (θ)** slider alongside **LPI** and **Order (n)** to calculate the corresponding wavelength `λ` and see its spectral color.

---

## 🛠️ Tech Stack

* **HTML5 Canvas API** – Real-time 2D optical ray and screen rendering
* **Vanilla JavaScript (ES6)** – Trigonometric solver, wavelength classifier, and DOM updates
* **CSS3** – Responsive dark-mode laboratory interface

---

## 📂 Project Structure

```text
Diffraction-Grating-Simulator/
├── index.html      # Complete simulation UI, physics engine, and Canvas renderer
├── README.md       # Project documentation
└── LICENSE         # MIT License
```
---

## 🚀 Run Locally
1. Clone the repository:
   ```bash
   git clone https://github.com/Aditi-Atrey/Diffraction-Grating-Simulator
2. Open index.html in any modern web browser.



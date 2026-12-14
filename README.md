# 🌈 Optical Diffraction Grating Simulator

An interactive web-based physics simulation that models light dispersion through a plane transmission diffraction grating in real time.

🔗 **Live Demo:** [https://github.io](https://aditi-atrey.github.io/Diffraction-Grating-Simulator/)

## 🔬 Scientific Principle
When polychromatic white light passes through a diffraction grating with slit spacing `d`, constructive interference occurs at specific diffraction angles `θ` governed by the grating equation:

**`d · sin(θ) = n · λ`**

Where:
* **`d`** = Grating element (`0.0254 m / LPI`)
* **`θ`** = Angle of diffraction
* **`n`** = Order of the spectrum (`1, 2, 3...`)
* **`λ`** = Wavelength of incident light (`4100 Å` to `6500 Å`)

## ✨ Features
* **Real-Time Ray Tracing:** Visualizes central maxima (`n = 0`) and symmetric upper/lower spectral orders across VIBGYOR wavelengths.
* **Dynamic Controls:** Adjust grating density (`2,500` to `25,000` lines per inch) and spectral order (`n = 1` to `3`).
* **Physical Boundary Detection:** Automatically flags wavelengths where `sin(θ) > 1` (diffraction angle exceeds `90°`).

## 🛠️ Tech Stack
* HTML5 Canvas API
* Vanilla JavaScript (ES6)
* CSS3

## 🚀 Run Locally
1. Clone the repository:
   ```bash
   git clone https://github.com/Aditi-Atrey/Diffraction-Grating-Simulator
   ```
2. Open `index.html` in any modern web browser.

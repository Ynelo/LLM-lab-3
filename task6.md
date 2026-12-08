## Laser Guide Stars (LGS) in Adaptive Optics (AO)

### 1. Why We Need a Reference Star  
* **Atmospheric turbulence** introduces time‑varying phase distortions in the wavefront that reaches a ground‑based telescope.  
* Adaptive optics removes those distortions by measuring the wavefront with a **wavefront sensor (WFS)** and then correcting it with a **deformable mirror (DM)**.  
* The WFS needs a bright, point‑like source that is *co‑located* with the science target so that the measured distortions describe the same column of atmosphere.  
* Natural guide stars (NGS) are scarce: only a few % of the sky has a star bright enough (mag ≈ 12–14) within the required angular distance (typically < 30″ for high‑order AO).  

**Laser Guide Stars solve that scarcity problem** by creating an artificial star wherever we point the telescope.

---

### 2. How a Laser Guide Star Is Made  

| Type | Altitude of the “star” | Physical principle | Typical laser |
|------|-----------------------|--------------------|---------------|
| **Rayleigh LGS** | 10–30 km (lower atmosphere) | Elastic back‑scatter of photons from air molecules (Rayleigh scattering) | 355 nm (frequency‑tripled Nd:YAG) or 532 nm (frequency‑doubled Nd:YAG) |
| **Sodium (Na) LGS** | ≈ 90 km (mesosphere) | Resonant fluorescence of Na atoms in the natural sodium layer (≈ 10 km thick) | 589 nm (tuned to Na D₂ line) |

**Key steps common to both types**

1. **Laser launch** – The beam is sent either from a launch telescope mounted on the primary (on‑axis) or from a separate off‑axis telescope near the main aperture.
2. **Propagation through the atmosphere** – The beam expands and may be pre‑compensated (with a *launch‑path AO* or a *beam‑shaping system*) to stay well‑collimated at the target altitude.
3. **Back‑scatter/fluorescence** – A tiny fraction of photons are scattered or re‑emitted back toward the telescope, forming a point‑like source.
4. **Range gating (Rayleigh only)** – A fast optical shutter (Pockels cell) or a gated detector only accepts photons from the desired altitude, rejecting low‑altitude return that would blur the “star.”
5. **Wavefront sensing** – The returned photons are collected with the same telescope optics used for the science target and directed to a wavefront sensor.

---

### 3. Wavefront Sensing with an LGS  

#### 3.1 Shack‑Hartmann (most common)  
* The returning beam is imaged onto a lenslet array.  
* Each sub‑aperture forms a spot on a detector (usually a CCD or CMOS sensor).  
* The spot **centroid shift** relative to a calibrated reference gives the local wavefront slope.  

#### 3.2 Alternative sensors  
| Sensor | Advantage | Use case |
|--------|-----------|----------|
| **Pyramid WFS** | Higher sensitivity for bright LGS; can be modulated | Extreme AO (ExAO) systems |
| **Curvature WFS** | Simpler optics, works with lower photon flux | Some laser‑sodium systems |
| **Quad‑cell / Scintillation sensors** | Very fast, low‑noise | High‑speed tip‑tilt estimation (see below) |

---

### 4. Closing the AO Loop  

1. **Measure** the wavefront at a high frame rate (typically 500 – 2000 Hz).  
2. **Compute** the correction command: a reconstruction matrix translates slopes → DM actuator voltages.  
3. **Apply** the command to the deformable mirror, which changes its surface shape to cancel the measured phase error.  
4. **Iterate** every few milliseconds, keeping the corrected wavefront within a few tens of nanometers RMS.

**Real‑time computers** (GPUs, FPGAs, or dedicated DSPs) do the reconstruction in < 1 ms to keep up with atmospheric coherence times (τ₀ ≈ 1–5 ms).

---

### 5. The “Tip‑Tilt” Problem  

* The laser beam *travels* through the same turbulence that it later samples, so the LGS **does not carry absolute tip‑tilt information** (the overall image motion) because any jitter is “common‑mode” to both the outgoing and incoming paths.  
* Consequently, an LGS AO system still needs a **natural tip‑tilt reference star** within a few arcminutes.  
* If no sufficiently bright star exists, several strategies are used:  
  * **Low‑order NGS** (mag ≈ 16–18) for just tip‑tilt; the high‑order correction still comes from the LGS.  
  * **Multiple LGS (MCAO)** – tomography can partially recover tip‑tilt from the combined geometry.  
  * **Infrared tip‑tilt sensors** that can work with fainter stars.  

---

### 6. Types of AO Systems that Use LGS  

| AO Mode | LGS Configuration | Typical Science |
|--------|-------------------|-----------------|
| **Single‑Conjugate AO (SCAO)** | One Na LGS + NGS tip‑tilt | High‑resolution imaging, near‑IR spectroscopy |
| **Laser Tomographic AO (LTAO)** | Several Na LGS (3‑5) to reconstruct 3‑D turbulence | Wide‑field spectroscopy (e.g., ELT MOS) |
| **Multi‑Conjugate AO (MCAO)** | Multiple LGS (often 5‑9) + several DMs placed at different altitudes | Uniform correction over ≈ 1–2 arcmin fields (e.g., VLT/ERIS, Gemini/GSAOI) |
| **Ground‑Layer AO (GLAO)** | Few LGS (2‑4) to sense low‑altitude turbulence only | Improved seeing over several arcminutes (e.g., Subaru/SCExAO GLAO) |
| **Extreme AO (ExAO)** | Na LGS for high‑order modes + very bright NGS for tip‑tilt, sometimes “laser‑assisted” | Direct imaging of exoplanets (e.g., VLT/SPHERE, Subaru/SCExAO) |

---

### 7. Performance Metrics  

| Metric | Typical value (Na LGS) | Notes |
|--------|------------------------|-------|
| **Photon return** | 10⁴‑10⁵ ph s⁻¹ m⁻² per W of laser power (at 90 km) | Depends on sodium column density (≈ 2–4 × 10¹³ atoms m⁻²) |
| **Strehl ratio (K‑band, 2 µm)** | 0.3‑0.6 for 8‑m class telescopes with a bright NGS tip‑tilt | Improves with larger apertures and higher laser power |
| **Cone effect (focus anisoplanatism)** | ~10‑20 % loss for 8‑m telescopes; becomes severe (> 50 %) for > 30 m apertures | Mitigated by multiple LGS (tomography) or by launching the laser from the telescope’s primary (central launch). |
| **Sky coverage** | 70‑90 % at high galactic latitudes (thanks to relaxed tip‑tilt magnitude) | Much higher than ~5‑10 % for pure NGS AO. |

---

### 8. Practical Implementation – Step‑by‑Step Flowchart  

```
1. Point telescope at science target.
2. Fire laser (Na 589 nm or Rayleigh 355 nm) from launch telescope.
3. Laser propagates → back‑scatter/fluorescence at altitude.
4. Return photons collected by main telescope optics.
5. Beam split: а
   ├─ Science camera (IR/visible) → science data.
   └─ Wavefront sensor (Shack‑Hartmann) → centroid frames @ 1‑2 kHz.
6. Real‑time computer:
   a. Compute slopes → reconstruct phase.
   b. Generate DM command (including modal gains, calibrations).
   c. Send command to deformable mirror (voice‑coil or MEMS actuators).
7. Parallel tip‑tilt sensor (NGS) measures overall image motion → sends low‑order correction to a fast tip‑tilt mirror.
8. Loop repeats every ~1 ms.
```

---
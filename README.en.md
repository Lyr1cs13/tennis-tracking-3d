# 3D Tennis Tracking with Stereo Cameras

[中文](README.md) · [System](#system) · [Models](#models) · [Stereo geometry](#stereo-geometry) · [Usage and rights](RIGHTS.md)

A cross-court return clears the net and lands between the service line and the baseline. The side view shows the rebound. The overhead view shows where the ball landed relative to the singles sideline. Two cameras record the same shot so both views can be reconstructed in court coordinates.

![A cross-court return and its first bounce in plan view.](assets/rally.svg)

**Figure 1. One bounce, two views.** Yellow traces the flight, and the dashed line traces its ground projection. The ring falls inside the inner sideline. All illustrations on this page are synthetic.

| Project | Data | Output |
| --- | --- | --- |
| [2D tracking](https://github.com/Lyr1cs13/tennis-tracking-2d) | Public tennis datasets | Single-view ball positions, court lines and stroke intervals |
| **3D tracking** | In-house stereo recordings | A court-space trajectory and the first bounce after the net crossing |

This page describes the system, models and geometry. Access to the complete project is restricted. Source code, weights, implementation details, recordings and calibration remain private.

## System

<picture>
  <source media="(max-width: 640px)" srcset="assets/system-mobile.svg">
  <img src="assets/system.svg" width="100%" alt="Two camera timelines feed a calibrated reconstruction and first-bounce analysis.">
</picture>

**Figure 2. From video to replay.** The ticks in panel a mark exposures on separate timelines. In panel b, the detector supplies image coordinates and calibration supplies scale and orientation.

A fast ball moves between exposures. Pairing frames by index alone can mistake motion for disparity. The reconstruction uses each camera’s exposure time when projecting the trajectory back into the images.

On RK3588 the NPU runs temporal detection. The CPU consumes results in frame order, associates candidates and evaluates the flight and bounce. Desktop replay lets an engineer compare the reconstructed path with both image sequences.

## Models

<picture>
  <source media="(max-width: 640px)" srcset="assets/models-mobile.svg">
  <img src="assets/models.svg" width="100%" alt="A temporal CNN proposes ball locations. Shared encoders exchange features before each view estimates its own centre offset.">
</picture>

**Figure 3. Detection and stereo refinement.** Bright regions mark likely ball positions. Crossed arrows show the exchange of local features between views.

**Detection.** A distant ball and a patch of white paint can look alike in a single frame. A convolutional network uses appearance and changes over time to score image locations. The score map can retain several peaks.

**Association.** The strongest peaks in the two views may belong to different objects. Camera geometry and temporal continuity help identify compatible candidates. Only matched crops reach the second network.

**Refinement.** Motion blur stretches the apparent ball along its path. A shared encoder processes each crop. Each offset head combines both views to adjust its own horizontal and vertical coordinates.

## Stereo geometry

<picture>
  <source media="(max-width: 640px)" srcset="assets/geometry-mobile.svg">
  <img src="assets/geometry.svg" width="100%" alt="Two simultaneous rays meet at the ball. A side view shows the first bounce after the net crossing.">
</picture>

**Figure 4. From image points to contact.** Panel a assumes simultaneous observations. Panel b follows the ball across the net to its first contact with the court.

### Depth

For a synchronized, rectified stereo pair with focal length $f$ in pixels, baseline $B$ and horizontal disparity $d$ in pixels, the ideal depth is

$$Z = \frac{fB}{d}$$

A given pixel error has a larger effect on depth at long range. Refinement improves image localization. Measuring height above the court also requires a transform from camera space to court coordinates.

### First bounce

Perspective can produce a low point in an image without a bounce. The system compares a continuous flight with a path that changes direction after contact. Each path is projected into both cameras at their respective exposure times and checked against observations before and after the proposed contact.

Replay selects the first supported rebound after the crossing and separates later bounces. Its ground position gives the line call in Figure 1. Occlusion, camera movement and missing frames near contact can all weaken the evidence.

## Data and evaluation

The in-house dataset keeps entire recordings together when assigning training, validation and held-out splits. Each pair of videos has its own timing and calibration records. Weak training labels and replay outputs serve different purposes. Measuring line-call accuracy requires independent contact annotations.

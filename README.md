# Glare-free high beam from thermal imaging

A thermal camera finds pedestrians and cars at night, and a matrix LED headlight switches off only the LEDs that would shine into their eyes, keeping the rest of the road at full high beam.

On the unseen Teledyne FLIR ADAS v2 thermal test videos, the system keeps **97.0%** of pedestrians' heads and **96.2%** of cars out of the beam while keeping **92.9%** of high-beam light on the road. The same system driven by a normal (visible-light) camera protects only 84.7% of heads and 77.4% of cars, and in the three night sequences it protected **no pedestrian at all**, while the thermal version protected every one.

![The same night moment from both cameras](figures/night_pair.png)

*The same night moment from both cameras, each driving its own beam. Red: LEDs switched off. Yellow: LEDs boosted. Green: detections. The normal-camera model misses the pedestrian under the street light; the thermal model finds the pedestrian and a car.*

## How it works

1. **Detect.** A YOLOv8n model finds people and cars in each thermal frame.
2. **Map to the headlight.** The headlight is simulated as a grid of 256 × 96 LEDs. The top quarter of each person's box (the head) and every car are switched off; the rest of each person's body is boosted so the driver sees them.
3. **Add a safety margin.** Each dark zone is enlarged by 15% of the object's own size, so small errors in the detected box don't let light reach someone's eyes.
4. **Hold.** A dark zone stays dark for 5 frames (1/6 s) after the last detection, so a one-frame miss can't flash light into someone's eyes.

## Results

**Test videos (8 sequences, 3,749 frames), threshold 0.1, 5-frame hold**

| Camera | Heads protected | Vehicles protected | Light kept | Flashes per second |
| --- | --- | --- | --- | --- |
| Thermal | **97.0%** | **96.2%** | 92.9% | **56.0** |
| Normal camera | 84.7% | 77.4% | 93.2% | 98.7 |

**Night vs day (same settings)**

| Period | Camera | Heads protected | Vehicles protected |
| --- | --- | --- | --- |
| Night (3 videos) | Thermal | **100.0%** | **92.6%** |
| Night (3 videos) | Normal camera | 0.0% | 9.0% |
| Day (5 videos) | Thermal | **96.9%** | **96.3%** |
| Day (5 videos) | Normal camera | 89.0% | 79.6% |

**Compared with a plain low beam** on the 1,144 official validation images, the thermal headlight protects 93.4% of heads (low beam: 68.7%) and 95.2% of cars (low beam: 45.9%) while keeping 90.6% of the light (low beam: 50%).

![Effect of the temporal hold](figures/video_hold_chart.png)

All numbers are in [`results/`](results/). The full write-up is in [`paper/`](paper/).

## Notebooks

All notebooks run on Kaggle with a free T4 GPU. Run them in order; each one's header explains its setup (GPU, internet, which earlier notebook to attach as input).

| # | Notebook | What it does |
| --- | --- | --- |
| 01 | [`01_train_detector_roboflow.ipynb`](notebooks/01_train_detector_roboflow.ipynb) | First thermal detector, trained on a Roboflow copy of the FLIR images |
| 02 | [`02_beam_simulation_led_margin_threshold.ipynb`](notebooks/02_beam_simulation_led_margin_threshold.ipynb) | Beam simulation; effect of LED count, safety margin and confidence threshold |
| 03 | [`03_evaluate_flir_v2_images_and_video.ipynb`](notebooks/03_evaluate_flir_v2_images_and_video.ipynb) | Official FLIR v2 images and test videos; flicker and temporal hold |
| 04 | [`04_retrain_detector_flir_v2.ipynb`](notebooks/04_retrain_detector_flir_v2.ipynb) | Fine-tunes the thermal detector on FLIR v2 training images (final model) |
| 05 | [`05_thermal_vs_normal_camera.ipynb`](notebooks/05_thermal_vs_normal_camera.ipynb) | Trains the same detector on the normal-camera images and compares |
| 06 | [`06_night_vs_day_and_figures.ipynb`](notebooks/06_night_vs_day_and_figures.ipynb) | Night vs day split and the figures |

For the final results, run 04, then 03, 05 and 06 with the notebook 04 model attached.

## Data

This project uses the [Teledyne FLIR Free ADAS Thermal Dataset v2](https://adas-dataset-v2.flirconservator.com/). The notebooks download it directly on Kaggle. It is not included here, and it is licensed by Teledyne FLIR for non-commercial use only; by downloading it you accept [FLIR's terms](https://www.flir.com/oem/adas/adas-dataset-agree/). Notebooks 01 and 02 use a public [Roboflow copy](https://universe.roboflow.com/alex-r0xyo/flir-data-set-edkdd) (CC BY 4.0) and need a free Roboflow API key, added as a Kaggle secret named `ROBOFLOW_API_KEY`.

## Limitations

- Simulation only: no physical headlight was tested.
- The camera and headlight are assumed to see the same view.
- Glare is measured by whether any light reaches a head or car, not in lux.
- Only pedestrians and cars; data mainly from US roads.
- The night result comes from three video sequences.

## Author

M Prasanna, B.E. Artificial Intelligence and Data Science, RNS Institute of Technology, Bengaluru.

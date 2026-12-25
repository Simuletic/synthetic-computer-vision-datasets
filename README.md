# Synthetic computer vision datasets

Explore Simuletic samples for CCTV, driver monitoring, retail, wildfire and aerial imagery. Select a dataset name for its specifications and commercial options. Samples are synthetic. Test real deployments on independent cameras.

**Non-commercial use.** The 13 samples in this release use [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Credit Simuletic, identify changes and share adaptations under the applicable ShareAlike terms. [Request a commercial licence](https://simuletic.com/contact) or email contact@simuletic.com.

## Download one sample at a time

Choose a ZIP below. The [release files](https://github.com/Simuletic/synthetic-computer-vision-datasets/releases/tag/v2026.12) include 13 independent archives. Each one keeps the original Kaggle file paths and adds a README and licence. The automatic GitHub source archives contain the catalogue and checksums only.

| Simuletic dataset | Contents | Download ZIP |
| --- | --- | --- |
| [Fight and aggressive poses](https://simuletic.com/datasets/cctv-aggressive-pose-detection-dataset) | 103 JPEGs with person boxes and 17 keypoints | [21.2 MB](https://github.com/Simuletic/synthetic-computer-vision-datasets/releases/download/v2026.12/fight-pose.zip) |
| [Driver drowsiness](https://simuletic.com/datasets/driver-drowsiness-detection-dataset) | 168 JPEGs, 6 JSON files and 6 annotated videos | [8.6 MB](https://github.com/Simuletic/synthetic-computer-vision-datasets/releases/download/v2026.12/driver-drowsiness.zip) |
| [Retail shoplifting](https://simuletic.com/datasets/cctv-shoplifting-detection-dataset) | 8 source clips, 456 labelled frames and 8 caption files | [505.1 MB](https://github.com/Simuletic/synthetic-computer-vision-datasets/releases/download/v2026.12/retail-shoplifting.zip) |
| [CCTV smoke and fire](https://simuletic.com/datasets/cctv-smoke-fire-emergency-detection-dataset) | 239 image and label pairs plus a preview | [339.0 MB](https://github.com/Simuletic/synthetic-computer-vision-datasets/releases/download/v2026.12/cctv-smoke-fire.zip) |
| [Distant wildfire smoke](https://simuletic.com/datasets/long-distance-wildfire-smoke-detection-dataset) | 239 images with YOLO boxes and captions | [430.4 MB](https://github.com/Simuletic/synthetic-computer-vision-datasets/releases/download/v2026.12/wildfire-smoke.zip) |
| [ATM robbery](https://simuletic.com/datasets/cctv-atm-robbery-detection-dataset) | 237 labelled scenes plus previews | [269.8 MB](https://github.com/Simuletic/synthetic-computer-vision-datasets/releases/download/v2026.12/atm-robbery.zip) |
| [Pedestrian attributes](https://simuletic.com/datasets/pedestrian-attribute-recognition-dataset) | 999 images with JSONL records | [1.27 GB](https://github.com/Simuletic/synthetic-computer-vision-datasets/releases/download/v2026.12/pedestrian-attributes.zip) |
| [Vision-language grounding](https://simuletic.com/vlm) | 146 images with 412 question and answer pairs | [222.6 MB](https://github.com/Simuletic/synthetic-computer-vision-datasets/releases/download/v2026.12/visual-grounding.zip) |
| [Rifles vs umbrellas](https://simuletic.com/datasets/cctv-weapon-detection-rifles-vs-umbrellas) | 120 labelled images plus previews | [19.3 MB](https://github.com/Simuletic/synthetic-computer-vision-datasets/releases/download/v2026.12/rifles-umbrellas.zip) |
| [Handgun vs bag of chips](https://simuletic.com/datasets/weapon-detection-handgun-vs-chips) | 110 images with YOLO labels | [169.3 MB](https://github.com/Simuletic/synthetic-computer-vision-datasets/releases/download/v2026.12/handgun-chips.zip) |
| [Airport drone safety](https://simuletic.com/datasets/airport-drone-threat-safety-dataset) | 111 labelled images plus a preview | [143.4 MB](https://github.com/Simuletic/synthetic-computer-vision-datasets/releases/download/v2026.12/airport-drone.zip) |
| [Drone swarms](https://simuletic.com/datasets/military-drone-swarm-saturation-attack-dataset) | 117 labelled images plus a preview | [152.4 MB](https://github.com/Simuletic/synthetic-computer-vision-datasets/releases/download/v2026.12/drone-swarms.zip) |
| [Aerial tank detection](https://simuletic.com/datasets/uav-aerial-battle-tank-detection-dataset) | 164 aerial images with YOLO labels | [171.6 MB](https://github.com/Simuletic/synthetic-computer-vision-datasets/releases/download/v2026.12/aerial-tanks.zip) |

### Verify a download

[Download SHA256SUMS](./SHA256SUMS) into the same folder as your ZIP. On Linux, run `sha256sum --ignore-missing -c SHA256SUMS`. On macOS, use `shasum -a 256 driver-drowsiness.zip` and compare the result with the matching line.

The [machine-readable catalogue](./catalogue.csv) lists every download, source version, file count, original archive hash and packaged archive hash.

## Five more samples on GitHub

These existing repositories provide separate samples under CC BY-NC 4.0. Their image counts and label formats can differ from other platforms. Check each repository before comparing results.

| Simuletic dataset | GitHub download page |
| --- | --- |
| [CCTV falls and incidents](https://simuletic.com/datasets/cctv-fall-incident-detection-dataset) | [60 images with YOLO and COCO labels](https://github.com/Simuletic/cctv-fall-detection-dataset) |
| [PPE compliance](https://simuletic.com/datasets/cctv-ppe-compliance-detection-dataset) | [200 images with YOLO and COCO labels](https://github.com/Simuletic/cctv-ppe-compliance-detection-dataset) |
| [Unattended luggage](https://simuletic.com/datasets/airport-cctv-unattended-luggage-dataset) | [200 images with YOLO and COCO labels](https://github.com/Simuletic/airport-cctv-unattended-luggage-dataset) |
| [CCTV weapon detection](https://simuletic.com/datasets/cctv-weapon-detection-dataset) | [60 images with YOLO and COCO labels](https://github.com/Simuletic/cctv-weapon-dataset) |
| [Knife detection](https://simuletic.com/datasets/cctv-knife-detection-dataset) | [60 images with YOLO and COCO labels](https://github.com/Simuletic/cctv-knife-detection-dataset) |

## Working with these samples

Keep frames from the same scene, video or camera in a single split. Check the original class map and keep annotated previews out of evaluation. Multiple downloads of a sample can contain the same scenes. Use the [video split checker](https://simuletic.com/tools/video-dataset-split-checker) to review a split.

[Browse the data catalogue](https://simuletic.com/datasets) · [See the CCTV models](https://simuletic.com/models) · [Ask about a commercial licence](https://simuletic.com/contact)

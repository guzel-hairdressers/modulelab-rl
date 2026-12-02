# Module Lab v0.9.0

**Reinforcement learning for modular building generation in urban context.**

Module Lab explores how a learned policy can assemble polygonal rooms and vertically aligned circulation cores inside a site boundary. A Python geometry engine checks candidate placements, a PyTorch actor-critic selects actions, and a browser interface shows the resulting massing, floor plans, and training telemetry. See the [**Module Lab project page**](https://guzel-hairdressers.github.io/module-lab/) for interactive diagrams and media studies.

![Module Lab interface with urban context, generated massing, floor plans, and reward history](docs/media/interface.jpg)

This showcase repository publishes recordings, site massing examples, and system diagnostics from the **v0.9.0 release**. It is a research prototype for layout and massing exploration; its geometric checks and reward proxies do not constitute structural, egress-code, or environmental certification.

## Demo

[![Animated recording of the Module Lab interface](docs/media/module-lab-demo.gif)](docs/media/module-lab-demo.mp4)

**[Watch or download the full MP4 demo](docs/media/module-lab-demo.mp4)** · approximately 10 seconds. The preview and video come from the existing presentation recording.

## Showcase

| Urban massing | Alternative layout | Another site configuration |
| --- | --- | --- |
| ![Generated building within its surrounding urban blocks](docs/media/showcase-01.jpg) | ![Second generated massing in urban context](docs/media/showcase-02.jpg) | ![Third generated massing in urban context](docs/media/showcase-03.jpg) |

| Original generation | AI-edited material study |
| --- | --- |
| ![Unedited output from the generator](docs/media/generation-raw.jpg) | ![AI-edited visualization of materials applied to the generated massing](docs/media/generation-material-study.jpg) |

The material study is a presentation visualization. The live generator produces the polygonal geometry shown in the original generation and interface screenshots.

## Capabilities

- **Urban sites:** loads parcel boundaries, surrounding building footprints/heights, and road geometry across real OpenStreetMap neighborhoods.
- **Learned geometry and placement:** samples triangular and quadrilateral modules and scores feasible placement candidates with relational attention.
- **Multi-floor core transactions:** places aligned multi-story circulation cores jointly across floors before growing room layouts outward.
- **Reusable layouts:** extracts adjacency graphs and merges repeated neighboring modules using a BPE-inspired vocabulary procedure.
- **Interactive inspection:** compares a 3D Three.js urban context view with 2D floor plans, reward curves, and training telemetry.

## Technical architecture

![Module Lab relational RL pipeline and native C11 geometry engine](docs/media/method-architecture.png)

## Diagnostics

![Diagnostics showing reward components, episode history, runtime health, and module vocabulary](docs/media/diagnostics.jpg)

## Acknowledgements

This prototype is inspired by [**lab-eds**](https://lab-eds.org/) ([Daniel Koehler](https://lab-eds.org/people) and [Rasa Navasaityte](https://lab-eds.org/people)), especially [*Maison Partino*](https://lab-eds.org/work/maison-partino) on reinforcement-learning assembly of prefabricated building parts and [*Daylight as Form*](https://lab-eds.org/work/daylight-as-form) on urban daylight typologies. Urban parcel geometry is derived from [OpenStreetMap contributors](https://www.openstreetmap.org/copyright).

| [*Maison Partino*](https://lab-eds.org/work/maison-partino) (2019) · Rasa Navasaityte / lab-eds, Prague Biennale | [*Daylight as Form*](https://lab-eds.org/work/daylight-as-form) (2026) · Daniel Koehler / lab-eds, UT Austin |
|---|---|
| ![Maison Partino reinforcement-learning part assembly study by lab-eds](docs/media/ack-labeds-partino.webp) | ![Daylight as Form architectural section study by lab-eds](docs/media/ack-labeds-daylight.webp) |

*Precedent images &copy; lab-eds, reproduced with attribution.*

---

> **Research Showcase Repository:** Application source code, geometry kernels, frontend code, training scripts, and benchmarks are kept private during ongoing thesis and publication review.

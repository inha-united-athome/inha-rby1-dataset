<div align="center">
  <img src="https://github.com/inha-united-athome/.github/raw/main/profile/inha_logo.png" width="110" /><br/>
  <h1>📁 inha-rby1-dataset</h1>
  <span><b>Inha-United real-world RB-Y1 humanoid demonstration dataset for diverse manipulation tasks.</span><br/><br/>
  <a href="https://inha-united-athome.github.io/Home/">
    <img src="https://img.shields.io/badge/Website-INHA--UNITED-black.svg" alt="Website">
  </a>
  <a href="https://www.youtube.com/@Inha-United_Home">
    <img src="https://img.shields.io/badge/YouTube-INHA--UNITED-red.svg?logo=youtube&logoColor=white" alt="YouTube">
  </a>
  <a href="https://inha-united-athome.github.io/inha-rby1-dataset/">
    <img src="https://img.shields.io/badge/Docs-v0.1-blue.svg" alt="Documentation">
  </a>
</div>

<p align="center">
  <img src="assets/thumbnail.png" width="100%" style="display:block; margin:0 auto;"/>
</p>

## Dataset Overview
The **INHA-RBY1 Dataset** is a real-world humanoid manipulation dataset collected with the Rainbow Robotics RB-Y1 platform, covering a diverse set of manipulation tasks.

<p align="center">
  <img src="assets/pick_basket.gif" width="45%" />
  <img src="assets/pick_banana.gif" width="45%" />
</p>
<p align="center">
  <img src="assets/pour_sprite.gif" width="45%" />
  <img src="assets/open_washer.gif" width="45%" />
</p>

## File Structure
```
    rby1-datasets
        └── rby1_YYYYMMDD_HHMMS/
            ├── data/               # Parquet data
            ├── videos/             # Video files
            ├── frames/             # Cached keyframes
            ├── annotations/        # Human-labeled data
            └── meta/               # Metadata   
```

## What's in This Repository
| Folder | Contents |
| --- | --- |
| `object/` | Household object taxonomy for RoboCup@Home (objects from the 2023–2025 competitions, rulebook-required objects, YCB IDs, mappings to 14 public datasets) |
| `navigation/` | ROS 2 topic layout of the RB-Y1 navigation recordings (head RGB-D, 2D/3D LiDAR, IMU, TF, Nav2 costmaps and plans) |
| `docs/` | Source of the documentation page (MkDocs) |
| `assets/` | Example episodes shown above |

## Usage
Load the object taxonomy, e.g. to build the label list for a detector:

```python
import yaml

with open("object/taxonomy.yaml", encoding="utf-8") as f:
    taxonomy = yaml.safe_load(f)

drinks = [o["name"] for o in taxonomy["objects"] if o["category"] == "drinks"]
print(len(taxonomy["objects"]), "objects;", "drinks:", drinks)
```

Each file in `object/categories/` lists the objects that appeared in that category at RoboCup@Home 2023–2025.

## Documentation
For more details on the data collection process and the dataset structure, please visit our documentation page.

<p align="center">
  <a href="https://inha-united-athome.github.io/inha-rby1-dataset/">
    <strong style="font-size: 1.6em;">👉 INHA-RBY1-Dataset Documentation Page</strong>
  </a>
</p>

## License
Copyright &copy; 2026 Inha-United. Released under [CC BY 4.0](LICENSE).
Public datasets referenced in `object/sources/` keep their own licenses.

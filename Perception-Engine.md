# Perception Engine (`perception-engine/`, C++)

*Part of the Aether Kernel Wiki — authored by **Ciprian Ștefan Pleșca**.*

The Perception Engine turns raw sensor streams into a shared, semantic **Scene Graph**: sensor fusion → SLAM & mapping → semantic segmentation → scene graph.

## Pipeline

```mermaid
graph LR
    S["Sensors\n(camera, LiDAR, IMU, ...)"] --> P[Preprocessing]
    P --> SF["Sensor Fusion\n(EKF interface)"]
    SF --> SLAM["SLAM & Mapping\n(pose graph)"]
    SLAM --> SEG["Semantic Segmentation\n(object detection / labeling)"]
    SEG --> SG["Scene Graph\nspace → frame → object → parts"]
    SG --> OUT["Shared with Sync Engine\n(semantic data only, never raw frames)"]

    style S fill:#334155,color:#fff
    style SG fill:#4f46e5,color:#fff
    style OUT fill:#065f46,color:#fff
```

## Modules

| File | Responsibility |
|---|---|
| `include/aether_perception/scene_graph.hpp` + `src/scene_graph.cpp` | Hierarchical scene graph with stable UUIDs |
| `include/aether_perception/sensor_fusion.hpp` + `src/sensor_fusion.cpp` | Multi-sensor fusion scaffold (Extended Kalman Filter interface) |
| `include/aether_perception/slam.hpp` + `src/slam.cpp` | SLAM interface (pose graph, mapping) |
| `include/aether_perception/semantic_segmentation.hpp` + `src/semantic_segmentation.cpp` | Object detection / labeling interface |
| `src/main.cpp` | Minimal demo wiring the pipeline together with synthetic data |

## Scene graph shape

```mermaid
graph TD
    Space["Space\n(top-level coordinate frame)"]
    Space --> FrameA["Frame\n(e.g. \"living room\")"]
    FrameA --> ObjA["Object: chair\n(UUID, pose, tags)"]
    FrameA --> ObjB["Object: table\n(UUID, pose, tags)"]
    ObjB --> PartA["Part: table leg\n(UUID, relative pose)"]
    ObjB --> PartB["Part: table top\n(UUID, relative pose)"]
```

## Sensor fusion interface

```mermaid
classDiagram
    class SensorSample {
        +SensorType type
        +Timestamp t
        +Payload data
    }
    class FusionBackend {
        <<interface>>
        +fuse(SensorSample) Pose
    }
    class NaiveLatestSampleFusion {
        +fuse(SensorSample) Pose
    }
    class EkfFusion["EKF Fusion (production target)"] {
        +fuse(SensorSample) Pose
    }
    FusionBackend <|.. NaiveLatestSampleFusion : current stub
    FusionBackend <|.. EkfFusion : Stage 1 target
```

## Current implementation status

| Component | Status |
|---|---|
| Scene Graph data structure | ✅ implemented, tested |
| Sensor fusion | 🧪 stub (`NaiveLatestSampleFusion`) — real EKF is Stage 1 |
| SLAM | 🧪 stub (`CentroidSlamStub`) — real ORB-SLAM3 backend is Stage 1 |
| Semantic segmentation | 🧪 stub interface — real YOLOv8 backend is Stage 1 |
| Adversarial-input rejection | ❌ not implemented — flagged as threat **T3** in the [Threat Model](Threat-Model) |

## Production dependencies (not vendored)

NVIDIA Isaac ROS, OpenCV, PCL, DeepStream for real sensor fusion/SLAM; YOLOv8 / Mask2Former / CLIP for segmentation; USD / glTF for scene serialization. The scaffold defines clean interfaces so these libraries can be dropped in without changing the public API.

## Build & test

```bash
cd perception-engine
cmake -B build
cmake --build build
ctest --test-dir build
```

---

*Perception Engine design by **Ciprian Ștefan Pleșca**. See [Architecture Overview](Architecture-Overview) · [Roadmap](Roadmap) Stage 1.*

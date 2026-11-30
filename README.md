<h1 align="center">Muhammet Emin Ayhan </h1>

<p align="center">
  <b>AI &amp; Robotics Engineer</b>
</p>

<p align="center">
  ROS 2 navigation and multi-robot planning, robot learning, computer vision,<br/>
  citation-verified RAG — and the data platforms underneath.
</p>

<p align="center">
  <a href="https://mteminayhan.com">
    <img src="https://img.shields.io/badge/mteminayhan.com-0B0B0B?style=flat-square&logo=astro&logoColor=white" alt="Website"/>
  </a>
  <a href="https://www.linkedin.com/in/mteminayhan">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <a href="mailto:mteminayhan@gmail.com">
    <img src="https://img.shields.io/badge/Gmail-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Gmail"/>
  </a>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/muhammeteminayhan/autonomous-robot-brain/main/docs/images/demo.gif" width="620" alt="A differential-drive robot mapping an unknown world and driving to a goal through its own map"/>
</p>

<p align="center">
  <sub>A robot that starts with no map: the LiDAR sweeps the unknown away, A* replans as the grid<br/>
  changes under it, and the EKF tracks where it thinks it is — 36.7 s to goal, 0.30 m from the mark.<br/>
  From <a href="https://github.com/muhammeteminayhan/autonomous-robot-brain">autonomous-robot-brain</a>.</sub>
</p>

---

## 👋 About

I build **robots that have to keep working when things go wrong**, and the AI systems around
them. Most of what I do sits between estimation and decision: fusing noisy sensors into a
pose worth trusting, planning a route through a map the robot built itself, deciding which
of several robots takes the next job — then measuring what happens when the sensors degrade,
the obstacle moves, or the data is simply missing.

The habit that runs through all of it is **refusing to claim what I have not measured**.
These projects report the experiment that failed next to the one that worked, mark features
that did not earn their place, and withhold an answer rather than show an unverified one.
Benchmark tables stay empty until the benchmark has actually been run.

- 🤖 **Robotics** — ROS 2 Jazzy · Gazebo · EKF &amp; sensor fusion · SLAM · A*/DWA · MAPF · C++17/Eigen
- 🧠 **AI / ML** — PyTorch · vision-language-action models · object detection &amp; tracking · RAG
- 🗄 **Data platforms** — Airflow · dbt · Kafka · Spark · Iceberg · ClickHouse
- 🌐 Full case studies at **[mteminayhan.com](https://mteminayhan.com)**

## 🤖 Robotics &amp; AI

| Project | What it does | Measured result | Stack |
| --- | --- | --- | --- |
| [**Autonomous Robot Brain**](https://github.com/muhammeteminayhan/autonomous-robot-brain) | A miniature autonomous-vehicle stack: a differential-drive robot estimates its pose from noisy IMU, encoders and LiDAR, maps an unknown world, and plans through its own map — while its sensors are deliberately degraded | **−68% position / −61% heading RMSE** vs wheel odometry · 520 tests · 78 runs across 5 experiments locate the failure boundaries | `ROS 2 Jazzy` · `C++17` · `Gazebo` |
| [**Multi-Agent Warehouse Robotics**](https://github.com/muhammeteminayhan/multi-agent-warehouse-robotics) | A robot fleet sharing a stream of pickup→dropoff orders: optimal task allocation, multi-agent path finding, deadlock-free routing and battery-aware scheduling | 629 tests in 32 s · ROS-free deterministic core enforced by an AST test · *Phase 9 of 12* | `ROS 2` · `C++17/Eigen` · `Gazebo Harmonic` |
| [**Aerial AI — Detection &amp; Visual Odometry**](https://github.com/muhammeteminayhan/teknofest-2026-havacilikta-yapay-zeka) | Three tasks in one live UAV video session: object detection, GPS-free position estimation and zero-shot image matching — answering a competition server in seconds, on one GPU | **16th of 35 teams**, TEKNOFEST 2026 final · ships the measurement log of what was *rejected*, not just what shipped | `DINOv3 + YOLO` · `BoT-SORT` · `RAFT` |
| [**Teaching Cost Curve**](https://github.com/muhammeteminayhan/teaching-cost-curve) | What does it cost to teach a robot cell a new part? Measures the demonstration-count vs success-rate curve for a vision-language-action model on a single 8 GB GPU | **66.7% success from 5 demonstrations** (300 eval episodes per point) — and the catch: it erases the old line, 38% → 0% | `SmolVLA` · `LoRA / PEFT` · `LIBERO` |
| [**GPS-Denied UAV Localization**](https://github.com/muhammeteminayhan/gps-denied-uav-localization) | Neural dead reckoning — a fixed-wing UAV's position from onboard sensors alone once GPS is gone | **44.4 m mean error after 4.5 min without GPS** (vs 328.8 m baseline) | `PyTorch` · `LSTM` · `Sensor fusion` |
| [**Financial Rights Assistant**](https://github.com/muhammeteminayhan/turkish-banking-rights-rag) | Citation-verified RAG over Turkish banking and consumer law — every citation is checked against the source text, and an answer that fails the check is withheld rather than shown | **R@10 = 0.97** on 64 approved golden questions · runs locally, no API cost | `Qwen3 8B` · `pgvector` · `BM25 + rerank` |

## 🗄 Data Platforms

The infrastructure the models sit on — held to the same standard: every figure measured, raw output committed.

| Project | What it does | Scale &amp; verification |
| --- | --- | --- |
| [**E-Commerce Data Warehouse**](https://github.com/muhammeteminayhan/ecommerce-end-to-end-data-warehouse) | Batch ELT from nine CSV files to a tested Kimball star schema and four BI dashboards, reproducible with one command | 1,550,922 source records · 227 dbt + 129 pytest tests · `Airflow` `dbt` `MinIO` `Metabase` |
| [**Real-Time CDC Streaming**](https://github.com/muhammeteminayhan/real-time-streaming-cdc-platform) | Change data capture read straight out of the PostgreSQL write-ahead log — the application never publishes an event | `Debezium` `Kafka` `Spark Structured Streaming` `ClickHouse` `Grafana` |
| [**NYC Taxi Lakehouse**](https://github.com/muhammeteminayhan/nyc-taxi-lakehouse-platform) | Iceberg tables on object storage with git-like catalog branching, written by Spark and queried by both Spark and Trino | 41.2M trips · benchmarks committed under `reports/` · `Iceberg` `Nessie` `Trino` |
| [**Data Quality &amp; Observability**](https://github.com/muhammeteminayhan/data-quality-observability-platform) | A quality control plane that genuinely blocks a dbt build: data contracts, anomaly detection, incident lifecycle, lineage | 65 rules · 186 tests · 25 fault scenarios across 9 families · `Great Expectations` `OpenLineage` |

**Also worth a look:**
[hatkalkani](https://github.com/muhammeteminayhan/hatkalkani) — wildfire risk scoring for power lines at 100 m resolution, with an honest backtest (COP31 Creathon) ·
[kalman-filter-tutorial](https://github.com/muhammeteminayhan/kalman-filter-tutorial) — from-scratch KF &amp; EKF with 7 worked examples ·
[bidatalar](https://github.com/muhammeteminayhan/bidatalar-5g-akilli-yol-guvenligi) — roadside driver-behaviour analytics, precision 1.00 ·
[MACHINOVA](https://github.com/muhammeteminayhan/MACHINOVA-CFRP-Ra-Prediction) — CFRP surface-roughness prediction, CV R² 0.978 ·
[image-processing-gui](https://github.com/muhammeteminayhan/image-processing-gui) — 16 classic CV algorithms in raw NumPy ·
[saglikta-yapay-zeka](https://github.com/muhammeteminayhan/saglikta-yapay-zeka) — variant pathogenicity classification

## 🛠 Tech Stack

**Robotics**

![ROS 2](https://img.shields.io/badge/ROS_2_Jazzy-22314E?style=flat-square&logo=ros&logoColor=white)
![Gazebo](https://img.shields.io/badge/Gazebo_Harmonic-FF6600?style=flat-square&logoColor=white)
![C++17](https://img.shields.io/badge/C%2B%2B17-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Eigen](https://img.shields.io/badge/Eigen-2A5699?style=flat-square&logoColor=white)
![Nav2 SLAM](https://img.shields.io/badge/Nav2_%7C_SLAM-22314E?style=flat-square&logoColor=white)

**AI / ML**

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Ultralytics YOLO](https://img.shields.io/badge/Ultralytics_YOLO-00B3B3?style=flat-square&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![LeRobot SmolVLA](https://img.shields.io/badge/LeRobot_%7C_SmolVLA-FFD21E?style=flat-square&logoColor=black)
![PEFT LoRA](https://img.shields.io/badge/PEFT_%2F_LoRA-FF9D00?style=flat-square&logoColor=black)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)

**Data &amp; Platform**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Airflow](https://img.shields.io/badge/Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white)
![dbt](https://img.shields.io/badge/dbt-FF694B?style=flat-square&logo=dbt&logoColor=white)
![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![Spark](https://img.shields.io/badge/Spark-E25A1C?style=flat-square&logo=apachespark&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

<sub><b>Also comfortable with</b> — full-stack and mobile work from earlier projects: Java / Spring Boot · Flutter · SwiftUI · C# / .NET · Firebase.
See <a href="https://github.com/muhammeteminayhan/hatma">hatma</a>,
<a href="https://github.com/muhammeteminayhan/skillswap">skillswap</a>,
<a href="https://github.com/muhammeteminayhan/java-spring-samples">java-spring-samples</a>,
<a href="https://github.com/muhammeteminayhan/flutter-apps">flutter-apps</a>,
<a href="https://github.com/muhammeteminayhan/swiftui-playground">swiftui-playground</a>.</sub>

---

<p align="center"><i>Open to AI &amp; Robotics engineering roles — full case studies at <a href="https://mteminayhan.com">mteminayhan.com</a></i></p>

# Hi, I'm Om Talape

Final-year Computer Engineering student at the International Institute of Information Technology (I²IT), Pune.

I build software that bridges web platforms, machine learning, and real-world hardware—spanning full-stack applications, computer vision pipelines, autonomous robotics, and GNSS/RTK positioning systems.

## Open Source

- **[MONAI](https://github.com/Project-MONAI/MONAI)** (PyTorch framework for healthcare imaging): found and reported three bugs in `blend_images` and submitted a fix with tests ([PR #9456](https://github.com/Project-MONAI/MONAI/pull/9456), under review).

## Robotics, GNSS & Embedded Systems

### Autonomous Robotics Platform
Industrial robotics platform focused on automating construction and site operations.
- Contributing to a centralized robot management and control platform (*React, Next.js, NestJS, FastAPI, MongoDB*).
- Integrating MQTT messaging between robots and backend services, with InfluxDB for telemetry and operational data.
- Working on mission planning, waypoint management, fleet monitoring, computer vision models, and hardware field testing.

### Autonomous RTK Reference Station *(private)*
Self-managed GNSS reference station running on Raspberry Pi 5 with a u-blox ZED-F9P receiver.
- CLI and API workflows for receiver configuration and monitoring over UBX, supporting survey-in and fixed-position modes.
- RTCM 3 validation and an NTRIP caster serving corrections to rovers, with rover-side integration explored on NVIDIA Jetson and Unicore UM982.
- Modular architecture covering MQTT messaging, Flask API, web and Android monitoring apps, systemd services, SPI status display, health monitoring, and Docker.

## Selected Projects

### AI, ML & Computer Vision
- **[DeepTrace AI](https://github.com/omtalape2006-cmd/Deeptrace-ai)** — Video-based deepfake detection and research app for training, comparing, and explaining CNN detectors with Grad-CAM overlays and exportable reports. Explored FaceForensics++, DFDC, Celeb-DF, and UADFV. *Python, PyTorch, Streamlit*
- **Helmet Detection & Number Plate Recognition** — CCTV road-safety computer vision pipeline using YOLOv8, custom Roboflow datasets, and OpenCV, served through a Streamlit interface. *Python, YOLOv8, OpenCV, Streamlit*
- **[IPL Score Predictor](https://github.com/omtalape2006-cmd/ipl-score-predictor)** — Predicts live cricket innings totals from match-state features. *Python, XGBoost, Streamlit*

### Software & Full-Stack
- **[TraceRoom](https://github.com/omtalape2006-cmd/traceroom-ai)** — Offline outage investigation tool that correlates logs, metrics, and recent changes to link conclusions directly to evidence, with zero external npm dependencies. *JavaScript, Node.js*
- **Mosaic AI** — AI orchestration platform featuring intelligent prompt routing and Bring Your Own Key (BYOK) architecture. *Next.js, FastAPI, Supabase*
- **TalkExchange** — Language-exchange mobile app with real-time voice (Agora SDK), auth, matchmaking, and chat; includes transformer-based profanity filtering, voice activity detection, and 650+ test cases. *React Native, AWS Lambda, DynamoDB, PyTorch, TensorFlow, Librosa*

### Other Projects
- **Employee Evaluation System** — SQL-backed performance analytics with interactive Streamlit dashboards (*Python, SQL, Pandas, Streamlit, Power BI*).
- **Plannifier** — Event management application built on Salesforce.
- **Weather Cloud** — Weather web app backed by a relational database (*Flask, MySQL*).
- **Air IQ** — Database-driven DBMS coursework project.
- **Smart Text Editor** — Desktop text editor built with Python and Tkinter.

## Experience

- **Robotics Startup** — *Robotics, Computer Vision & Software Development*  
  Trained computer vision models, handled field data collection and annotation, supported robotic hardware testing, and contributed to web platform redesign and robot–software integration.
- **Web Development** — *Client & Agency Projects*  
  Built and redesigned responsive websites (including e-commerce and media projects), worked with SQL databases, and debugged and optimized existing codebases.

## Tech Stack

- **Languages:** Python, C++, JavaScript, SQL
- **Frontend & Mobile:** React, Next.js, React Native, HTML, CSS, Tailwind CSS
- **Backend & Cloud:** FastAPI, NestJS, Node.js, Flask, AWS Lambda
- **AI/ML & Vision:** PyTorch, TensorFlow, scikit-learn, XGBoost, YOLOv8, OpenCV, Hugging Face, Roboflow, Pandas, NumPy, Librosa
- **Databases & BI:** MongoDB, PostgreSQL, MySQL, Supabase, InfluxDB, DynamoDB, Power BI, Microsoft Excel
- **Robotics, GNSS & IoT:** u-blox ZED-F9P, Unicore UM982, UBX, NMEA, RTCM 3, NTRIP, Raspberry Pi, NVIDIA Jetson, MQTT (Mosquitto), systemd, SPI
- **Tools & DevOps:** Git, GitHub, Docker, Linux, Streamlit, VS Code

## Currently Exploring

- Autonomous robotics and hardware-in-the-loop software systems
- GNSS/RTK infrastructure and correction streaming
- Multi-model AI orchestration and scalable distributed backends
- Computer vision and deep learning for real-world deployment

## Contact

[LinkedIn](https://www.linkedin.com/in/om-talape-009918289/) · [GitHub](https://github.com/omtalape2006-cmd)

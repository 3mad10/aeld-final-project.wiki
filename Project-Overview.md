# Overview
The project aims to design and deploy an AI-based edge surveillance system on a Raspberry Pi 5. The system will receive video from an IP camera over RTSP, process the video locally on the embedded device, and perform human detection, tracking, identification, and higher-level analysis.

The system will be built as a modular processing pipeline, allowing different computer-vision and AI components to be connected and configured according to the required application.

The Raspberry Pi will also host an on-device management agent responsible for managing the application lifecycle, monitoring system health, and communicating with a remote dashboard through a REST API.

A web-based dashboard will provide visibility into the device health, pipeline status, and detected anomalies.
## System Architecture
The system consists of the following major components:

### 1. On-Device Agent
A native C++ service running directly on the Raspberry Pi.

The agent is responsible for:

- Starting and stopping the Trackey runtime.
- Managing Trackey deployments.
- Monitoring system and application health.
- Reporting device status to the dashboard/backend.
- Managing runtime configuration.
- Handling application restart and recovery.
- Providing the interface between the device and the deployment platform.

The Agent will be launched automatically at boot using systemd.

### 2. Vision pipeline
The project aims to deploy an AI surveillance system on a raspberry pi 5, the system will consist of the following components:
The initial pipeline will consist of:
```mermaid
flowchart LR
    Detector[Human Detector] --> Tracker[Tracker]
    Tracker --> Identifier[Identification Subsystem]

    Identifier --> AnalyzerA[Analyzer A]
    Identifier --> AnalyzerB[Analyzer B]

    AnalyzerA --> EventBus[Event Bus]
    AnalyzerB --> EventBus
```
The Hardware flow will be a follows:
```mermaid
flowchart LR
  Camera[Video Camera] -- RTSP/USB --> RPI[Raspberry Pi]
  RPI -- HTTP over TCP/IP --> Dashboard[Show Health State and Detected Anamolies] 
```
### 3. Dashboard and REST API
A web-based dashboard will provide:

- Device health status.
- Pipeline status.
- Detected anomalies/events.
- Camera/pipeline information.
- Runtime information.

The backend will expose a REST API for communication between the dashboard and the Raspberry Pi.
```mermaid
flowchart LR
    Dashboard[Web Dashboard] --> Backend[REST API / Backend]
    Backend --> Agent[On-Device Agent]
    Agent --> Runtime[Trackey Runtime]
```
## Hardware Architecture
The system will use the following hardware:

Raspberry Pi 5 8GB.
Imou Ranger 2 3MP camera.
Ethernet or Wi-Fi network.
USB-C power supply.

The camera will provide an RTSP video stream to the Raspberry Pi.
```mermaid
flowchart LR
    Camera[Imou Ranger 2 3MP] -- RTSP --> RPI[Raspberry Pi 5]
    RPI -- HTTP / TCP-IP --> Backend[Backend / Dashboard]
```
The Raspberry Pi will perform the AI processing locally rather than continuously sending video to a remote server.

# Target Build System
Yocto will be used to build the embedded Linux image for the Raspberry Pi.

# Hardware Platform
- Raspberry Pi 5 8GB
- Imou Ranger 2 3MP : Will be connected to the PI via RTSP
- Ethernet or Wi-Fi Network
- USB Power Supply

I will source the HW myself.

# Open Source Projects Used
- Trackey: Personal project currently under development, it will be used 
to create the surveillance system.
- Docker: Used to package and deploy the AI application and its dependencies as a container on the Raspberry Pi.
- GStreamer — receiving/processing the RTSP video stream.
- React — web dashboard frontend.
- FastAPI — REST API for communication between the dashboard/backend and device.

# Previously Discussed Content
The Yocto Assignment script will be used as base/reference for the project

# New Content
- AI Vision pipeline deployed on edge device.
- REST API
- Web-based monitoring dashboard.
- RTSP IP camera integration.

# Shared Material
N/A

# Source Code Organization
Buildroot or Yocto Repository will be hosted at [This repo](https://github.com/3mad10/aeld-final-project)

Trackey code will be hosted at [Trackey repo](https://github.com/3mad10/Trackey)

On Device Agent Repository [Trackey Agent repo](https://github.com/3mad10/Trackey-Agent)


## Team project members:
N/A

# Schedule Page
[Schedule page link](https://github.com/users/3mad10/projects/1/views/1?groupedBy%5BcolumnId%5D=408525625)
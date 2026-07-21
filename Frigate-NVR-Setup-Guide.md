# Frigate NVR Setup Guide

## Introduction

Frigate is an open-source NVR built around real-time AI object detection. It utilizes local hardware acceleration (e.g., Intel QuickSync VA-API) and GPU detectors (such as OpenVINO or Coral TPU) to analyze camera feeds with minimal CPU overhead, integrating seamlessly with Home Assistant via MQTT.

## Prerequisites

* Docker & Docker Compose running on your server
* Hardware acceleration device passed through to Docker (e.g., `/dev/dri` for Intel iGPU)
* MQTT Broker (Mosquitto) running on your local network
* IP Cameras or NVR RTSP streams reachable on your local network

---

## Configuration Steps

### Step 1: Docker Compose Setup

Deploy Frigate using Docker Compose. Ensure you allocate shared memory (`shm_size: "2048m"`), pass through your hardware rendering device (`/dev/dri`), and pass the `OPENVINO_AUTO_HARDWARE_ACCEL_DEVICE` environment variable if using OpenVINO GPU detection.

Save as `docker-compose.yml`:

```yaml
services:
  frigate:
    container_name: frigate
    hostname: frigate.local
    image: ghcr.io/blakeblackshear/frigate:stable
    privileged: true
    shm_size: "2048m"   # Crucial shared memory allocation for FFmpeg multi-stream processing
    devices:
      - /dev/dri:/dev/dri
    environment:
      PUID: 1000
      PGID: 1000
      TZ: America/New_York
      OPENVINO_AUTO_HARDWARE_ACCEL_DEVICE: "AUTO"
    ports:
      - "5000:5000"     # Web UI
      - "1935:1935"     # RTMP Feeds
    volumes:
      - /path/to/appdata/frigate/config:/config
      - /path/to/appdata/frigate/media:/media/frigate
      - /etc/localtime:/etc/localtime:ro
    restart: unless-stopped
    logging:
      driver: "json-file"
      options:
        max-size: "50m"
        max-file: "3"
```

---

### Step 2: Global Configuration (`config.yml`)

Place your primary configuration file inside your appdata config directory:
`<your-appdata-path>/frigate/config/config.yml`

This setup uses global Intel VA-API hardware decoding, OpenVINO GPU detection, native high-res detection (`subtype=0`), and built-in AI features like **Face Recognition** and **Semantic Search**.

```yaml
version: 0.17.2

logger:
  default: info
  logs:
    frigate.ffmpeg: warning

model:
  path: /openvino-model/ssdlite_mobilenet_v2.xml
  width: 300
  height: 300
  input_tensor: nhwc
  input_pixel_format: bgr
  labelmap_path: /openvino-model/coco_91cl_bkgr.txt

detectors:
  ov:
    type: openvino
    device: GPU

mqtt:
  host: <your-mqtt-broker-ip>
  port: 1883
  topic_prefix: frigate
  client_id: frigate

# GLOBAL HARDWARE ACCELERATION (Applies Intel VA-API decoding to all streams)
ffmpeg:
  hwaccel_args: preset-vaapi

birdseye:
  enabled: true
  mode: objects
  width: 1280
  height: 720

detect:
  enabled: true
  stationary:
    interval: 10
    threshold: 50

record:
  enabled: true

semantic_search:
  enabled: true
  model_size: small

face_recognition:
  enabled: true
  model_size: small

# ------------------------------------------------------------------------------
# CAMERAS CONFIGURATION
# ------------------------------------------------------------------------------
cameras:

  # ---------------------------
  # CHANNEL 1 — FRONT YARD (4K High-Res Detection)
  # ---------------------------
  channel_1:
    ffmpeg:
      inputs:
        - path: rtsp://<user>:<password>@<nvr-ip>:554/cam/realmonitor?channel=1&subtype=0
          roles:
            - detect
            - record
          input_args: preset-rtsp-restream          
    detect:
      enabled: true
      width: 3840
      height: 2160
      fps: 5
    motion:
      contour_area: 100
      threshold: 25
      improve_contrast: true
      mask:
        - 0.007,-0.002,0.988,0,0.776,0.196,0.003,0.376
        - 0,0.867,0.355,0.565,0.365,0.241,0.001,0.381
    snapshots:
      enabled: true
      timestamp: true
      bounding_box: true
      quality: 100
    objects:
      track: [person]
      filters:
        person:
          min_score: 0.70
          threshold: 0.60
          min_area: 3000
    zones:
      FrontYard:
        coordinates: 0.164,0.714,0.763,0.295,1,0.237,1,1,0,1
        inertia: 3
        loitering_time: 0
        objects: person
    review:
      alerts:
        required_zones: FrontYard

  # ---------------------------
  # CHANNEL 2 — DRIVEWAY (4K High-Res Detection)
  # ---------------------------
  channel_2:
    ffmpeg:
      inputs:
        - path: rtsp://<user>:<password>@<nvr-ip>:554/cam/realmonitor?channel=2&subtype=0
          roles:
            - detect
            - record
          input_args: preset-rtsp-restream
    detect:
      enabled: true
      width: 3840
      height: 2160
      fps: 5
    motion:
      contour_area: 100
      threshold: 25
      improve_contrast: true
      mask: 0.089,0.066,0.09,0,0.825,0,0.811,0.122,0.485,0.013,0.273,0.012
    snapshots:
      enabled: true
      timestamp: true
      bounding_box: true
      quality: 100
    objects:
      track: [person]
      filters:
        person:
          min_score: 0.70
          threshold: 0.60
          min_area: 3000
    zones:
      Driveway:
        coordinates: 0.1,0.087,0.42,0.114,0.788,0.28,1,1,0,1,0,0.287
        inertia: 3
        loitering_time: 0
        objects: person
    notifications:
      enabled: false
    review:
      alerts:
        required_zones: Driveway

  # ---------------------------
  # CHANNEL 3 — BACK DOOR (4K High-Res Detection)
  # ---------------------------
  channel_3:
    ffmpeg:
      inputs:
        - path: rtsp://<user>:<password>@<nvr-ip>:554/cam/realmonitor?channel=3&subtype=0
          roles:
            - detect
            - record
          input_args: preset-rtsp-restream
    detect:
      enabled: true
      width: 3840
      height: 2160
      fps: 5
    motion:
      contour_area: 100
      threshold: 25
      improve_contrast: true
      mask:
        - 0.786,0.005,0.783,0.348,0.895,0.46,0.932,0.003
        - 0.364,0.638,0.384,0.549,0.46,0.473,0.511,0.427,0.616,0.372,0.679,0.354,0.743,0.376,0.829,0.418,0.855,0.461,0.814,0.489,0.815,0.575,0.807,0.583,0.753,0.631,0.741,0.74,0.675,0.819,0.585,0.843,0.49,0.83,0.396,0.751
    snapshots:
      enabled: true
      timestamp: true
      bounding_box: true
      quality: 100
    objects:
      track: [person]
      filters:
        person:
          min_score: 0.70
          threshold: 0.60
          min_area: 3000
    zones:
      BackDoor:
        coordinates: 0.0,0.0,0.412,0.0,0.783,0.0,0.785,0.117,0.784,0.367,0.654,0.329,0.499,0.399,0.405,0.487,0.35,0.544,0.322,0.654,0.394,0.791,0.62,1.0,0.0,1.0
        inertia: 3
        loitering_time: 0
        objects: person
      walkway:
        coordinates: 0.481,0.862,0.592,0.868,0.683,0.834,0.737,0.786,0.765,0.695,0.784,0.623,0.824,0.589,0.826,0.496,0.884,0.46,0.901,0.484,0.774,1.0,0.625,0.993
        loitering_time: 0
        objects: person
        inertia: 3
    notifications:
      enabled: false
    review:
      alerts:
        required_zones: BackDoor

  # ---------------------------
  # CHANNEL 4 — DOORBELL (2K High-Res Detection)
  # ---------------------------
  channel_4:
    ffmpeg:
      inputs:
        - path: rtsp://<user>:<password>@<nvr-ip>:554/cam/realmonitor?channel=4&subtype=0
          roles:
            - detect
            - record
          input_args: preset-rtsp-restream
    detect:
      enabled: true
      width: 2560      # Native high-res 2K width
      height: 1920     # Native high-res 2K height
      fps: 5
    audio:
      enabled: false
    motion:
      threshold: 15
      contour_area: 100
      improve_contrast: true
      mask:
        - 0.007,0.001,0.996,0.004,1,0.347,0,0.343
        - -0.001,0.349,0.991,0.35,0.991,0.565,0.007,0.553
    snapshots:
      enabled: true
      timestamp: true
      bounding_box: true
      quality: 100
      retain:
        default: 7
    objects:
      track: [person]
      filters:
        person:
          min_score: 0.7
          threshold: 0.6
          min_area: 3000
    zones:
      Lawn:
        coordinates: 0.015,0.609,0.985,0.64,0.977,0.991,0.005,0.991
        loitering_time: 0
        inertia: 3
        objects: person
    notifications:
      enabled: false
    review:
      alerts:
        required_zones: Lawn

camera_groups:
  Birdseye:
    order: 1
    icon: LuAccessibility
    cameras:
      - channel_1
      - channel_2
      - channel_3
      - channel_4
```

---

### Step 3: Accessing the Frigate UI

Open your browser and navigate to:
`http://<your-server-ip>:5000`

---

### Step 4: Home Assistant Cooldown Automation Example

To avoid getting spammed with repeated MQTT notifications while a person is moving inside a zone, set up a Home Assistant automation using `mode: single` with a `- delay:` step at the end of the action block:

```yaml
- id: frigate_doorbell_person_alert
  alias: Frigate - Doorbell Person Alert
  mode: single

  trigger:
    - platform: mqtt
      topic: frigate/events

  condition:
    - condition: template
      value_template: >
        {{
          trigger.payload_json.after is defined
          and trigger.payload_json.after.camera == 'channel_4'
          and trigger.payload_json.after.label == 'person'
          and trigger.payload_json.after.has_snapshot == true
          and 'Lawn' in trigger.payload_json.after.current_zones
          and 'Lawn' not in trigger.payload_json.before.current_zones
        }}

  action:
    - action: notify.your_device
      data:
        title: "Doorbell Alert"
        message: "Person detected at the door"
        data:
          image: "http://<your-frigate-ip>:5000/api/events/{{ trigger.payload_json.after.id }}/snapshot.jpg"
          duration: 15
    # Cooldown delay drops follow-up MQTT updates while the person remains in the zone
    - delay: "00:01:00"
```

---

## Technical Notes

* **Resolution Matching:** Always ensure `detect:` `width` and `height` match the input stream assigned to the `detect` role. Mismatched resolutions force CPU rescaling before object detection runs.
* **Shared Memory (`shm_size`):** Allocate at least `2048m` in Docker Compose for 4K streams. Default Docker shared memory (`64m`) will cause FFmpeg crashes on high-res streams.
* **Single High-Res Stream Strategy:** Feeding primary high-res streams (`subtype=0`) to both `detect` and `record` eliminates stream-sync delays and drastically improves face recognition/semantic search accuracy.

---

## Backup and Restore Procedures

### Regular Backups
Back up your configuration files weekly:
`<your-appdata-path>/frigate/config/config.yml`

### Restoration Process
1. **Deploy New Container:** Spin up the Frigate container using the `docker-compose.yml` above and stop it immediately.
2. **Restore Config:** Copy your backed-up `config.yml` into place:

```bash
sudo cp /path/to/backup/config.yml /path/to/appdata/frigate/config/config.yml
```

3. **Start Container:** Launch Frigate and verify GPU detection in the **System Settings** page.

---

## Troubleshooting

* **FFmpeg Crashes / High CPU Usage:** Verify `hwaccel_args: preset-vaapi` is working and `/dev/dri` is correctly mapped inside the container.
* **Notification Flooding:** Confirm the HA automation is using `mode: single` with a `- delay:` step at the bottom of your actions list.
* **Logs:** Inspect system logs inside the Frigate UI via **System Settings** -> **Logs** -> **frigate.ffmpeg**.
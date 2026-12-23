# go2-react-controller

Voice control for the Unitree Go2 EDU. OpenAI Realtime transcribes microphone input, a RobotecAI RAI agent calls Unitree SDK2 and RealSense tools, and the robot plays spoken replies over WebRTC. The controller runs in one Python process.

![Python](https://img.shields.io/badge/python-3.11-3776AB?logo=python&logoColor=white)
![Robot](https://img.shields.io/badge/robot-Unitree%20Go2%20EDU-111111)
![Agent](https://img.shields.io/badge/agent-RAI%20ReAct-6A5ACD)
![ROS](https://img.shields.io/badge/ROS-not%20required-lightgrey)

![Unitree Go2 in the office](docs/media/go2_hero_office.png)

## Highlights

- **In-process ReAct loop.** `RobotAgentService` wraps RAI's `create_react_runnable` with `ChatOpenAI` (temperature 0). It keeps a message history per session under a lock, so follow-up requests keep their context.
- **Realtime as transport only.** The Realtime session runs server VAD (threshold 0.5, 180 ms prefix padding, 150 ms silence) and `gpt-4o-mini-transcribe`, with `create_response: false`, so the agent, not the Realtime model, writes every reply.
- **Replies on the robot's own speaker.** Replies are synthesized with `gpt-4o-mini-tts` as 24 kHz PCM, wrapped as WAV, uploaded to the Go2 AudioHub over WebRTC in 64 KiB base64 chunks with an MD5 checksum, and played by UUID. Transcripts that arrive while the speaker is busy are dropped, so the robot does not answer its own voice.
- **Evidence-first vision.** `vision_analyze_image` uses a "conservative visual evidence extractor" prompt. The agent's system prompt tells it to confirm an object is visible before asking about its color, size or position.
- **Active visual search policy.** The system prompt asks for angle-based turns of about 90–120°, sitting to get a higher camera angle, tracking coverage, and roughly 360° of views before saying "not found".
- **Guarded motion.** One non-blocking command lock rejects overlapping commands with `robot_busy`. Every motion is bracketed by `StopMove()`, and every tool returns structured JSON (`status`, `error_code`, `reason`).
- **Zero-code tracing.** Run the same entry point under `amp-instrument` to export the agent's traces to WSO2 Agent Manager over OpenTelemetry. No tracing code lives in `src/`.

## Architecture

```mermaid
flowchart LR
    MIC["Microphone<br/>sounddevice, 24 kHz PCM16"] --> RT["OpenAI Realtime<br/>server VAD + transcription<br/>create_response = false"]
    RT -- transcript --> AG["RobotAgentService<br/>RAI create_react_runnable<br/>ChatOpenAI gpt-4o-mini"]
    AG <-- "tool calls / JSON results" --> TL["9 LangChain tools"]
    TL --> RR["RobotRuntime<br/>command lock + camera lock"]
    RR -- "Move / StopMove<br/>Sit / RiseSit / Stretch / Dance1" --> SC["unitree_sdk2py SportClient<br/>DDS on --interface"]
    SC --> GO2(("Unitree Go2"))
    RR -- "color frame" --> RS["pyrealsense2<br/>640x480 @ 15 fps"]
    RS --> IMG["run/captured_images/latest.jpg"]
    TL -- vision_analyze_image --> VLM["OpenAI Responses API<br/>gpt-4.1-mini"]
    IMG --> VLM
    AG -- "reply text" --> TTS["OpenAI TTS<br/>gpt-4o-mini-tts"]
    TTS --> SPK["Go2SpeakerBackend<br/>WebRTC AudioHub upload + play"]
    SPK --> GO2
    AMP["amp-instrument<br/>(optional)"] -. "OpenTelemetry traces" .-> AG
```

- `main.py` builds one `RobotRuntime` (SportClient + RealSense pipeline) and one `RobotAgentService`, then runs either a CLI loop or `RealtimeVoiceRuntime`.
- `voice_runtime.py` listens for `conversation.item.input_audio_transcription.completed` events and passes the transcript to the agent in a worker thread (`asyncio.to_thread`).
- The agent calls tools synchronously. Motion tools hold the command lock for the whole action, so two commands never overlap.
- The reply goes to OpenAI TTS and then to the Go2's built-in speaker through `go2-webrtc-connect` (`LocalSTA` to `GO2_IP`). The speaker volume is set through the VUI API (`api_id` 1003).

## Tools

| Tool | Arguments (defaults) | Robot call | Limits and behaviour |
|---|---|---|---|
| `motion_move_timed` | `direction` ∈ forward, backward, left, right; `duration_s`; `speed=0.4` | `Move(vx, vy, 0)` | speed clamped to 0.1–1.0; duration ≥ 0.2 s |
| `motion_move_distance` | `direction`; `distance_m` (> 0); `speed=0.4` | `Move(vx, vy, 0)` | duration = distance / speed; returns `estimated_distance_m` (open loop) |
| `motion_rotate` | `direction` ∈ left, right (`left`); `duration_s=2.0`; `angle_deg=0.0`; `speed=0.6` | `Move(0, 0, ±yaw)` | if `angle_deg` ≠ 0: duration = rad(\|angle\|) / speed × 1.6 (`ROTATION_DURATION_SCALE`); yaw speed floor 0.35 |
| `posture_sit` | none | `Sit()` | waits 8 s |
| `posture_stand` | none | `RiseSit()` | waits 8 s |
| `posture_stretch` | none | `Stretch()` | waits 4 s |
| `behavior_dance` | none | `Dance1()` | waits 25 s |
| `vision_capture_image` | none | RealSense color frame | JPEG (quality 95) saved as `img_<timestamp>_<id>.jpg` and copied to `latest.jpg`; `camera_busy` if a capture is running |
| `vision_analyze_image` | `prompt`; `image_path=""` (latest capture) | OpenAI Responses API | JPEG or PNG; `max_output_tokens=300`; `image_not_found` if the file is missing |

**Command safety, as implemented in `robot_runtime.py`:**

- The command lock is acquired without blocking. A second motion or posture command returns `robot_busy` instead of queueing.
- Velocity commands send `StopMove()` and wait 0.2 s, then re-publish `Move()` every 0.1 s until the deadline so the command does not decay, then send `StopMove()` again.
- Sport actions send `StopMove()`, wait 1 s to settle, call the action, then hold the lock until the expected duration has passed.
- Exceptions inside a command become `{"status": "error", "error_code": "<action>_failed"}`, and the system prompt tells the agent to report errors rather than claim success. `SportClient` uses a 10 s RPC timeout.

## Hardware & software

- **Robot:** Unitree Go2 EDU, sport mode via `unitree_sdk2py` `SportClient`, speaker via WebRTC AudioHub.
- **Camera:** Intel RealSense, color stream only (`bgr8`, 640×480 at 15 fps by default).
- **Audio in:** any microphone that `sounddevice` can open on the host.
- **Compute:** a Linux host on the Go2's wired network (for example, the EDU onboard computer), Python ≥ 3.11.
- **Libraries:** RAI (`rai_core`), LangChain / LangGraph, `openai[realtime]`, `go2-webrtc-connect`, `pyrealsense2`, NumPy, Pillow, Pydantic.
- **Models (defaults):** `gpt-4o-mini` (agent), `gpt-4.1-mini` (vision), `gpt-realtime-mini` (VAD + transcription), `gpt-4o-mini-transcribe`, `gpt-4o-mini-tts`.

## Quick start

```bash
git clone https://github.com/Unitree-Go2-Physical-AI-Integration/go2-react-controller.git
cd go2-react-controller
python3.11 -m venv .venv && source .venv/bin/activate
pip install -U pip

# Dependencies that are not on the pyproject dependency list
git clone https://github.com/RobotecAI/rai.git ../rai
pip install -e ../rai/src/rai_core
git clone https://github.com/unitreerobotics/unitree_sdk2_python.git ../unitree_sdk2_python
pip install -e ../unitree_sdk2_python
pip install pyrealsense2            # or build librealsense with Python bindings on ARM

pip install -e .                    # editable, so captures default to ./run/captured_images
cp .env.example .env                # set OPENAI_API_KEY
```

Run it from the repo root. The app loads `.env` itself. `<IFACE>` is the network interface wired to the Go2, for example `eth0`.

```bash
unitree-go2-controller cli   --interface <IFACE>   # type requests over SSH
unitree-go2-controller voice --interface <IFACE>   # speak to the robot
```

With tracing to WSO2 Agent Manager:

```bash
pip install amp-instrumentation
set -a && source .env && set +a     # exports AMP_OTEL_ENDPOINT and AMP_AGENT_API_KEY
amp-instrument unitree-go2-controller voice --interface <IFACE>
```

Example requests: "walk forward half a meter slowly", "turn right 90 degrees", "sit down", "is there a backpack anywhere around you?".

## Configuration

| Variable | Default | Purpose |
|---|---|---|
| `OPENAI_API_KEY` | required | All OpenAI calls |
| `OPENAI_MODEL` | `gpt-4o-mini` | ReAct agent LLM |
| `OPENAI_VLM_MODEL` | `gpt-4.1-mini` | `vision_analyze_image` |
| `ROBOT_CAPTURE_DIR` | `<repo>/run/captured_images` | Timestamped captures |
| `ROBOT_CAPTURED_IMAGE_PATH` | `<capture dir>/latest.jpg` | Latest capture, default input for analysis |
| `REALSENSE_COLOR_WIDTH` / `_HEIGHT` / `_FPS` | `640` / `480` / `15` | RealSense color stream |
| `VOICE_REALTIME_MODEL` | `gpt-realtime-mini` | Realtime session (VAD + transcription) |
| `VOICE_TRANSCRIPTION_MODEL` | `gpt-4o-mini-transcribe` | Speech-to-text, English |
| `VOICE_TTS_MODEL` / `VOICE_NAME` | `gpt-4o-mini-tts` / `ash` | Reply voice |
| `GO2_IP` | `192.168.123.161` | Go2 WebRTC address for the speaker |
| `GO2_SPEAKER_VOLUME` | `10` (clamped 0–10) | Go2 speaker volume |
| `VOICE_VAD_THRESHOLD` | `0.5` | Server VAD sensitivity |
| `VOICE_PREFIX_PADDING_MS` / `VOICE_SILENCE_DURATION_MS` | `180` / `150` | Turn detection timing |
| `AMP_OTEL_ENDPOINT` / `AMP_AGENT_API_KEY` | unset | Read by `amp-instrument` only |

## Repository layout

```text
src/unitree_go2_robot_controller/
  main.py              # CLI entry point: `cli` or `voice` mode, --interface
  config.py            # env vars -> frozen AppConfig
  core.py              # RobotAgentService: RAI ReAct runnable + session memory
  prompts.py           # agent system prompt (tool rules, visual search policy)
  robot_runtime.py     # SportClient + RealSense, locks, motion and action handlers
  voice_runtime.py     # OpenAI Realtime loop -> agent -> TTS
  speaker_backends.py  # Go2 speaker playback over WebRTC AudioHub
  audio.py             # microphone streaming (sounddevice)
  tools/               # one file per agent tool (9 tools)
.env.example           # configuration template
pyproject.toml         # package and `unitree-go2-controller` script
```

## Limitations & next steps

- Motion is open loop and time based. Distance and angle come from speed × time, not odometry, so they are estimates.
- Durations have a 0.2 s floor but no ceiling, and there is no obstacle check. Add a maximum duration before using it in tight spaces.
- The 0.35 yaw-speed floor is applied after the turn duration is computed, so a requested yaw speed below 0.35 overshoots the angle.
- There is no dedicated stop tool, and the robot ignores speech while it is talking (no barge-in). Keep the Unitree remote at hand.
- Every reply opens a new WebRTC connection to upload and play audio, which adds latency.
- Sessions live in memory only. The repo has no automated tests.
- Next steps: odometry-closed rotation and distance, a `motion_stop` tool, and Nav2 goal tools like those in [go2-voice-nav](https://github.com/Unitree-Go2-Physical-AI-Integration/go2-voice-nav).

## Related projects

- [go2-voice-nav](https://github.com/Unitree-Go2-Physical-AI-Integration/go2-voice-nav): voice → Nav2 goals via OpenAI Realtime and rosbridge
- [go2-visitor-assistant](https://github.com/Unitree-Go2-Physical-AI-Integration/go2-visitor-assistant): face-recognition reception agent with escort navigation
- [go2-slam-nav2](https://github.com/Unitree-Go2-Physical-AI-Integration/go2-slam-nav2): real-robot SLAM Toolbox + AMCL + Nav2 with a Hesai XT-16
- [go2-gazebo-slam](https://github.com/Unitree-Go2-Physical-AI-Integration/go2-gazebo-slam): Gazebo simulation of Go2 SLAM (CHAMP)
- [go2-scratch-bridge](https://github.com/Unitree-Go2-Physical-AI-Integration/go2-scratch-bridge): Scratch blocks → ROS 2 `/cmd_vel`
- Medium: [From Mapping to Movement: Nav2 Navigation and AI-Agent Control on the Unitree Go2 EDU](https://medium.com/@sahaseashangalle/from-mapping-to-movement-nav2-navigation-and-ai-agent-control-on-the-unitree-go2-edu-e37041259d08)
- Medium: [From Simulation to Reality: SLAM-Based Mapping with the Unitree Go2 EDU](https://medium.com/@sahaseashangalle/from-simulation-to-reality-slam-based-mapping-with-the-unitree-go2-edu-3d77af8b30df)
- Upstream: [RobotecAI/rai](https://github.com/RobotecAI/rai), [unitree_sdk2_python](https://github.com/unitreerobotics/unitree_sdk2_python)

## Credits

Built by Sahas Eashan during the Robotics Engineering internship at WSO2 (now Choreo Labs), 2025–26.

## License

Apache-2.0, see [LICENSE](LICENSE).

# Hi there 👋

**Designing and 3D printing machines that walk, fly, see and learn.**

Fusion 360 · Blender · Rust · Python · RL · edge AI · AI agents (Grok, Claude, DeepSeek)

I like building things end to end: the CAD, the printed parts, the electronics, the software, and the long loop of testing and fixing in between. Here are a few of the machines I'm working on.

---

## 🤖 Temako: a local family robot

Temako is a local-first family robot assistant, currently in development. I'm designing it, 3D printing it on a Bambu Lab printer, and programming it. The current hardware is a head and bust; arms and actuators are still being built. At this stage it runs locally through Ollama, using a ~8B-parameter local model, with Faster-Whisper for speech recognition, Piper for speech, and a Raspberry Pi in the robot head. Source is currently private.

It answers a wake word, recognises family voices, keeps a self-memory diary, and has a plugin system for weather, electricity prices, calendar, search and YouTube music. An optional cloud LLM is available, with a privacy filter that pseudonymises names before anything is sent. The web UI includes a 3D helmet view and diagnostics. I'm developing it with AI agents (Grok, Claude).

Next: cycloidal actuators and arms, MuJoCo simulation and imitation learning (LeRobot), and on-robot edge AI (Jetson Orin).

<table>
  <tr>
    <td width="33%"><img src="temako-head.jpg" alt="Concept render of the Temako head and bust"></td>
    <td width="33%"><img src="temako-fusion-parts.png" alt="Work-in-progress Fusion 360 model of the Temako head and bust, split into printable parts"></td>
    <td width="33%"><img src="temako-fusion-inside.png" alt="Work-in-progress Fusion 360 model with the shell opened to show the internal mounts"></td>
  </tr>
  <tr>
    <td align="center"><sub>Concept render of the head and bust</sub></td>
    <td align="center"><sub>Fusion 360: split into printable parts</sub></td>
    <td align="center"><sub>Fusion 360: internal mounts (work in progress)</sub></td>
  </tr>
</table>

---

## 🛸 Autonomous ring drone (prototype)

*Design and simulation stage: not flight-tested yet.*

A compact drone with a ducted, ring-shaped body. The structure is printed in PA6-CF and ASA and uses heat-set inserts. It has metal-gear servos and a ring of ToF sensors for sensing what's nearby. Alongside the hardware I'm writing a simulator in Rust and a ground station UI for monitoring and control.

<table>
  <tr>
    <td width="50%"><img src="drone-internals.png" alt="Drone internals, top cover removed"></td>
    <td width="50%"><img src="drone-underside.png" alt="Drone underside with ducted fan"></td>
  </tr>
  <tr>
    <td align="center"><sub>Internals with the top cover removed</sub></td>
    <td align="center"><sub>Underside and ducted fan</sub></td>
  </tr>
  <tr>
    <td colspan="2"><img src="drone-ground-station-ui.png" alt="Ground station UI (demo data)"></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><sub>Ground station UI (demo data)</sub></td>
  </tr>
</table>

---

## 🐦 Birdpin: networked bird feeder camera

A camera feeder for watching garden birds. The printed parts are ASA and TPU, designed in Fusion 360 and Blender. Images go to a self-hosted Docker server that recognizes species with AI, keeps uploads moderated, and shows sightings on a public map.

<table>
  <tr>
    <td width="60%"><img src="feeder-render.png" alt="Bird feeder camera housing"></td>
    <td width="40%">
      <b>Inside the project</b><br><br>
      • Printed ASA / TPU housing<br>
      • Docker server<br>
      • AI species recognition<br>
      • Moderation<br>
      • Public map
    </td>
  </tr>
</table>

---

## 🦆 Walking robot duck

A small bipedal duck with 15 serial-bus servos. Its walking policy is trained with reinforcement learning in simulation and runs as an ONNX model at 50 Hz. A browser UI shows a live 3D model of the duck and lets you control it.

<table>
  <tr>
    <td colspan="2"><img src="robot-duck-control-ui.png" alt="Robot duck control UI with 3D model and policy network"></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><sub>Browser control UI: 3D view, policy network and joystick</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="power-board-pcb.png" alt="Custom power board"></td>
    <td width="50%"><img src="expansion-board-pcb.png" alt="Expansion board"></td>
  </tr>
  <tr>
    <td align="center"><sub>Custom power board</sub></td>
    <td align="center"><sub>Expansion board</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="eye-ring-led-pcb.png" alt="LED eye ring board"></td>
    <td width="50%"><img src="touch-plate-pcb.png" alt="Touch sensor plate"></td>
  </tr>
  <tr>
    <td align="center"><sub>LED eye ring board</sub></td>
    <td align="center"><sub>Touch sensor plate</sub></td>
  </tr>
</table>

---

## 🧰 Toolbox

| Area | Tools |
| --- | --- |
| Design | Fusion 360, Blender |
| Fabrication | FDM printing: PA6-CF, ASA, TPU · heat-set inserts |
| Electronics | Custom PCBs, serial-bus servos, ToF sensors |
| Code | Rust, Python, web UIs, Docker |
| AI | Reinforcement learning, ONNX, edge AI, AI agents (Grok, Claude, DeepSeek) |

---

<sub>Projects are works in progress. Thanks for stopping by!</sub>

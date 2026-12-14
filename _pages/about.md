---
layout: about
title: about
permalink: /
subtitle: B.S. Candidate in Artificial Intelligence, Kangnam University (Expected Feb. 2027) · GPA 4.27 / 4.5

profile:
  align: right
  image: profile.jpg
  image_circular: false
  more_info: >
    <p>Department of Artificial Intelligence</p>
    <p>Kangnam University, Yongin, Korea</p>
    <p><a href="mailto:minwool0357@gmail.com">minwool0357@gmail.com</a></p>

selected_papers: true
social: true

announcements:
  enabled: true
  scrollable: true
  limit: 5

latest_posts:
  enabled: false
  scrollable: true
  limit: 3
---

I am an undergraduate researcher working on **Vision-Language-Action (VLA)** models and real-world mobile robot control. My work focuses on deploying lightweight grounding-to-action policies on embedded hardware (**Jetson Orin NX + ROS2**) and diagnosing why policies that look accurate offline fail during closed-loop execution—such as background sensitivity, prompt-grounding bottlenecks, and stopping-timing errors near the goal.

- **Hardware Platform:** Serbot 2 (3-axis omnidirectional mobile robot) + Jetson Orin NX (10 Hz ROS2 ZOH control loop)
- **Research Interests:** Vision-Language-Action (VLA) models, open-vocabulary grounding-to-action control, sim-to-real transfer, embedded robot learning
- **Quick Links:** [CV (PDF)](/assets/pdf/CV_MinwooLee.pdf) · [EdgeGround-VLA Project](https://minuum.github.io/EdgeGroundVLA/) · [GitHub](https://github.com/minuum) · [Google Scholar](https://scholar.google.com/citations?user=vXjVaH4AAAAJ)

---

## Real-Robot Demonstrations (Serbot 2 + Jetson Orin NX)

<style>
  .af-vgrid {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 14px;
    margin: 12px 0 24px;
  }
  .af-vcard {
    background: var(--global-card-bg-color);
    border: 1px solid var(--global-divider-color);
    border-radius: 10px;
    overflow: hidden;
  }
  .af-vcard video {
    width: 100%;
    aspect-ratio: 16 / 9;
    display: block;
    background: #000;
    object-fit: cover;
  }
  .af-vcap {
    padding: 9px 12px;
    font-size: 0.84rem;
    line-height: 1.4;
  }
  .af-vcap strong { display: block; font-size: 0.88rem; margin-bottom: 2px; }
  .af-vcap span { color: var(--global-text-color-light); font-size: 0.80rem; }
  .af-vnote {
    padding: 16px 18px;
    display: flex;
    flex-direction: column;
    justify-content: center;
    gap: 8px;
  }
  .af-vnote-tall { grid-column: 3; grid-row: 1 / span 2; justify-content: flex-start; padding: 18px; gap: 10px; }
  .af-vtag {
    display: inline-block;
    align-self: flex-start;
    font-size: 0.72rem;
    font-weight: 600;
    padding: 2px 8px;
    border-radius: 999px;
    border: 1px solid var(--global-theme-color);
    color: var(--global-theme-color);
  }
  .af-vnote h4 { margin: 0; font-size: 0.96rem; font-weight: 700; }
  .af-vnote p, .af-vnote ul { margin: 0; font-size: 0.82rem; line-height: 1.5; color: var(--global-text-color-light); }
  .af-vnote ul { padding-left: 16px; }
  @media (max-width: 960px) {
    .af-vgrid { grid-template-columns: repeat(2, minmax(0, 1fr)); }
    .af-vnote-tall { grid-column: auto; grid-row: auto; }
  }
  @media (max-width: 640px) {
    .af-vgrid { grid-template-columns: 1fr; }
  }
</style>

### Stage 1 · EdgeGround-VLA (JKSCI 2026)
Dual frozen grounding encoders (`OWLv2` + `Kosmos-2`) with a lightweight 3-DoF action head (`1.128M / 459M` params, `10 Hz` ROS2 ZOH).

<div class="af-vgrid">
  <div class="af-vcard">
    <video src="/assets/video/demo_basket_eg1_side.mp4" autoplay loop muted playsinline></video>
    <div class="af-vcap">
      <strong>Stage 1 · EdgeGround-VLA (Basket, Side)</strong>
      <span>90° side view · reaches basket at FPE 41 cm · 2.0× playback</span>
    </div>
  </div>
  <div class="af-vcard">
    <video src="/assets/video/robot_eg1_basket_front_hud.mp4" autoplay loop muted playsinline></video>
    <div class="af-vcap">
      <strong>Stage 1 · Onboard HUD (Basket)</strong>
      <span>Live OWLv2 + Kosmos-2 grounding bbox &amp; 3-DoF action telemetry · 2.0× playback</span>
    </div>
  </div>
  <div class="af-vcard">
    <video src="/assets/video/demo_chair_fail.mp4" autoplay loop muted playsinline></video>
    <div class="af-vcap">
      <strong>Stage 1 · EdgeGround-VLA Failure (Unseen Chair, Overhead)</strong>
      <span>Fixed &lsquo;gray basket&rsquo; prompt fails when only unseen chair is present (gnd = 0%) · 2.0× playback</span>
    </div>
  </div>
  <div class="af-vcard">
    <video src="/assets/video/robot_eg1_chair_fail_hud.mp4" autoplay loop muted playsinline></video>
    <div class="af-vcap">
      <strong>Stage 1 · Onboard HUD (Failure)</strong>
      <span>Fixed &lsquo;gray basket&rsquo; prompt yields zero grounding detections (gnd = 0%) · 2.0× playback</span>
    </div>
  </div>
  <div class="af-vcard af-vnote af-vnote-tall">
    <span class="af-vtag">Stage 1 · Model Notes</span>
    <h4>EdgeGround-VLA (JKSCI 2026)</h4>
    <p>Fuses frozen OWLv2 and Kosmos-2 grounding encoders into a lightweight 3-DoF action head running on-device on Jetson Orin NX.</p>
    <ul>
      <li><strong>JKSCI Benchmark:</strong> 95.0% (95/100) seen-start and 92.0% (276/300) across 300 real-robot trials.</li>
      <li><strong>Basket Demo (12/14):</strong> Reaches the gray basket at FPE 37 cm (overhead) / 41 cm (side).</li>
      <li><strong>Key Bottleneck:</strong> Fixed <code>&quot;gray basket&quot;</code> prompt cannot generalize zero-shot when the target is replaced by an unseen chair (<code>gnd = 0%</code>).</li>
    </ul>
  </div>
</div>

### Stage 2 · EGVLA-2 AG28 (Modular Florence-2 + Flow-Matching)
Single Florence-2 grounder (`beam1_fp16`) + PiZero Flow-Matching (`C_pi0_adaln`) + MOD-DR-Safe deceleration (`stop_area ≥ 0.28`) — basket FPE `16–18 cm`, zero-shot unseen chair FPE `51–55 cm`.

<div class="af-vgrid">
  <div class="af-vcard">
    <video src="/assets/video/demo_basket_ag28.mp4" autoplay loop muted playsinline></video>
    <div class="af-vcap">
      <strong>Stage 2 · EGVLA-2 AG28 (Basket, Overhead)</strong>
      <span>Florence-2 + Flow-Matching (C_pi0_adaln) · reduces stopping error to FPE 16 cm · 2.0× playback</span>
    </div>
  </div>
  <div class="af-vcard">
    <video src="/assets/video/demo_basket_ag28_side.mp4" autoplay loop muted playsinline></video>
    <div class="af-vcap">
      <strong>Stage 2 · EGVLA-2 AG28 (Basket, Side)</strong>
      <span>90° side view · tighter stopping gap near goal (FPE 18 cm) · 2.0× playback</span>
    </div>
  </div>
  <div class="af-vcard">
    <video src="/assets/video/robot_eg2_ag28_basket_front_hud.mp4" autoplay loop muted playsinline></video>
    <div class="af-vcap">
      <strong>Stage 2 · Onboard HUD (Basket)</strong>
      <span>Florence-2 grounder + MOD-DR-Safe deceleration (stop_area &ge; 0.28) · FPE 16–18 cm · 2.0× playback</span>
    </div>
  </div>
  <div class="af-vcard">
    <video src="/assets/video/demo_chair_ok.mp4" autoplay loop muted playsinline></video>
    <div class="af-vcap">
      <strong>Stage 2 · EGVLA-2 Zero-Shot (Unseen Chair, Overhead)</strong>
      <span>Open-vocabulary Florence-2 grounding on unseen chair · FPE 51 cm · 2.0× playback</span>
    </div>
  </div>
  <div class="af-vcard">
    <video src="/assets/video/demo_chair_ag28_side.mp4" autoplay loop muted playsinline></video>
    <div class="af-vcap">
      <strong>Stage 2 · EGVLA-2 Zero-Shot (Unseen Chair, Side)</strong>
      <span>90° side view · stable approach and collision-free stop (FPE 55 cm) · 2.0× playback</span>
    </div>
  </div>
  <div class="af-vcard">
    <video src="/assets/video/robot_eg2_ag28_chair_front_hud.mp4" autoplay loop muted playsinline></video>
    <div class="af-vcap">
      <strong>Stage 2 · Onboard HUD (Unseen Chair)</strong>
      <span>Open-vocabulary Florence-2 grounding on &lsquo;brown wooden chair&rsquo; · FPE 51–55 cm · 2.0× playback</span>
    </div>
  </div>
</div>

### Stage 3 · EGVLA-3 Soft-Loc E2E (Differentiable Spatial Bottleneck)
End-to-end Florence-2 Decoder LoRA with differentiable `<loc_0~999>` Softmax spatial expectation and Flow-Matching (`softloc_fp16`).

<div class="af-vgrid">
  <div class="af-vcard">
    <video src="/assets/video/demo_chair_e2e_side.mp4" autoplay loop muted playsinline></video>
    <div class="af-vcap">
      <strong>Stage 3 · EGVLA-3 Soft-Loc E2E (Unseen Chair, Side)</strong>
      <span>Florence-2 Decoder LoRA + differentiable Soft-Loc (&lt;loc&gt;) + Flow-Matching · FPE 63 cm · 2.0× playback</span>
    </div>
  </div>
  <div class="af-vcard">
    <video src="/assets/video/robot_e2e_chair_side_hud.mp4" autoplay loop muted playsinline></video>
    <div class="af-vcap">
      <strong>Stage 3 · Onboard HUD (Soft-Loc E2E)</strong>
      <span>Differentiable &lt;loc_0~999&gt; Softmax spatial expectation + Flow-Matching · FPE 63 cm · 2.0× playback</span>
    </div>
  </div>
  <div class="af-vcard af-vnote">
    <span class="af-vtag">Stage 3 · Model Notes</span>
    <h4>EGVLA-3 Soft-Loc E2E (<code>EG3_11</code>)</h4>
    <p>Replaces discrete bounding-box string parsing with differentiable Soft-Loc spatial expectation trained end-to-end with Flow-Matching.</p>
    <ul>
      <li><strong>Zero-Shot Chair:</strong> FPE 63 cm (side) / 64 cm (front).</li>
      <li><strong>Seen Basket:</strong> FPE 26–29 cm without separate string-parsing bottlenecks.</li>
    </ul>
  </div>
</div>

---

## Collaborative Project · LI-BOT (2026-2 Capstone Grand Prize)

<div style="display:grid;grid-template-columns:minmax(260px,1fr) 1.1fr;gap:18px;align-items:center;margin:14px 0 24px;">
  <div style="border:1px solid var(--global-divider-color);border-radius:10px;overflow:hidden;background:#fff;">
    <img src="/assets/img/libot_policy_arch.png" alt="LI-BOT pi0.5 Policy Perception and Flow-Matching Architecture" style="width:100%;height:auto;display:block;" />
  </div>
  <div>
    <h4 style="margin:0 0 6px;font-weight:700;">Cross-Modal π0.5 Robot Policy for Book Shelving</h4>
    <p style="font-size:0.86rem;color:var(--global-text-color-light);margin:0 0 8px;">
      <strong>Team LI-BOT</strong> (Led by Yu-Bin Ha · Advisor: Prof. In-Yeop Choi) · 2026-2 Kangnam University Capstone Design Competition <strong>Grand Prize (대상)</strong>
    </p>
    <ul style="font-size:0.84rem;line-height:1.55;padding-left:18px;margin:0;">
      <li><strong>My Role (Team Member, 25%):</strong> Participated in model architecture discussion, xArm6/Jetson AGX Orin connection, and ROS 2 node synchronization.</li>
      <li><strong>System Overview:</strong> Combines an HTTP/JSON scene-parsing server with a π0.5 Flow-Matching policy (<code>SigLIP LoRA + frozen PaliGemma</code>, 13.0M / ~3.3B params) on 6-DoF <code>xArm6</code>.</li>
    </ul>
  </div>
</div>

---

## Ongoing Research & Engineering

- **Small-Data VLA Failure Analysis (2026):** Diagnosing background sensitivity and goal-proximity stopping overshoot on physical hardware and LIBERO / Habitat pilots; studying RL (CS285) and 3D spatial bottlenecks.
- **Serbot 2 + Jetson Orin NX Stack (2025–2026):** Ubuntu/ROS2 driver integration and 10 Hz ZOH control loop on a 3-axis omnidirectional mobile robot.

## Education & Coursework

- **Kangnam University** — B.S. in Artificial Intelligence (Expected Feb. 2027), GPA **4.27 / 4.5**
- **Core Coursework:** AI Mathematics (A+), Engineering Mathematics (A), Applied Statistics (A), Reinforcement Learning (A+), Deep Learning I (A+), AI Algorithm (A+), Natural Language Processing I (A+), Operating Systems (A+), AIoT Software (A+)
- **Self-Study:** UC Berkeley CS285 Deep Reinforcement Learning (started Oct. 2026)

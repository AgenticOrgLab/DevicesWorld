<h1 align="center">DevicesWorld</h1>

<h3 align="center">Benchmarking Cross-Device Agents in Heterogeneous Environments</h3>

<p align="center">
  <a href="https://iclr.cc/Conferences/2027"><img src="https://img.shields.io/badge/ICLR-2027-087F68.svg" alt="Accepted at ICLR 2027"></a>
  <a href="https://arxiv.org/abs/2607.13465"><img src="https://img.shields.io/badge/arXiv-2607.13465-b31b1b.svg" alt="arXiv"></a>
  <a href="https://arxiv.org/pdf/2607.13465"><img src="https://img.shields.io/badge/PDF-Paper-blue.svg" alt="PDF"></a>
  <img src="https://img.shields.io/badge/Benchmark-Coming_Soon-lightgrey.svg" alt="Benchmark coming soon">
</p>

<p align="center">
  <img src="assets/devicesworld_teaser.png" alt="The agent combines a phone calendar and desktop instructions to schedule room preparation in SmartHome, then records and confirms the result.">
</p>

## Overview

Many everyday tasks require coordination across phones, computers, and smart home devices. Yet most executable benchmarks evaluate agents in a single environment. **DevicesWorld** is a benchmark that lets agents interact with Android phones, Linux desktops, and simulated IoT devices through a single interface. It covers 25 applications and 17 website categories (42 in total). Automated checks verify the outcomes of **5,894 executable tasks**, including **5,614 cross-device tasks**.

On the 200 tasks in **DevicesWorld-Lite**, we evaluated 11 models and two agent frameworks. The best of these 13 baselines achieved an end-to-end success rate of **40.00%**, compared with **84.00%** for humans.

To study where coordination breaks down, we split 60 cross-device tasks into 237 single-device subtasks. Three models achieved success rates of **79.75%–90.30%** on these subtasks in isolation. For each model, we then selected the original tasks for which it had passed every subtask independently. Each model still failed at least two-thirds of those tasks end to end (**66.67%–77.78%** across models).

DevicesWorld gives researchers a common benchmark for measuring and closing the gap between operating individual devices and coordinating them to achieve a shared goal.

## News

- **December 2026** — [DevicesWorld](https://arxiv.org/abs/2607.13465) was accepted at **ICLR 2027**.
- **July 16, 2026** — We released the [first preprint](https://arxiv.org/abs/2607.13465v1).

## Citation

```bibtex
@article{devicesworld,
  title   = {DevicesWorld: Benchmarking Cross-Device Agents in Heterogeneous Environments},
  author  = {Li, Huatao and Geng, Xinwei and Wang, Yuheng and Yang, Runde and Chen, Hantao and Bian, Xiaoyu and Li, Zhengyang and Yan, Ge and Yao, Shu and Fan, Jingru and Li, Yutong and Ren, Xuhui and Zhao, Yuanyuan and Huang, Fei and Qian, Chen},
  journal = {arXiv preprint arXiv:2607.13465},
  year    = {2026}
}
```

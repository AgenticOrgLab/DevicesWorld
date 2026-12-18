<h1 align="center">DevicesWorld</h1>

<h3 align="center">Benchmarking Cross-Device Agents in Heterogeneous Environments</h3>

<p align="center">
  <a href="https://iclr.cc/Conferences/2027"><img src="https://img.shields.io/badge/ICLR-2027-087F68.svg" alt="Accepted at ICLR 2027"></a>
  <a href="https://arxiv.org/abs/2607.13465"><img src="https://img.shields.io/badge/arXiv-2607.13465-b31b1b.svg" alt="arXiv"></a>
  <a href="https://arxiv.org/pdf/2607.13465"><img src="https://img.shields.io/badge/PDF-Paper-blue.svg" alt="PDF"></a>
  <img src="https://img.shields.io/badge/Benchmark-Coming_Soon-lightgrey.svg" alt="Benchmark coming soon">
</p>

**DevicesWorld** tests whether agents can complete a single goal across Android phones, Linux desktops, and simulated smart homes. The benchmark contains **5,894 tasks**, including **5,614 cross-device tasks**.

## News

- **December 2026** — [DevicesWorld](https://arxiv.org/abs/2607.13465) was accepted at **ICLR 2027**.
- **July 16, 2026** — We released the [first preprint](https://arxiv.org/abs/2607.13465v1).

## How it works

Suppose a guest arrives at 8:00 pm. The agent finds the arrival time and room preferences on a phone, then reads a rule on a desktop that says preparation must start 25 minutes before arrival. It schedules the lights and air conditioning for **7:35 pm** in SmartHome, saves a record on the desktop, and sends a confirmation from the phone.

<p align="center">
  <img src="assets/devicesworld_teaser.png" alt="The agent combines a phone calendar and desktop instructions to schedule room preparation in SmartHome, then records and confirms the result.">
</p>

Each device has its own state. The agent chooses a device and an action at each step. At the end of a run, automated checks verify the device states and outputs. A task succeeds only if all checks pass.

## Results

We evaluated 13 agent baselines on **DevicesWorld-Lite**, a fixed set of **200 tasks**. Human participants attempted the same tasks.

| Evaluation | Tasks completed | Task success rate |
| --- | ---: | ---: |
| Best agent (GPT-6) | 80 / 200 | 40.00% |
| Human reference | 168 / 200 | 84.00% |

**Can agents put the steps together?** We split 60 cross-device tasks into 237 single-device subtasks and tested three models. Given explicit goals and the necessary starting conditions, the models completed 79.75% to 90.30% of the subtasks in isolation.

For each model, we then selected the tasks for which it had passed every subtask independently. Each model still failed **at least two-thirds** of those tasks end to end.

## Citation

```bibtex
@inproceedings{li2027devicesworld,
  title={{DevicesWorld}: Benchmarking Cross-Device Agents in Heterogeneous Environments},
  author={Huatao Li and Xinwei Geng and Yuheng Wang and Runde Yang and Hantao Chen and Xiaoyu Bian and Zhengyang Li and Ge Yan and Shu Yao and Jingru Fan and Yutong Li and Xuhui Ren and Yuanyuan Zhao and Fei Huang and Chen Qian},
  booktitle={International Conference on Learning Representations (ICLR)},
  year={2027},
  url={https://arxiv.org/abs/2607.13465}
}
```

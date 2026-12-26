<p>
<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="./banner-still.webp">
  <img src="./banner.webp" alt="YOINK Research. Their silicon. Our rules. A used accelerator lies under a lamp. A line goes taut, takes it, and tears the text off the screen with it. YOINK.">
</picture>
</p>

**Independent computing research in Seoul, South Korea.** We write software for hardware on its second career.

## Four used accelerators. One question.

How much of what a chip can do was decided by the people who wrote its software?

We bought four second-hand Kunlun K200s for **less than ₩500,000 total**. Our first experiment is to get the same silicon training a transformer under Linux and rendering a game under Windows.

| Project | What's on the bench |
| :--- | :--- |
| **Y1** | Building the K200 runtime, PyTorch backend and graphics pipeline. |
| **SCAM** | **Software Compute Accelerator Model.** We run PyTorch on virtual cards backed by the CPU to test transfers, tensor lifetimes and backpropagation. Hardware speed remains an open question. |
| **Sovereign Megakernels** | Writing Metal kernels for Korean language models on Apple silicon. We check generated tokens against a reference before comparing speed. |
| **OURS** | *Mixture of Other People's Experts.* A planned study of how much knowledge survives expert pruning and retraining. |

---

<sub>YOINK RESEARCH　 /　 DEPARTMENT OF UNINTENDED APPLICATIONS</sub>

<sub>All trademarks belong to their respective owners. So did the hardware.</sub>

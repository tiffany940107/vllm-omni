# Generated MAGI-2 audio and video samples on eight B200 GPUs

These are synthetic outputs from the same airport prompt. Both include the generated audio. The BF16 output is a generated comparison reference. The two configurations produced visibly different letters on the board and different passenger positions.

| Routed experts | First timed MP4 | Raw records | Generation through decode |
| --- | --- | --- | --- |
| BF16 | [Play or download](bf16/warm1.mp4) | [Requests and rank data](bf16/requests.json) | 31.064 / 31.137 s |
| Video W4A4 and other rows W4A16 | [Play or download](mixed/warm1.mp4) | [Requests and rank data](mixed/requests.json) | 27.929 / 28.153 s |

Prompt used in both runs

> An airport departure board updates above a busy terminal. The letters flip as a boarding announcement echoes through the hall.

- Model `sand-ai/MAGI-2` release BF16 checkpoint. The base weights index SHA-256 was `9a10c0bb5fc9893bfae40dce971632261c4e367a4c229ae6131db92abe13db7c`.
- Batch and concurrency 1, EP8, TP1, Ulysses 8, eager execution, default attention, 16 steps, seed 42, 1280×720, 25 fps, requested four seconds. No Cache-DiT or Sol Attention 2.
- Each video has 102 frames (4.080 s) and stereo AAC at 44.1 kHz. Decoded audio lasts 4.086 s in each case, within one video frame. The output hashes match across warmup and both timed requests within each profile.
- The worker used vLLM-Omni release image `b2c3ad414`, PyTorch 2.14.0+cu132, vLLM 0.35.0, FlashInfer 0.7.6.post1 with the [multi-head MoE overlay](https://github.com/flashinfer-ai/flashinfer/commit/09d7b8cda95d53a1cdbcbba37bad7186979c3125). The [adapter sources and benchmark instructions](https://github.com/tiffany940107/vllm-omni/tree/f13283ee23fec7b5b10bc7e939208f70141c8b1e/benchmarks/diffusion/magi2_flashinfer) describe the backport to that image. The recorded run used the CUDA peak-memory and sync APIs before the benchmark switched those calls to torch.accelerator.
- [Timing summary](comparison.json) and [decoded luma and audio measurements](quality.json). File references in the latter are relative to this directory. For luma PSNR, pool squared differences across all decoded frames and use peak 255. SSIM is the mean luma SSIM. This single sample cannot establish perceptual parity or separate the effect of protecting non-video activations from changing expert precision.

From the checkout containing the benchmark, set `ARTIFACTS` to this directory and run the verifier.

```bash
python3 benchmarks/diffusion/magi2_flashinfer/summarize.py "$ARTIFACTS/bf16" "$ARTIFACTS/mixed"
```

# Week 18 (30.11-6.12.2026)

## I learned:

- how to profile my renderer with NVIDIA Nsight Graphics (OpenGL Frame Debugger). I labelled each render pass with OpenGL debug groups (`glPushDebugGroup` / `glPopDebugGroup`), so Nsight shows the GPU time of every pass by name.

- that the number of draw calls doesn't tell how expensive a pass is. The backpack has many draw calls but took only 0.15 ms, while the bloom blur took 1.31 ms (about 40 % of the GPU frame).

- how to optimize the bloom blur. It ran 10 Gaussian blur passes at full resolution, so I moved it to half resolution. Since the time dropped with the pixel count, the pass was limited by memory bandwidth, not by the shader math.

| | Before | After |
|---|---|---|
| Bloom blur | 1.31 ms | 0.26 ms |
| GPU frame time | 3.07 ms | 2.29 ms |

*Measured on an RTX 4060 Laptop GPU, Release build, vsync off.*

## I struggled:

- with finding a Nsight tool that works with OpenGL. GPU Trace only supports D3D12 and Vulkan, the Range Profiler has been removed and the Shader Profiler gave a permission error. So I confirmed the bottleneck with an experiment instead: change one thing and measure again.

## Thoughts:

- I mentioned Nsight already in week 15 as something to try in the final stages, so it was nice to finally use it on the finished scene.

# Window animation diagnostic

A plain TSX root with three buttons and one native translateX spring. No application components or business data.

`before.png` is the unchanged runtime at 171 ms after requesting movement. `after.png` is the same scene with the window-root visibility patch at 174 ms. The gray pill starts at center x=319.5 points and moves toward x=235 points. PNGs are unedited offscreen readbacks at scale 2.

`samples.json` contains all samples in the first 650 ms, including duplicate positions. TestPlatform display callbacks are simulated; the spring uses real elapsed time. Readback and logging add overhead. These samples diagnose missing frame requests; they do not establish production FPS or input latency.

Environment: macOS arm64, NSH 0.10.1, GPUI Fast 0.1.23. The same scheduling regression fails on upstream main before the source patch and passes afterwards.

# Preface

Use this guide when changing or debugging Wayland screencopy and Robot image matching.

IMPORTANT: Read the `.kb/agents.md` file.

# Concepts

## Buffers and frame delivery

[ScreencopyTracker](../screencopy_tracker.py) creates its shared buffer with `memfd_create`, then passes the descriptor to `wl_shm.create_pool`.
A named `/dev/shm` buffer caused an AppArmor
`file_receive` denial when passed to the confined Mir test server in an unprivileged Workshop container; the client reported invalid arguments for `wl_shm.create_pool`.
Preserve anonymous shared memory rather than weakening confinement to work around that failure.

The first request uses `copy`; subsequent requests use `copy_with_damage` and may wait until the output is damaged.
`wait_for_frame(after)` waits for a strictly newer frame count; a caller can still read the last captured buffer while no new frame arrives.
[WaylandClient](../wayland_client.py) dispatches events when the display socket is readable.

## Robot matching and verification

[Screencopy.py](../../tests/robot/platforms/wayland/Screencopy.py) checks each new frame at most once while waiting for a match.
Waiting for frame delivery also yields to the event loop, so Wayland events can be dispatched.
A zero-timeout match checks the current frame once: it raises `ImageNotFoundError` if the template is absent,
or `TimeoutError` if no frame is available.
A positive timeout with an inspected but unmatched frame raises `ImageNotFoundError` even if no further frame arrives.

The focused tests are `tests/test_tests.py -k ScreencopyTracker` from `mir-ci/mir_ci`.
The real-compositor `tests/test_screencopy_bandwidth.py::TestScreencopyBandwidth::test_frame_changes_when_app_appears` checks that buffer pixels
change when an application appears.
Tests that import the Robot image library may skip if its dependencies are not installed.

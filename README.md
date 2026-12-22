# Warmcore Tech Documentation

Public developer documentation for the two independent Xiaoling SDK previews.

- **Xiaoling X3 SDK** — RDK X3 Head 2.0 V1.0.2, Python package `warmcore-xiaoling-sdk` (`warmcore_xiaoling`), currently `0.6.0a1`.
- **Xiaoling S100 SDK** — RDK S100 / ROS 2 Humble technical baseline, Python package `xiaoling-s100-sdk` (`xiaoling_s100`), currently `0.1.0a1`. Pro / Ultra hardware assignments require device-specific confirmation.

These are separate SDKs with separate private source repositories. This public repository contains approved developer-facing documentation only—not private SDK source, vendor handbooks, firmware, vendor message definitions, secrets, or calibration files.

## Documentation

- [X3 overview](en/xiaoling-x3/v1/overview.mdx)
- [S100 overview](en/xiaoling-s100/v1/overview.mdx)

The documentation is built using [Mintlify](https://mintlify.com). See `docs.json` for navigation and configuration.

English is the first published language. Traditional Chinese, Simplified Chinese, Japanese, Korean, and French are planned. Translation work must preserve technical identifiers and be reviewed before publishing.

## Engineering status

X3 `0.6.0a1` targets RDK X3 Head 2.0 V1.0.2. CI passed on Python 3.8, 3.10 and 3.12, including unit tests, local WebSocket and HTTP loopback, package build and wheel installation. A ROS 2 Humble container passed SDK imports and read-only graph diagnostics with no remote robot connected. Confirm the ROS distribution on the delivered unit.

S100 `0.1.0a1` targets RDK S100 with a ROS 2 Humble baseline. Python 3.10 CI passed on Windows and Ubuntu 22.04, including unit tests, local HTTP and WebSocket loopback, and installation of the wheel and source distribution. The tests cover selected discovery, event, PCM frame and dialogue paths. The target Humble runtime is still pending confirmation.

Engineering acceptance records are still needed for the delivered board, firmware and options, including live external AI, microphone capture, audible playback and lip sync, camera and tracking, and physical ROS 2 control. Both Python packages are alpha previews.

S100 `sdk.head.move()`, `sdk.eyes.move()` and `sdk.mouth.move()` raise `MotionDisabled` in `0.1.0a1`. The device software V1.1.0 guide documents Live Link Face and custom voice integration for compatible units. Those device paths have their own acceptance scope.

The `v1` URL folder represents a documentation generation, not a stable 1.0 SDK release.

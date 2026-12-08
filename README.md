# Whisper Vulkan for Home Assistant

Experimental Home Assistant App for local English speech recognition using upstream whisper.cpp and Mesa Vulkan. Target hardware: AMD Ryzen 7 4800U integrated graphics (PCI 1002:1636), amdgpu, HAOS generic-x86-64. This is an App repository, not a fork of the inference engine. Piper remains a separate text-to-speech App.

## Status

Initial implementation. Hardware visibility was reported by the owner; Vulkan inference, latency, HAOS installation, and AppArmor compatibility have **not yet been verified on the target**. A CI build does not establish hardware support. Do not replace your working voice pipeline until acceptance testing passes.

## Install for testing

Add `https://github.com/trooperthorn/ha_app_whisper_vulkan` under Settings → Apps → App store → Repositories. Enable advanced mode in your Home Assistant profile to see experimental Apps. Install **Whisper Vulkan**. This initial version builds locally; allow time for C++ compilation. No prebuilt image or release is promised yet.

Start with the default `small.en`, English, Vulkan, four threads and beam size five. The model downloads from Hugging Face on first start and stays in `/data/models`; cached models are reused without online checks. Set `download_model: false` to prevent new downloads. Model files are included in backups in this initial version.

After the logs report readiness, add the **Wyoming Protocol** integration manually with the App hostname shown on its Info page (typically `<repository-prefix>-whisper-vulkan`, using hyphens), port `10300`. Host port publishing is disabled by default; internal App networking works without it. Select this service in a separate Assist pipeline and select your existing Piper for speech output. Automatic discovery is not implemented yet.

## Configuration

| Option | Default | Meaning |
|---|---|---|
| model | small.en | tiny.en, base.en, or small.en |
| language | en | English only in this initial version |
| backend | vulkan | Vulkan preflight required, or explicit cpu mode |
| threads | 4 | 1–16 CPU threads; leave capacity for other Apps |
| beam_size | 5 | 1–10; lower may trade accuracy for latency |
| download_model | true | Allow initial download if model is missing |

The CPU mode passes `--no-gpu`. Vulkan mode requires an AMD device in `vulkaninfo --summary`. Preflight alone is not proof of inference offload: inspect whisper.cpp startup logs and benchmark both modes. Automatic fallback is intentionally absent so a GPU failure stays visible.

## Design and boundaries

The model stays loaded in a loopback-only whisper.cpp HTTP server. A Wyoming bridge accepts 16 kHz, 16-bit mono PCM, caps each recording at 60 seconds, serializes inference and returns errors for failed requests. No recordings are saved and the bridge does not log transcripts. The upstream engine's logging must also be reviewed during hardware validation. Speech requests use loopback only; model provisioning uses HTTPS.

GPU access uses Home Assistant's `video: true`; no host network, Docker socket, full access, kernel module privileges, or Supervisor token is requested. Default AppArmor remains enabled. The HTTP engine is not exposed outside the container. Do not expose Wyoming directly to the internet: the protocol endpoint has no authentication.

## Supervisor 2026.12 reduced default capabilities

Supervisor 2026.12 stops granting `NET_RAW`, `MKNOD`, `AUDIT_WRITE` and `SETFCAP` to App containers on new installations unless the App lists them in `privileged`, and applies that to all installations no later than Supervisor 2027.05 ([Apps will lose four default Linux capabilities](https://contributors.home-assistant.io/blog/2026/11/06/apps-fewer-default-capabilities/), 2026-11-06). This App requests none of them and `config.yaml` is unchanged: the audit of 2026-12-06 found nothing that needs one, so the security rating does not change either.

This App ships no `apparmor.txt`, so it runs under Docker's default AppArmor profile and no profile rule backs this audit; the evidence is the App's own code. The start-up steps that need privileges keep working, because they use capabilities that stay in the default set: `os.chown` on the cache folder needs `CHOWN`, and starting the engine as uid and gid 65534 with the render-node groups needs `SETUID` and `SETGID` (`app.py` lines 77 to 79).

| Capability | Result | Evidence |
|---|---|---|
| `NET_RAW` | Not needed | Every socket is TCP: the Wyoming listener on `0.0.0.0:10300` (`bridge.py` line 100), the engine on loopback `127.0.0.1:8080` (`app.py` lines 54 to 55, its health check on line 91, `bridge.py` lines 69 to 73) and the model download over HTTPS (`app.py` line 42). There is no raw or packet socket, ICMP or `ping` anywhere in the App, and the runtime image installs no ping tool (`Dockerfile` line 8). |
| `MKNOD` | Not needed | GPU access comes from `video: true` (`config.yaml` line 11). The App only lists the `/dev/dri/renderD*` nodes it is given (`app.py` lines 64 and 78) and creates none; there is no `mknod` in the Dockerfile or the Python. |
| `AUDIT_WRITE` | Not needed | No `sshd`, PAM, `su` or `login`. The engine is started unprivileged through `asyncio.create_subprocess_exec` with `user`, `group` and `extra_groups` (`app.py` line 79), which Python's `subprocess` applies with `setgroups`, `setregid` and `setreuid` in the child, not through PAM. |
| `SETFCAP` | Not needed | No `setcap` and no `libcap2-bin`. The runtime stage installs `python3`, `python3-venv`, `ca-certificates`, `libgomp1`, `libvulkan1`, `mesa-vulkan-drivers` and `vulkan-tools` (`Dockerfile` line 8) and the pinned `wyoming` and `httpx` (`Dockerfile` line 13, `requirements.txt` lines 1 to 2), all at build time; nothing is installed while the App runs. |

The multicast plugin deprecation ([The multicast plugin is being deprecated](https://contributors.home-assistant.io/blog/2026/11/17/multicast-plugin-deprecation/), 2026-11-17) does not apply. `config.yaml` sets no `host_network`, so the App is on the internal network, and it neither browses nor announces anything over mDNS, SSDP or multicast: the Wyoming integration is added by hand with the App hostname, and the App imports only the `asr`, `audio`, `event`, `info` and `server` modules of `wyoming` (`bridge.py` lines 10 to 14), none for discovery. If automatic discovery is added later, a Supervisor discovery message (`discovery:` in `config.yaml` and `POST /discovery`) is an API call and needs no host network, while announcing over mDNS from the internal network would need `host_network: true`.

Not verified. The audit read the source; it did not inspect the built image for file capabilities (a binary carrying `cap_net_raw+ep` fails to execute once `NET_RAW` is outside the bounding set), and `getcap` is not in the image. None is expected on `python3`, `whisper-server` or `vulkaninfo`, the programs the App runs. The upstream whisper.cpp server source at the pinned commit was not read either; the App starts it only as an HTTP server on loopback. The device test below settles both. It has not been run; it belongs with step 2 of the acceptance plan, on the same install.

Device test, from the 2026-11-06 post (Supervisor 2026.09.3 or newer, `ha` CLI 5.1.0 or newer):

1. Turn on both flags, then confirm them with `ha supervisor info`:

   ```shell
   ha supervisor options \
     --feature-flag app_drop_net_raw=true \
     --feature-flag app_reduced_capabilities=true
   ```

2. Restart the App, so its container is recreated.
3. In the container, run `grep CapBnd /proc/1/status`. Bits 13 (`NET_RAW`), 27 (`MKNOD`), 29 (`AUDIT_WRITE`) and 31 (`SETFCAP`) must be clear. The App requests nothing in `privileged`, so the value should be the post's `00000000000405fb`.
4. With `backend: vulkan`, confirm that the log shows the Vulkan preflight with the AMD device and then readiness (`app.py` lines 68 and 99), run one transcription through the Wyoming integration, and watch the App log for `Operation not permitted`.
5. To go back, set both flags to `false` and restart the App.

Revisit if the device test logs `Operation not permitted` from a call that is confirmed to need one of the four, or if a change adds network discovery, a package install at run time, or an SSH server.

## Acceptance plan

1. Build image and run protocol tests in CI.
2. Install on HAOS 18.1; verify startup under AppArmor and AMD device enumeration.
3. Confirm engine logs identify Vulkan GPU use; successful device enumeration alone is insufficient.
4. Transcribe identical recordings in CPU and Vulkan modes with small.en, four threads and beam five. Record cold/warm timings, accuracy, RAM, and errors. Compare existing Faster Whisper separately since engines differ.
5. Verify real Assist → transcription → action → Piper response, restart, cached offline startup, malformed/oversized input, and recovery after child failure.
6. Check kiosk/video playback and other existing services under concurrent load.
7. Publish a prebuilt version only after build and smoke checks; label hardware support verified only after target results are captured.

## Upstream

- whisper.cpp v1.9.4, pinned commit `927cfce34f31707e17f2bff35c349632fb9e2c3a`: https://github.com/ggml-org/whisper.cpp
- Wyoming protocol library 1.10.2: https://github.com/OHF-Voice/wyoming
- Home Assistant App configuration: https://developers.home-assistant.io/docs/apps/configuration/

Whisper.cpp and Wyoming retain their respective upstream licenses. The original App code is MIT licensed. Model weights and distribution licenses remain upstream.

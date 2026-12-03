# Voicebox ARM64 CUDA container

> [!WARNING]
> **Retired and unsupported.** This packaging no longer receives releases or security updates. Existing images are retained for existing installs, not recommended for new deployments. For new browser-based voice work, see the [VoiceStudio ARM64 CUDA stack](https://github.com/MichaelSchmidle/stacksmith/tree/main/voicestudio-cuda-arm64). This notice does not apply to upstream Voicebox.

Thin packaging of [Voicebox](https://github.com/jamiepine/voicebox) stable releases for Linux ARM64 CUDA. Upstream application source stays unchanged; this is not an application fork. Deployment is separate from image publication.

**Stable image published: `ghcr.io/michaelschmidle/voicebox-container:v0.5.0-r4`.** The [2026-09-22 promotion](https://github.com/MichaelSchmidle/voicebox-container/actions/runs/35751664330) set `v0.5.0-r4` and `latest` to OCI index digest `sha256:a6f581f66302261115b588527921ab3f21ce60e78ff57c2987f00dc7569b41f5` (packaging commit `dd798938c1738cefdfe0dbb3fbed640d4f5406a7`). Prefer the versioned tag or exact digest for traceability; `latest` is mutable.

The [exact-registry-digest evidence and independent publication approval](https://github.com/MichaelSchmidle/voicebox-container/issues/3) cover NVIDIA GB10 CUDA execution, health and Qwen CustomVoice synthesis for upstream v0.5.0. Publication accepts the disclosed inherited vulnerabilities, not a deployment or a vulnerability-free image. Other engines and production migrations remain untested. See [validation history and limits](docs/LOCAL_VALIDATION.md) and [security findings/disposition](docs/SECURITY_STATUS.md).

## Build and test locally

Requires an ARM64 Docker host, NVIDIA GPU/driver and NVIDIA Container Toolkit for GPU use. Python 3.12, torch/torchaudio 2.10.0 CUDA 13 and base digests are pinned. The build downloads upstream source and dependencies; model weights are downloaded at runtime, not distributed in the image.

**Voicebox 0.7.0 engine limitation:** The upstream UI can offer OmniVoice, but this image does not include that engine. Select a different engine; Qwen CustomVoice is the reference path for GPU validation.

```sh
docker build -t voicebox-container:local .
docker run --rm --gpus all --name voicebox-test \
  --memory=12g --memory-swap=12g --cpus=4 \
  -p 127.0.0.1:17495:17493 voicebox-container:local
```

This example uses disposable container storage. Open http://127.0.0.1:17495. Runtime user is 10001:10001; persistent application/model data belongs at `/app/data` with compatible ownership. Do not attach existing production storage merely to test a new release. Source licensing is retained at `/usr/share/licenses/voicebox/LICENSE`; dependencies and downloaded models have their own licenses.

## Historical release model

- Discover newer stable upstream releases into reviewable pin-update PRs, not arbitrary upstream main. Discovery does not infer new dependency locks or source checksums; those require review.
- Build reviewed candidates on native hosted ARM64 runners with SBOM, provenance and mandatory vulnerability evidence.
- Promote the exact tested registry digest to immutable `vVERSION-rREVISION` and mutable `latest` only after GPU/synthesis validation and independent security disposition approval. No deployment occurs.
- Inherited vulnerabilities were disclosed. Image availability does not mean an existing deployment is safe.

Scheduled upstream discovery is disabled. The [release automation record](docs/RELEASE_AUTOMATION.md) documents how discovery, candidate builds and promotion previously worked and what was verified. The `0.7.0-r1` candidate [was not promoted](https://github.com/MichaelSchmidle/voicebox-container/issues/10).

Pinned inputs improve traceability; this build does **not** yet promise bit-for-bit reproducibility: apt repositories, frontend dependency resolution, source-package build dependencies and runtime model revisions remain moving inputs. The source archive checksum currently fails closed on unreviewed upstream changes.

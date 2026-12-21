# Run the Audio worker

[Overview](../README.md) · [Standalone](https://github.com/tileforge/octoconv/blob/main/deploy/standalone/README.md) · [Remote enrollment](https://github.com/tileforge/octoconv/blob/main/deploy/standalone/REMOTE.md)

## Installation

In an [OctoConv Standalone](https://github.com/tileforge/octoconv/blob/main/deploy/standalone/README.md) checkout, add `audio` to
`COMPOSE_PROFILES` in `deploy/standalone/.env`. Keep any existing profiles.
Run `docker compose up -d --build` from `deploy/standalone`. The stack configures
the worker certificate and manifest. Use a Linux host or VM with Landlock.

For a remote instance, select `audio` in `REMOTE_WORKERS` and use
`octoconv worker token create --type audio` on the issuer. Follow the linked
enrollment guide for fingerprint verification, key renewal and revocation.

## Build from source

To build this worker separately, switch to the root of the
`octoconv-worker-audio` checkout. Use its [Dockerfile](../Dockerfile).

```bash
docker build -t octoconv-audio-worker .
```

The [manifest](../schema/manifest-audio-convert.json) declares `octoconv.convert.audio`
version 1. Core must approve it before the worker can receive jobs.

## Runtime requirements

`ffmpeg` and `whisper-cli` must be on `PATH`. The model file defaults to
`/models/ggml-base.bin`. `AUDIO_MODEL_PATH` overrides that path. `AUDIO_THREADS`
overrides the thread count passed to `whisper-cli`. The process applies Landlock
and refuses to start when Landlock is unavailable. `AUDIO_SANDBOX_DISABLED=true`
is the only switch that runs the engines without the ruleset.

With the sandbox enabled, the engine gets a write grant for the job
directory. Read-only paths are `/lib`, `/usr/lib`, `/usr/local/lib`,
`/etc/ld.so.cache`, `/proc/cpuinfo`, `/sys/devices/system/cpu/online`,
`/sys/devices/system/cpu/possible`, the `ffmpeg`, `ffprobe`, and `whisper-cli`
binaries, and the model file. This process does not call `ffprobe`.

On 2026-11-18 the local image `octoconv-audio:confinement-measure`
`sha256:9eff16a2e4745b7c780f19957fc9607242b630d2742f15bbfa676229d80f2634`,
linux/arm64, OrbStack kernel 7.2.12, ffmpeg 5.1.9-0+deb12u1, whisper.cpp 1.9.1,
logged `audio sandbox proven` with a 32078-byte normalized WAV and a 532-byte
transcript, and wrote no output for the same bytes outside every grant.

## Manual configuration

Use direct file access (`WORKER_FILE_ACCESS=direct` on Core). Provide
signed HTTPS links that work without redirects. File downloads and uploads
carry no session or attempt token, so a gateway that requires those tokens
cannot serve this worker.

The worker needs a writable job directory under `TMPDIR` or, by default,
`/tmp`.

Only sandboxed startup requires the worker account to create a test
directory in `/var/tmp`. This check runs before the connection to Core.

With the sandbox enabled, Landlock ABI 1 and 2 cannot restrict file
truncation. In every mode, use filesystem permissions to protect files
outside the job directory from modification by the worker account.

Run the commands below from the `octoconv-worker-audio` root with Go 1.27.3 or later.
Use one approved worker UUID and one matching manifest per process.
Mount credentials read-only. The certificate's worker UUID must match
the approved identity, and the manifest must match the approved bytes.

```bash
go build -o ./bin/audio-worker ./cmd/audio-worker
export AUDIO_PROTOCOL_CORE_URL='https://workers.example.org:8443'
export AUDIO_PROTOCOL_CLIENT_CERT=/identity/public.crt
export AUDIO_PROTOCOL_CLIENT_KEY=/identity/private.key
export AUDIO_PROTOCOL_CLIENT_CA=/identity/ca.crt
export AUDIO_PROTOCOL_WORKER_ID="$(cat /identity/worker.id)"
export AUDIO_PROTOCOL_MANIFEST_PATH=schema/manifest-audio-convert.json
./bin/audio-worker
```

Replace the example Core hostname with your installation's DNS name.
Leave `AUDIO_WORKER_CONCURRENCY` unset or set it to `1`.
The worker refuses to start with `DATABASE_URL` or `REDIS_ADDR` set.
It pulls one job at a time over [Worker Protocol v2](https://github.com/tileforge/octoconv/blob/main/docs/WORKER-PROTOCOL.md).
The route prefix remains `/worker/v1/`.

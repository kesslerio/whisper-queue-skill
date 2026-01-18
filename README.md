# Whisper Queue - Sequential Audio Transcription

A simple wrapper around OpenAI Whisper that ensures transcriptions run sequentially (never parallel) with automatic model selection based on file size.

## Problem

Multiple parallel Whisper processes compete for CPU resources, causing:
- All transcriptions become slow (20-30+ minutes instead of 2-10 minutes)
- Unpredictable completion times
- Resource exhaustion on CPU-only systems

## Solution

`whisper-queue` uses a lock-file mechanism to ensure only **one** Whisper process runs at a time, with automatic model selection optimized for speed vs. accuracy tradeoff.

## Features

- ✅ **Sequential Processing** - Queue-based execution with automatic waiting
- ✅ **Automatic Model Selection** - Chooses `medium` or `small` based on file size
- ✅ **Logging** - Full transcription history in `/tmp/whisper-queue.log`
- ✅ **Timeout Protection** - Fails gracefully after 10 minutes of waiting
- ✅ **Override Support** - Can force specific models with `--model` flag

## Installation

```bash
# Copy the script
curl -o ~/.local/bin/whisper-queue https://raw.githubusercontent.com/[USER]/whisper-queue-skill/main/whisper-queue
chmod +x ~/.local/bin/whisper-queue

# Requires OpenAI Whisper
pip install openai-whisper
```

## Usage

```bash
# Automatic model selection (based on file size)
whisper-queue audio.ogg --output_format txt --output_dir /tmp

# Force specific model
whisper-queue audio.ogg --model medium --output_format txt --output_dir /tmp
```

## How It Works

### Automatic Model Selection (100KB Threshold)

Based on empirical testing:

| File Size | Model | Expected Time | Rationale |
|-----------|-------|---------------|-----------|
| < 100KB | `medium` | 5-8 minutes | Short audio (~1 min), better accuracy worth the wait |
| ≥ 100KB | `small` | 5-10 minutes | Long audio (≥2 min), 4x faster with 95% accuracy |

**Data (Single Process):**
- 28KB file → medium → 2 minutes
- 116KB file → small → 9-10 minutes (would be 36-40 min with medium)
- 128KB file → small → 6-8 minutes (would be 24-32 min with medium)

### Sequential Queue

Uses lock-file (`/tmp/whisper-queue.lock`) to prevent parallel execution:

1. Process checks for lock
2. If locked, waits (logs to `/tmp/whisper-queue.log`)
3. When available, acquires lock
4. Runs transcription
5. Releases lock on completion

## Logs

Check `/tmp/whisper-queue.log` for:
- Model selection decisions
- Wait times (when queue is busy)
- Transcription durations
- Errors

```bash
tail -f /tmp/whisper-queue.log
```

## Override Model Selection

```bash
# Force small model (even for short audio)
whisper-queue audio.ogg --model small --output_format txt --output_dir /tmp

# Force medium model (even for long audio)
whisper-queue audio.ogg --model medium --output_format txt --output_dir /tmp
```

## License

MIT

## Credits

Created for use with [Clawdbot](https://github.com/cktang88/clawdbot) AI agent framework.

# ProffieOS Timeline Logger and Video Workflow Automation

This repository documents an actively developed private implementation. The complete source code is not currently distributed. Materials here are provided to demonstrate the design process, architecture, testing methodology, and project progress.

Created and directed by Jacob Vargas.

## Overview

This project explores a creator-focused logging workflow for ProffieOS. The goal is to make lightsaber video editing easier by recording which audio events were selected during a performance and when they occurred.

## Problem

Lightsaber firmware selects sounds dynamically: ignition, hum, swings, clashes, smooth swing layers, retraction, and other effects. For video editing, a creator may want to reconstruct or align those sounds in a timeline after filming.

A simple recording does not reveal which source WAV files were selected or when they started. This project investigates a structured logging workflow for take-based editing.

## My Role

I defined the video-editing workflow, identified the need for exact WAV path capture, tested the system on hardware, reported failures such as lag and missing logs, made product decisions, and guided AI-assisted debugging.

I did not create ProffieOS. This project is a private experimental modification and workflow built around the ProffieOS ecosystem.

## Human-AI Collaboration

ChatGPT, Codex, Gemini, and related AI tools helped inspect the ProffieOS audio pipeline, reason about SD-card safety, implement private prototypes, analyze audio underflows, and draft documentation.

My role was to define what the tool should do for creators, verify behavior on hardware, reject unreliable approaches, and decide which workflow was acceptable.

## Original Contribution

The original contribution is the creator workflow and private integration design:

- take-based logging concept
- exact audio file path capture
- distinction between boot activity and usable video takes
- optional creator mode
- non-blocking logging priority
- PC-side export workflow
- investigation of playback start/stop timing for long smooth swing files

## Current Status

Private prototype tested with real saber takes. Exact WAV path logging and take-based CSV output worked in testing. Playback duration logging is newer and should be treated as experimental until more hardware testing is completed.

## What Remains Private

- firmware implementation
- exact hooks into the audio pipeline
- complete PC exporter source
- real CSV logs
- WAV files and commercial fonts
- local paths and personal metadata

See [PROJECT_STATUS.md](PROJECT_STATUS.md) and [NOTICE.md](NOTICE.md).

# Development Process

## Initial Version

The first idea was simple: log the exact WAV file path when ProffieOS selected a sound.

## Reliability Iteration

Direct logging from the audio path caused unacceptable behavior during early testing. The architecture was revised toward lightweight event capture and deferred writing.

## Creator Workflow Iteration

The workflow moved from one continuous log file toward take-based logging, because filming usually happens in repeated attempts:

1. start camera
2. prepare
3. ignite saber
4. perform
5. retract saber
6. decide if the take is usable

## Duration Investigation

Short swing files are relatively straightforward. Long smooth swing layers are harder because the firmware may use only part of a WAV, shape volume, fade, loop, or replace playback. This led to an experimental START/STOP event format.

## AI Collaboration

AI tools helped inspect the audio system, compare logging strategies, identify underflow risks, and draft safer documentation. Human testing determined whether the behavior was acceptable.


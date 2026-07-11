# Challenges and Lessons

## Challenge: SD Writes and Audio Timing

Writing to SD from the wrong place can interfere with audio playback. The project shifted toward queuing lightweight events in memory and writing later.

## Challenge: Long Smooth Swing Files

Some audio files are not short one-shot effects. Long smooth swing layers may be started, faded, looped, or volume-shaped. A simple start timestamp is not enough for perfect timeline reconstruction.

## Challenge: Creator Usability

A logger that records everything all the time is not ideal. A creator needs take-based files and optional recording so practice sessions do not create noise.

## Lesson

The best workflow is not just technically correct. It must match how a creator actually films, repeats, rejects, and saves takes.


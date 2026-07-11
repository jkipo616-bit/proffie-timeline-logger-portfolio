# Testing Methodology

## Hardware Tests

Testing focused on whether logging interfered with normal saber behavior.

Observed test categories:

- creator mode off
- creator mode on
- ignition
- smooth swings
- normal swings
- retraction
- repeated takes
- PC export workflow

## Reliability Criteria

- Saber should remain responsive.
- Audio should not distort or lag noticeably.
- CSV should capture exact selected paths.
- Take files should not overwrite previous takes unintentionally.
- Exported assets should be copied, not moved or modified.

## Evidence Level

Exact path logging and take-based output were tested. Duration capture is documented as experimental pending more physical testing.


# D3. Test on all three operating systems

Status: Decided, and amended by D29.

Every change to the code that loads or calls the driver manager is tested on Windows, macOS and Linux.

## Reason

The point of the project is that one code base behaves the same on all three. A test on Linux alone cannot show that. The faults that matter here appear on one system and not another. Examples are a wrong calling convention and a wrong `SQLWCHAR` size.

## Consequence

The unit tests in CI run on `ubuntu-latest`, `macos-15-intel` and `windows-latest`. The integration jobs run on each system too, with the databases that its runner can hold. D13 and D21 say which. The macOS jobs are in a workflow of their own, which does not run on a push (D29).

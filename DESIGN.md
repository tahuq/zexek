# zexek design notes

These design notes explain why zexek keeps its recurrence trace report sorted, small and free of runtime dependencies.

Goal: recurrence trace for calendar files. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- VTIMEZONE blocks can disagree with the current IANA rules, so this case is handled explicitly.

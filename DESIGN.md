# rikab design notes

These design notes explain why rikab keeps its form audit report sorted, small and free of runtime dependencies.

Goal: form audit for HTML pages. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Relative links resolve against the base element when one is present, so this case is handled explicitly.

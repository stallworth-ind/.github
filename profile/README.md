## Projects

### Public

- [Perch](https://stallworth-ind.github.io/perch/) — A Windows desktop workspace that organizes running apps into a customizable layout, with expandable panels, saved layouts, and process and network diagnostics.

  Tabs can be rearranged to suit the workspace. Perch is a working prototype. The demo shows the current state of development, including rough edges in menus, panel labels, and layout that are still being refined. Roost brings process and network diagnostics, Authenticator, and a Terminal pane into the workspace. Git Bash is used in the demo, but the Terminal pane accepts a running application rather than requiring a particular shell; users can bring PowerShell or another preferred terminal.

  Future CodeViz integration is a candidate for the first full Perch release and is outside the demo release scope. This would extend CodeViz beyond Python with C# and C parsers feeding its shared graph and visualization model, using Perch as a real project for tracing relationships from the desktop UI through the managed code into Roost's native backend. The goal is to publish an architecture map alongside Perch to help users and contributors understand how the application fits together; this capability is not implemented yet.

  The broader goal is to explain and visualize the intersections between Stallworth projects: where they integrate, what each contributes, and how code, reports, and build outputs move between them. Perch and Roost would provide a concrete starting point for CodeViz to show those connections, making the shared tooling and the effect of changes across project boundaries easier to understand.

- [Stallworth Public](https://stallworth-ind.github.io/stallworth-public/) -- [N-Queens v0.2.3 pre-release](https://github.com/stallworth-ind/stallworth-public/releases/tag/stallworth-nqueens-v0.2.3) — A standalone N-Queens example extracted from AlgoBox for demonstration purposes.

### Private

The following repositories support ongoing development. Source access is private.

- **AlgoBox** — A Python experimental laboratory exploring how algorithm design, implementation strategy, and execution environments affect behavior and performance.
- **DevTools** — Developer tooling for Python environment management, project analysis, testing, auditing, and report generation.
- **CodeViz** — Interactive architecture reports for exploring Python code structure and relationships.
- **Report Foundation** — Shared HTML report layouts, header rendering, and theme primitives.
- **Image Foundation** — An image tooling prototype being introduced into Stallworth Workbench.
- **TaskTracker** — Sprint planning, task capture, and uploading tasks to GitHub Issues.
- **Pipelines** — CI/CD configuration.
- **Design Notes** — Design notes and architectural reasoning.
- **Stallworth Configs** — Configuration overrides and local testing support.
- **AlgoBox Public** — Reports and documentation produced by AlgoBox. Despite its name, this repository is currently private.

# Git Workflow & Repository Management Project

## Overview

This project demonstrates practical understanding of core Git concepts including repository initialization, branching, cloning, working with remotes, handling divergent branches, and using bare repositories to simulate a shared remote environment.

The goal was not only to execute Git commands, but to understand how distributed version control works in real-world collaboration scenarios.

---

## Objectives

- Initialize and manage Git repositories
- Create and work with branches
- Simulate collaboration using cloned repositories
- Create and use a bare repository as a shared remote
- Push and pull changes between repositories
- Resolve divergent branches
- Understand tracking branches and upstream configuration
- Structure a project using Git submodules

---

## Repository Structure

This repository (`work`) serves as the project wrapper and documentation hub.

```
work/
├── README.md
└── hello/ (Git submodule)

```

### hello/ (Submodule)

The `hello` directory is included as a **Git submodule**.

It contains:
- The complete commit history of the exercise
- All source files required for the project
- Demonstrations of branching, merging, and remote interaction

The submodule structure was intentionally used to:
- Preserve independent commit history
- Demonstrate understanding of modular repository design
- Reflect real-world dependency management practices

---

## Local Practice Repositories (Ignored)

During the project, additional repositories were created locally to simulate collaboration:

- `cloned_hello/` — A cloned working repository used to simulate a second developer
- `hello.git/` — A bare repository used as a shared remote

These were intentionally excluded from version control using `.gitignore` because they were:

- Infrastructure for learning
- Not part of the final deliverable
- Intended only to simulate real-world Git workflows

This mirrors how production environments separate project code from server infrastructure.

---

## Key Concepts Practiced

- Distributed version control model
- Remote repositories and upstream tracking
- Bare repositories vs working repositories
- Pull strategies (merge vs rebase)
- Handling divergent branches
- Submodules for modular repository architecture
- Ignoring non-project directories properly

---

## Documentation

For a complete step-by-step breakdown of the Git workflow, including repository setup, bare repository configuration, cloning, remote management, and handling divergent branches, please refer to the documentation inside the `hello` repository.

```
hello/docs/git-workflow.md
```

This includes command logs and explanations of each stage of the process.

---

## Conclusion

This project goes beyond basic Git usage and demonstrates practical understanding of:

- How collaboration works in distributed systems
- How shared remotes function internally
- How to structure repositories cleanly
- How to separate infrastructure from deliverables

The structure and documentation reflect both technical execution and architectural awareness.
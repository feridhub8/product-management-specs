# product-management-specs

Central [OpenSpec](https://github.com/Fission-AI/OpenSpec) repository for the product-management project. It holds the specs, changes, and project configuration for every product-management repo. Code repos hold code only.

## Layout

- `openspec/config.yaml` - project context and constraints
- `openspec/specs/` - current capability specs
- `openspec/changes/` - changes in progress; `changes/archive/` holds finished ones

## Change flow

Every change goes through four steps, run as Claude Code commands:

1. `/opsx:explore` - think the change through
2. `/opsx:propose` - write the proposal, specs, design, and tasks
3. `/opsx:apply` - implement the tasks in the target repo
4. `/opsx:archive` - merge the change's specs into `openspec/specs/` and archive it

Changes are numbered in creation order: `001-<name>`, `002-<name>`, and so on.

## After cloning

Install the Graphify git hooks once per clone, so the knowledge graph updates after every commit:

```bash
graphify hook install
```

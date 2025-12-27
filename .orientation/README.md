# Project Orientation

This directory declares how this project **opts into semantic orientation**
using a Semantic–Behavioral Systems Capsule.

This folder does **not**:
- configure tools
- enforce behavior
- block execution
- store secrets
- grant authority

It exists to make **intent explicit**.

---

## What This Folder Is

This folder is a **declarative bridge** between:

- the project (execution)
- the Capsule (orientation and constraints)

It allows the project to declare:
- which orientation profile it uses
- where the Capsule is located
- what semantic boundaries apply

---

## What This Folder Is Not

This folder is **not**:
- required for execution
- a runtime dependency
- a policy engine
- a workflow definition

Removing this folder must not break the project.

---

## Authority Reminder

If anything in this folder conflicts with:
- NOESIS
- Capsule documentation
- Architecture

Then this folder is wrong.

This folder declares usage.
It does not define rules.

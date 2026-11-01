---
name: map-code-flow
description: Map out the flow of code execution in a mermaid sequence diagram.
---

Use this skill to create a mermaid sequence diagram that illustrates the flow of code execution for a given function, or, if non is specified, for the entire codebase. The diagram should clearly show the sequence of function calls, the flow of data between functions, and any conditional logic that affects the flow of execution.

Create the diagram in a markdown file in the specified path and file. If no path or file is specified, create or add to the file `sequence-diagram.md` in the `docs/` folder at the root of the repository.

Example usage:

```mermaid
---
title: Data Retrieval Flow
---
sequenceDiagram
    autonumber

    actor Requester
    participant A as Controller
    participant B as Service
    participant C as Repository

    Requester->>A: /api/data?id=123
    A->>B: getData(id)
    B->>C: getData(id)
    C-->>B: List<Data>
    B-->>A: List<Data>
```

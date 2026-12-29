# lightsout

🌙 Quit all applications with one terminal command

![lightsout Architecture](docs/architecture.svg)

<details>
<summary>Technical Architecture &amp; Audit Flowchart (Mermaid)</summary>

```mermaid
flowchart TB
    subgraph Entry["1. Entry & Interface (Source)"]
        UI["go.mod, Makefile"]
    end
    subgraph Core["2. Audited Code Modules"]
        Logic["pkg, .github, site"]
    end
    subgraph Data["3. State, Assets & Integrations"]
        Store["Local Runtime"]
        Audit["[AUDIT] All core CI/test/packaging checks present"]
    end
    UI -->|"Invokes / Events"| Logic
    Logic -->|"Reads / Writes"| Store
    Logic -.->|"Audit Finding"| Audit
```

</details>

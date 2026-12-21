### Hi, I'm Matheus 👋

Sr. Software Engineer at **IBM**, working remotely from Brazil. I build open source tools for orchestrating AI agents in Java.

At IBM, I work on [Quarkus Flow](https://github.com/quarkiverse/quarkus-flow), a runtime for agentic workflows based on the CNCF [Open Workflow Specification](https://github.com/open-workflow-specification), and contribute to [Quarkus](https://github.com/quarkusio/quarkus). Before IBM, I built internal developer platforms at Mercado Livre and ran a Kafka platform at Itaú.

🌐 [matheuscruz.dev](https://matheuscruz.dev) · ✍️ [quarkus.guru](https://quarkus.guru) · 💼 [LinkedIn](https://www.linkedin.com/in/mcruzdev1) · 📄 CV ([EN](https://matheuscruz.dev/assets/matheus-cruz-cv-en.pdf) / [PT](https://matheuscruz.dev/assets/matheus-cruz-cv-pt.pdf))

```yaml
document:
  dsl: '1.0.0'
  namespace: dev.mathecruz
  name: career
do:
  - learn:
      call: java
      with: { topics: [agentic-ai, workflows] }
  - buildPlatforms:          # Mercado Livre, iFood, Itaú
      set:
        users: internal developers
  - openSource:              # IBM, now
      for:
        each: repo
        in: [quarkus, quarkus-flow, sdk-java]
      do:
        - contribute: { call: github }
  - share:
      fork:
        branches:
          - speak: { call: tdc }
          - teach: { call: ada-tech }
          - community: { call: java-community }
```

#### 🛠️ Open source

| Project | Role | What it is |
|---|---|---|
| [Quarkus Flow](https://github.com/quarkiverse/quarkus-flow) | Maintains core parts | Runtime for agentic workflows, based on the Open Workflow Specification (CNCF) |
| [Quarkus OpenAPI Generator](https://github.com/quarkiverse/quarkus-openapi-generator) | Maintainer · Release manager | Generates REST clients and servers from OpenAPI specifications |
| [Quarkus](https://github.com/quarkusio/quarkus) | Contributor | Kubernetes-native Java framework |
| [Serverless Workflow SDK Java](https://github.com/open-workflow-specification/sdk-java) | Contributor | Java SDK for the Open Workflow Specification |
| [Quarkus Dapr](https://github.com/quarkiverse/quarkus-dapr) | Maintainer · Release manager | Dapr integration for Quarkus applications |
| [Logic Apps](https://github.com/kubesmarts/logic-apps) | Maintainer · Release manager | Supporting services for OpenShift Serverless Logic, such as the Data Index |

#### 🎤 Recent talks

- **Quarkus Flow: a espinha dorsal para orquestração de agentes modernos**: DevFest SJC 2026
- **Domine a orquestração de agentes em Java com Quarkus Flow**: JUG Vale ([slides](https://mathecruz.github.io/talks/slides/domine-a-orquestracao-de-agentes-em-java-com-quarkus-flow.html))
- **Agentic Workflows com Quarkus Flow e LangChain4J**: DevConverge LATAM ([slides](https://mathecruz.github.io/talks/slides/agentic-workflows-com-quarkus-flow-e-langchain4j.html))
- **Todo Sistema Tem um Workflow Escondido**: DevConverge LATAM ([slides](https://mathecruz.github.io/talks/slides/todo-sistema-tem-um-workflow-escodido.html))

More talks, including TDC and SouJava, at [matheuscruz.dev](https://matheuscruz.dev/#talks).

#### 🧑‍🏫 Teaching

Part-time teacher at Ada Tech since 2023: Quarkus, Java, OOP, TypeScript, Angular, and programming fundamentals.

---

💬 Want to talk about Java, workflows, or open source? Find me on [LinkedIn](https://www.linkedin.com/in/mcruzdev1).

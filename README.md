# ace-config

The App Connect Enterprise (ACE) **integration configuration** source for the `create-customer` flow — the `serverconf` override and `policyproject` that a running IntegrationRuntime consumes, versioned as code.

> Part of the IBM Client Engineering **Cloud Pak for Integration** production-deployment demo: this repo delivers the environment-independent ACE configuration that the integration runtime loads at startup, kept separate from the application logic and the platform that hosts it.

## What this is

An ACE integration is more than its compiled flow. It also needs **configuration** — server settings and policies — that the integration server reads at runtime. In the Cloud Pak for Integration 2026 model, each piece of configuration is packaged as a `Configuration` custom resource and referenced by name from the `IntegrationRuntime` CR that runs the application.

This repo is the **source of truth** for that configuration for the `create-customer` example: a `server.conf.yaml` override and a policy project that externalizes the backend endpoint the flow calls. It is deliberately **not** the application (the compiled BAR) and **not** the infrastructure (the operators and runtime CRs) — only the settings.

## What's inside

| Path | ACE Configuration type | What it does |
|------|------------------------|--------------|
| `create-customer-serverconf.yaml` | `serverconf` | A `server.conf.yaml` override. Sets `Defaults.policyProject: create-customer-policy` so the integration server resolves policies from that project without flows having to qualify them. |
| `create-customer-policy/backendurl.policyxml` | `policyproject` | A UserDefined policy named `backendurl` holding the SOAP backend endpoint (`soapserver-nonsecure.tools.svc:8080/ws`). The flow references `{backendurl}` instead of hard-coding the URL. |
| `pipeline_properties.yaml` | — | The delivery manifest. Declares which files map to which Configuration type (`serverconf`, `policyproject`) so the pipeline packages each one as the right `Configuration` CR for the runtime to consume. |

## Why it's built this way

- **Separation of duties.** The compiled application lives in one repo, the platform in another, and its runtime settings here. An integration engineer can change the target backend or a server setting without touching — or rebuilding — the application image.
- **Config decoupled from the BAR.** Because the SOAP endpoint lives in the `backendurl` policy rather than the compiled flow, the *same* application artifact runs unchanged; you re-point it by editing a policy, not by recompiling.
- **The 2026 Configuration CR model.** Settings are delivered as first-class `Configuration` resources that an `IntegrationRuntime` references by name — IBM's current supported pattern — instead of baking values into images or hand-editing a live server.
- **Promotion is a pull request.** Every change to the endpoint or server config is a commit: reviewable, auditable, and revertable through Git. There is no manual console edit that silently drifts from source.
- **GitOps auditability.** `pipeline_properties.yaml` makes the file-to-Configuration mapping declarative, so what the runtime loads is exactly what is committed here — a reusable, factory-style pattern rather than per-deployment glue.

## How it fits the bigger picture

The `create-customer` integration is assembled from three cooperating repos:

- **[`ace-rest-ws`](https://github.com/ibmclientengineering/ace-rest-ws)** — the application: the REST-to-SOAP ACE flow (the BAR) that calls `{backendurl}` at runtime.
- **`ace-config`** *(this repo)* — the configuration: the `serverconf` and `policyproject` that flow depends on.
- **[`ace-infra`](https://github.com/ibmclientengineering/ace-infra)** — the infrastructure factory: the ACE operator subscription and `IntegrationRuntime` CRs that host the application and reference these Configurations by name.

This mirrors the MQ lane — **[`mq-infra`](https://github.com/ibmclientengineering/mq-infra)** as the factory delivering into queue-manager and app repos ([`mq-qm01`](https://github.com/ibmclientengineering/mq-qm01), [`mq-spring-app`](https://github.com/ibmclientengineering/mq-spring-app)) — and the whole demo is wired together and deployed through the Argo CD app-of-apps GitOps repos: **[`multi-tenancy-gitops`](https://github.com/ibmclientengineering/multi-tenancy-gitops)** with its **[`-infra`](https://github.com/ibmclientengineering/multi-tenancy-gitops-infra)**, **[`-services`](https://github.com/ibmclientengineering/multi-tenancy-gitops-services)**, and **[`-apps`](https://github.com/ibmclientengineering/multi-tenancy-gitops-apps)** layers.

---

Maintained by IBM Client Engineering.

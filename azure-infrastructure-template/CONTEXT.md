---

# 📦 Project Scope

**Phase 1:** Infrastructure only — using IaC for reproducible, secure environments.

---

## 🗂️ Project Structure

```
azure-infrastructure-template/
├── .azd/                        # Azure Developer CLI configuration
├── docs/                        # Documentation and guides
│   ├── BEST_PRACTICES.md       # Development and Azure best practices
│   ├── DEPLOYMENT_CHECKLIST.md # Step-by-step deployment guide
│   ├── DECISIONS.md            # Architectural Decision Records
│   ├── QUICK_REFERENCE.md      # Commands and troubleshooting
│   ├── SESSION_NOTES_TEMPLATE.md # Session tracking template
│   └── TROUBLESHOOTING.md      # Project-specific issues
├── env/                        # Environment configurations
│   ├── dev/                    # Development environment
│   │   └── README.md          # Dev environment specifications
│   └── prod/                  # Production environment
│       └── README.md          # Prod environment specifications
├── infra/                      # Infrastructure as Code
│   ├── main.bicep             # Entry point for infra deployment
│   └── modules/               # Reusable Bicep modules by resource type
├── src/                       # Reserved for future app code
├── .gitignore                 # Git ignore rules
├── azure.yaml                 # Azure Developer CLI template
├── CHANGELOG.md              # Change tracking for context regrounding
├── CONTEXT.md                # This file - project context and goals
└── README.md                 # Project overview and getting started
```

---

## 🔁 Principles & Best Practices

### ✅ Reusability

- Modular Bicep structure
- Parameter-driven deployment
- Supports multiple environments via `azd`

### 🔐 Security

- Private endpoints, NSGs, RBAC (least privilege)
- Managed Identity (UAMI)
- Key Vault for secrets (never hardcoded)
- Diagnostic logging and Defender for Cloud enabled

### ⚙️ Manageability

- Standardized tags: `environment`, `owner`, `project`, `costCenter`
- Resource locks for critical infra
- Centralized logging via Log Analytics
- Azure Policy for governance

### 🧊 Immutability

- Deploy only through Bicep & azd
- No portal-based changes
- Parameter files per environment
- Infra easily destroyed/recreated

### ⚡ PoC-Ready Simplicity

- Rapid `azd up` deployment
- Minimal dependencies (just Bicep + azd)
- Self-contained modules for portability
- Leverage Azure verified modules where possible
- Destroy with `azd down`

---

## 🌍 Environments

Manage environments with `azd`:

```bash
azd init --template . --environment dev
azd up
azd down  # optional teardown
```

---

## 🔧 Tooling

- [Azure Developer CLI](https://aka.ms/azd)
- [Bicep](https://aka.ms/bicep)
- Azure CLI
- [Azure Verified Modules](https://github.com/Azure/Azure-Verified-Modules)

---

## 🔮 Future-Ready

- Application code deployable from `/src`
- CI/CD via GitHub Actions or Azure DevOps
- PR-based environments for preview/testing

---

## 📚 References

- [Azure Developer CLI Docs](https://learn.microsoft.com/azure/developer/azure-developer-cli/)
- [Bicep Reference](https://learn.microsoft.com/azure/azure-resource-manager/bicep/)
- [Azure Security Benchmark](https://learn.microsoft.com/security/benchmark/azure/)

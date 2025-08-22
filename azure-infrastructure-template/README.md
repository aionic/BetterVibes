# Azure Infrastructure Template

A comprehensive Azure infrastructure template using Bicep and Azure Developer CLI for reproducible, secure cloud environments.

## 🚀 Quick Start

1. **Prerequisites**
   - [Azure Developer CLI](https://aka.ms/azd)
   - [Azure CLI](https://docs.microsoft.com/cli/azure/install-azure-cli)
   - [Bicep](https://aka.ms/bicep)

2. **Deploy Infrastructure**
   ```bash
   # Clone and initialize
   git clone <this-repo>
   cd azure-infrastructure-template

   # Initialize environment
   azd init --template . --environment dev

   # Deploy infrastructure
   azd up
   ```

3. **Clean Up**
   ```bash
   azd down
   ```

## 📁 Project Structure

- **`/docs`** - All documentation and guides
- **`/infra`** - Bicep templates and modules
- **`/env`** - Environment-specific configurations
- **`/src`** - Reserved for application code

## 📖 Documentation

All documentation is organized in the `/docs` folder:

- **[CONTEXT.md](CONTEXT.md)** - Project scope and principles
- **[docs/BEST_PRACTICES.md](docs/BEST_PRACTICES.md)** - Development and Azure best practices
- **[docs/DEPLOYMENT_CHECKLIST.md](docs/DEPLOYMENT_CHECKLIST.md)** - Step-by-step deployment guide
- **[docs/QUICK_REFERENCE.md](docs/QUICK_REFERENCE.md)** - Commands and troubleshooting
- **[docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md)** - Common issues and solutions

## 🏗️ Architecture

This template follows Azure best practices:

- **Security**: Private endpoints, RBAC, Key Vault integration
- **Scalability**: Modular Bicep templates, environment separation
- **Observability**: Diagnostic logging, monitoring alerts
- **Cost Optimization**: Environment-specific resource sizing
- **Governance**: Standardized tagging, resource locks

## 🔄 Development Workflow

1. **Context Management**: Keep `CONTEXT.md` and `CHANGELOG.md` updated
2. **Environment Isolation**: Use `azd` for consistent deployments
3. **Documentation**: Use templates in `/docs` for session notes and decisions
4. **Code Review**: Follow practices in `docs/BEST_PRACTICES.md`

## 🛠️ Contributing

This template is designed for agentic pair programming. See `docs/BEST_PRACTICES.md` for collaboration guidelines.

## 📜 License

[MIT License](LICENSE) - Feel free to use and modify as needed.

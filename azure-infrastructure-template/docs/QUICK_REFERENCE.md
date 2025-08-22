# Quick Reference

## Essential Commands

```bash
# Initialize new environment
azd init --template . --environment <env-name>

# Deploy infrastructure
azd up

# Clean up resources
azd down

# Check deployment status
az deployment group list --resource-group <rg-name>

# Validate Bicep template
bicep build main.bicep
az deployment group validate --resource-group <rg-name> --template-file main.bicep
```

## Common Issues & Solutions

### Deployment Failures

1. **Permission denied**: Check RBAC assignments for your identity
2. **Resource already exists**: Use unique naming or check for existing resources
3. **Quota exceeded**: Check subscription limits and request increases if needed

### Bicep Compilation Errors

1. **Module not found**: Verify module paths are correct
2. **Parameter type mismatch**: Check parameter definitions match usage
3. **Circular dependency**: Review resource dependencies

## Useful Azure CLI Queries

```bash
# List all resources in resource group
az resource list --resource-group <rg-name> --output table

# Get deployment operations
az deployment group operation list --resource-group <rg-name> --name <deployment-name>

# Check activity log for errors
az monitor activity-log list --resource-group <rg-name> --max-events 50
```

---

_Keep this handy for quick troubleshooting during development._

# Azure Infrastructure Checklist

## Pre-Deployment

- [ ] Review and update parameter files for target environment
- [ ] Validate Bicep templates with `bicep build`
- [ ] Check resource naming conventions
- [ ] Verify subscription and resource group permissions
- [ ] Ensure Key Vault access for secrets

## Deployment

- [ ] Run `azd up` and monitor for errors
- [ ] Verify all resources deployed successfully
- [ ] Check resource tags are applied correctly
- [ ] Validate network security groups and private endpoints
- [ ] Test connectivity and permissions

## Post-Deployment

- [ ] Update CONTEXT.md with any new resources or configurations
- [ ] Document any manual configuration steps required
- [ ] Test application connectivity (when applicable)
- [ ] Verify monitoring and logging are working
- [ ] Update CHANGELOG.md with deployment details

## Cleanup (for test environments)

- [ ] Run `azd down` to remove test resources
- [ ] Verify all resources were deleted
- [ ] Check for any orphaned resources in the portal

---

_Use this checklist for consistent, reliable deployments._

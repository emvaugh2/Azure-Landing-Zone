# Azure-Landing-Zone

# Azure Landing Zone for the Cloud Resume Challenge

## Project Goal

This project extends my Cloud Resume Challenge by deploying it into an Azure Landing Zone architecture that follows enterprise cloud engineering practices.

The purpose is to gain hands-on experience with:

- Management Groups
- Azure Policy
- RBAC
- Azure Monitor
- Log Analytics
- Infrastructure as Code
- Resource Organization
- Cloud Governance

while maintaining the original Cloud Resume Challenge workload.

---

## Current Cloud Resume Challenge Architecture

User
↓
Azure Front Door
↓
Azure Storage Static Website
↓
Azure Function
↓
Cosmos DB

---

## Target Landing Zone Architecture

Management Groups
↓
Production Subscription
↓
Resource Groups
↓
Cloud Resume Challenge Workload

---

## Objectives

- Create Management Group hierarchy
- Implement Azure Policy
- Implement Azure Monitor
- Create Log Analytics Workspace
- Create Cost Governance Standards
- Implement Resource Tagging Strategy
- Deploy all resources using Terraform

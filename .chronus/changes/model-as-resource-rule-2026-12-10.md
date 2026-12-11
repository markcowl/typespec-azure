---
changeKind: feature
packages:
  - "@azure-tools/typespec-azure-resource-manager"
---

Add the opt-in `model-as-resource` linter rule, which reports ARM actions and unregistered operations whose resolved HTTP verb, path, and response describe a resource read, create-or-update, update, delete, or list operation.

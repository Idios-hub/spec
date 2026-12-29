# Repository Architecture

Defines how the IDIOS system and separately maintained first-party products are distributed across Git repositories, without assuming that each repository is a separate process or service.

For each repository, the specification will define its purpose, ownership, scope, public outputs, dependencies, forbidden dependencies, release/version boundary, and relationship to the assembled IDIOS product.

This section also defines how independently maintained products are composed into IDIOS. IDIOS, Viraz, and Shelf remain distinct products; Viraz and Shelf are independently distributable and also integrated into IDIOS. A repository boundary does not by itself imply a separate process, service, or database.

## Baseline documents

- [Repository Inventory and Responsibility Boundaries](inventory.md) — verified organization repositories, ownership, product scope, dependency rules, and extraction criteria.

The inventory and top-level product boundaries are **PARTIALLY ESTABLISHED**. See [Product Data Ownership and Lifecycle](../architecture/data-lifecycle.md) for cross-product data and backup rules. Shelf and Viraz ownership is accepted; exact composition mechanisms, the empty Engine repository, Nodecode fork policy, and future extraction details remain open in [spec Issue #2](https://github.com/Idios-hub/spec/issues/2).

# accounting-us-base

Minimum U.S. accounting base package.

## Scope
This package represents the shared bookkeeping/accounting foundation for all U.S. entities before federal and state overlays are applied.

## Includes
- U.S. chart preset placeholder.
- Entity/company default metadata.
- Cash vs accrual bookkeeping basis options.
- Reporting foundation placeholders.
- Vendor tax-ID and bank integration dependency hooks.
- Reference U.S. bank showcase profiles built around an aggregator/normalized feed model.
- Shared payroll extension contract for reusable U.S. payroll controls.
- Exception-metric gate policy for institution-specific enrichment decisions.

## Bank showcase profile intent
- Profiles are lightweight demo references only (no direct institution adapters).
- Sync assumptions and reconciliation examples are documented to showcase expected coverage.
- Institution-specific behavior is tracked as TODO until justified by measured exception patterns.

## Intended layering
- Base: `accounting-us-base`
- Federal add-on: `accounting-us-federal`
- State add-ons: `accounting-us-state-*`

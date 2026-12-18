# Validation Guidelines

This document defines the validation checks required before code can be merged into the `main` branch.

## 1. General Requirements

- Every component must have its own README.md.
- Code must follow the project's folder structure.
- All changes must be submitted through a Pull Request.
- No direct commits to the `main` branch.
- All relevant tests must pass before merging.

## 2. Data Validation

For the stock market dataset, verify:

- At least 50 NSE stocks are included.
- Required columns are present:
  - date
  - ticker
  - open
  - high
  - low
  - close
  - volume
- Prices must be positive.
- Volume must be non-negative.
- Low <= Open and Close <= High.
- No duplicate date-ticker combinations.
- Missing trading days must be investigated.
- Unusual price movements greater than 20% must be flagged.
- Stock splits and bonus issues must be adjusted correctly.

## 3. Backtester Validation

- Verify entry and exit logic.
- Check transaction costs and slippage.
- Ensure results are reproducible.
- Avoid using future data in historical simulations.

## 4. Exchange Validation

- Verify order execution logic.
- Validate order quantities and prices.
- Handle invalid orders and execution errors.

## 5. Bot Validation

- Verify strategy signals.
- Ensure risk-management rules are followed.
- Handle unexpected errors safely.

## 6. Pull Request Checklist

Before merging a Pull Request, confirm:

- [ ] Relevant README.md is updated.
- [ ] VALIDATION.md is updated if validation rules change.
- [ ] Tests pass.
- [ ] No unnecessary files or credentials are included.
- [ ] Changes have been reviewed and approved.

## 7. Review and Approval

- Each component must have an assigned validator.
- At least one approval is required before merging.
- The validator must verify that the changes satisfy the relevant requirements.
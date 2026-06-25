# Business Rules

## Account
- Unique UUID
- Balance >= 0

## Deposit
- Amount > 0
- Record transaction

## Withdrawal
- Amount > 0
- Sufficient funds required

## Transfer
- Source and destination must exist
- Accounts must differ
- Atomic operation
- Create TRANSFER_IN and TRANSFER_OUT records

## AI
- Read-only access to ledger
- No transaction approval authority

The `manager` of a `Vault` is the ultimate owner of the `Vault`. They are allowed to update parameters of the vault (fee rates, deposit caps, trading delegate, etc.), as well as collect management and performance fees from the `Vault`. The `manager` is assigned as the signer of the transaction that originally creates the vault, and can be updated with the `update_vault_manager` instruction (must be signed by current `manager`).

# Multisig Manager

## Init a new vault

For a new vault, a multisig can be set as the manager at inception by including the `--dump-transaction-message` flag and sending the transaction from the multisig directly.

```bash
yarn cli init-vault \
--name="multisig test 1" \
--market-index=0 \
--redeem-period=300 \
--profit-share=0.1 \
--min-deposit-amount=100 \
--manager=<MULTISIG_ADDRESS> \
--dump-transaction-message
```
Which will output a base 58 blob that you can [initialize a Squads transaction with](#Generate-transactions-for-multisig).

[Example transaction: Squads owned vault initialized on devnet](https://solana.fm/tx/52gLhq6NvNzxmDW2Bgzx7cwy15aBXGLzJfrfXscmmnLFyZ3hChfjGVPQWiVLp2gbiZwXfevh8tq7zfPrqPQJnkv9?cluster=devnet-solana)

## Update manager for existing vault

For an existing vault, you can assign a Multisig (Squads) wallet as the manager of a vault by updating the manager of the vault:

```bash
yarn cli manager-update-vault-manager --vault-address=<VAULT_ADDRESS> --new-manager=<NEW_MANAGER_ADDRESS>
```

## Generate transactions for multisig

The CLI is configured to set the `manager` as the fee payer (multisig), so you will need to top up your Squads wallet with a bit of SOL otherwise transactions will fail.

Manager commands (`yarn cli manager-*`) may be called with the `--dump-transaction-message` flag to output the base58 transaction for Squads. With the base 58 transaction blob, you can generate a transaction in squads in `Developers > TX Builder > Create Transaction > Add Instruction > Import from base58`.

<img width="1162" alt="image" src="https://github.com/user-attachments/assets/abe609da-6d6d-4b30-862f-818a6e1cdb74" />

The initialized transaction can be seen under `Transactions`. Which needs to be approved and executed by multisig signers.

## Example multisig transactions

Below are some example multisig transactions on devnet:
1. init new vault [squads](https://devnet.squads.so/transactions/RnVtYUE0TWhQVnpoOTd3R2RwbUdyaFFZYmtYb2ZjN0ZBNEdCcEtpTW45Mk0=/tx/7H5xqRNz388qxrcxHwU5WGRPxigNbxuPdjRxF59HHTTq) [tx](https://solana.fm/tx/52gLhq6NvNzxmDW2Bgzx7cwy15aBXGLzJfrfXscmmnLFyZ3hChfjGVPQWiVLp2gbiZwXfevh8tq7zfPrqPQJnkv9?cluster=devnet-alpha)

2. update delegate [squads](https://devnet.squads.so/transactions/RnVtYUE0TWhQVnpoOTd3R2RwbUdyaFFZYmtYb2ZjN0ZBNEdCcEtpTW45Mk0=/tx/bi2fYxRuU1BK4VuWseTF1epByU4TH1HxNnYQT4wu7a6) [tx](https://solana.fm/tx/3jU5VPPjX1vL1YRfPVMu3H26gwXYcQPAbiNZoK6W4G6b8aW63ccW2Jc4aUZDWAicJCfKgJJwwG9m2yuix8uP1dX8?cluster=devnet-alpha)
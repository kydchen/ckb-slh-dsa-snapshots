# CKB SLH-DSA lock snapshots

Point-in-time snapshots of the native CKB held under the SLH-DSA (SPHINCS+, NIST FIPS 205) lock on CKB mainnet.

The lock is the one published at [nervosnetwork/quantum-resistant-lock-script](https://github.com/nervosnetwork/quantum-resistant-lock-script#mainnet): code hash `0x302d35982f865ebcbedb9a9360e40530ed32adb8e10b42fbbe70d8312ff7cedf`, hash type `type`.

## block-21223068.json

State of the chain at block [21,223,068](https://explorer.nervos.org/block/21223068), mined on December 10, 2026 at 09:38 UTC.

| Measure | Value |
| --- | --- |
| CKB in unspent cells under the lock | 256,675,329.59 |
| Unspent cells | 130 |
| Distinct lock scripts (addresses) | 47 |
| Share of circulating supply | 0.5128% |
| Share of that balance in Nervos DAO deposit cells | 93.57% |

Circulating supply at the same block was 50,056,869,410.75 CKB, using the [CKB Explorer definition](https://github.com/nervosnetwork/ckb-explorer/blob/develop/app/models/market_data.rb#L111-L115) of circulating supply.

## How to check the numbers

`cell_outputs_at_block` lists all 130 counted cells. Each entry gives the transaction hash, the output index and the capacity in shannons (1 CKB = 100,000,000 shannons). The capacities add up to `balances.live_capacity_shannons`. Any entry can be opened on [explorer.nervos.org](https://explorer.nervos.org) by its transaction hash, or fetched from a public mainnet RPC node with `get_transaction`.

`data_sources` lists the RPC endpoints and Explorer API calls behind the snapshot. `cross_checks` records that the Explorer's list of cells for this lock matched the snapshot on every outpoint and amount.

Cells spent after block 21,223,068 no longer appear as live on the Explorer. The transactions that created them remain on chain.

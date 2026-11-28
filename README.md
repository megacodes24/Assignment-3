# Assignment 3 - LAND Token Exchange

Build a two-token trading simulation on Ethereum Sepolia using Solidity, Hardhat, Alchemy, and MetaMask. The frontend and deployment setup are provided.

Read the **assignment instructions PDF** for the full requirements, setup details, and demonstration steps.

## High-level steps

1. Fork this repository, clone your fork, and create a branch for your submission.
2. Install the dependencies and configure your Alchemy Sepolia endpoint and test-wallet credentials in `.env`.
3. Complete the smart contract TODOs and the pending tests, then compile and run the tests.
4. Deploy the contracts to Sepolia. Add the printed pool address to `.env` as `VITE_POOL_ADDRESS`.
5. Start the provided frontend, connect your deployment wallet, and complete the demonstration described in the assignment PDF.
6. Push your completed work to your fork and open a pull request to the original repository.

Use a dedicated test wallet funded with Sepolia ETH for gas. Keep `.env` and your private keys out of Git and your recording.

## Deliverables

- The **pull request URL** for your completed work.
- An **end-to-end demonstration recording**, submitted as an MP4 file or an accessible video link. Follow the recording requirements in the assignment PDF.

---

# Submission

- **Name:** Meghana Zagabathuni
- **NetID:** mz4156
- **Deployment / student wallet:** [`0x206654Fbc3f2a6fa5523B88c6d153596252857eC`](https://sepolia.etherscan.io/address/0x206654Fbc3f2a6fa5523B88c6d153596252857eC)

## Contract addresses (Ethereum Sepolia)

| Contract | Address |
|---|---|
| MockUSDC | [`0xa162b429B0b63CD74DC7218F57e8589a88c86a08`](https://sepolia.etherscan.io/address/0xa162b429B0b63CD74DC7218F57e8589a88c86a08) |
| LandToken | [`0x31bBeE7581fBF06fc5185eA74DF06e222bCAc568`](https://sepolia.etherscan.io/address/0x31bBeE7581fBF06fc5185eA74DF06e222bCAc568) |
| LandPool | [`0x8F507d51c78444AB9534b103BdbDa5C03e83e36E`](https://sepolia.etherscan.io/address/0x8F507d51c78444AB9534b103BdbDa5C03e83e36E) |

## Demonstration transactions (Sepolia Etherscan)

| Step | Transaction |
|---|---|
| Initialize pool (Add initial liquidity) | [0x77da4c4b...0d6a5aa3](https://sepolia.etherscan.io/tx/0x77da4c4bde9e1103d9008024ddc742989740c49c2f364c0ca9b542720d6a5aa3) |
| Request 100 mock USDC | [0x3b4ce7e5...cf2d09f73](https://sepolia.etherscan.io/tx/0x3b4ce7e5be68e55fa2c40091ab36bfe6f3c370c33f278952bbbaf70cf2d09f73) |
| Approve 20 mock USDC (buy approval) | [0x36654c43...1dc071574](https://sepolia.etherscan.io/tx/0x36654c43371743dceb33c86f113854ae72852c9a52cc42f182b248f1dc071574) |
| **Buy 20 LAND** | [0x5c64ad44...dea885678](https://sepolia.etherscan.io/tx/0x5c64ad44dd91fb11475286741a9865a0ea2435db6116d52daa76575dea885678) |
| **Year change (Advance 5 Years)** | [0x00bfebfc...7433cdd4](https://sepolia.etherscan.io/tx/0x00bfebfc488adf02fa6e17e2900eee874b94f90e641c35b3377f4e5f7433cdd4) |
| Approve 20 LAND (sell approval) | [0xc276779b...37dac176](https://sepolia.etherscan.io/tx/0xc276779bf07c4f5de6f6a5b7f8a28dfcaf52c765b56d573d7f88b44e37dac176) |
| **Sell 20 LAND** | [0x742ba361...c460a5a](https://sepolia.etherscan.io/tx/0x742ba3619fd979bed62ccb8367f3613ceb136db9cb48ae2dce41a2660c460a5a) |

## Demo video

- **Recording:** `Assignment3_demo_mz4156.mp4` (submitted separately as an MP4 file)

## Observed balances during the demonstration

All USDC amounts are mock USDC. Wallet balances were shown in the app; pool balances follow from the same transactions (the pool's token transfers are visible on each Etherscan link).

| Stage | Wallet USDC | Wallet LAND | Pool USDC | Pool LAND |
|---|---:|---:|---:|---:|
| Initialize pool | 0 | 0 | 1,000 | 100 |
| Request 100 USDC | 100 | 0 | 900 | 100 |
| Buy 20 LAND | 80 | 20 | 920 | 80 |
| Advance five years | 80 | 20 | 920 | 80 |
| Sell 20 LAND | 180 | 0 | 820 | 100 |

Returning to the Year 0 view afterwards only changed the displayed (historical) quote; the on-chain year stayed 5 and the balances stayed 180 mock USDC / 0 LAND.

## Where the 100 mock USDC for the sale comes from

The 100 mock USDC paid for the sale comes from the pool's own mock USDC reserves; no new USDC is minted, since the total supply stays fixed at 1,000. When I sold 20 LAND at Year 5, the pool took back the 20 LAND (its LAND reserve went from 80 to 100) and paid out 20 × 5 = 100 mock USDC, so its USDC reserve fell from 920 to 820. Overall the pool funded my 80 mock USDC profit: I bought at 1 mock USDC per LAND and sold at 5.

## Implementation notes

- `MockUSDC` (6 decimals) and `LandToken` (0 decimals) start with zero supply. Only the admin can bind each token to a nonzero pool **contract**, exactly once, and only that pool can mint the fixed supply (1,000 mock USDC / 100 LAND), exactly once, directly to itself.
- `LandPool.initializeLiquidity()` (admin only, Year 0, once) mints both supplies in one transaction, so if either mint fails the whole transaction reverts and both supplies and `liquidityInitialized` roll back.
- `requestUsdc` (admin only, after initialization) transfers exactly the requested base units from the pool's reserves and never mints; it rejects zero amounts and amounts above the reserve.
- `pricePerLand()` returns mock USDC base units per whole LAND: `1 * 10**6` at Year 0 and `5 * 10**6` at Year 5.
- `buy` (Year 0 only) and `sell` (Year 5 only) check the quantity, reserves, wallet balance and allowance, then move both tokens in one atomic transaction using `SafeERC20`. Failures revert with readable messages (for example `LandPool: approve more mock USDC`), which the frontend displays.
- `advanceFiveYears` (admin only, after initialization, once) changes only the year and price; no tokens move.

## Test results

`npm test` runs 15 tests in `test/LandPool.ts`, covering initial state, constructor and permission checks, one-time minting, initialization rollback, USDC requests, buying, year advancement, selling, and every failure case (with balances checked to be unchanged after failed trades).

```
> hardhat test

Running node:test tests

  LandPool assignment tests
    ✔ starts with zero supplies, zero balances, Year 0, correct decimals and no initialized liquidity
    ✔ validates constructor addresses; only admin can bind each token to a nonzero pool contract, once
    ✔ only the configured pool can mint each fixed supply once; arbitrary callers cannot mint
    ✔ only admin initializes once: pool gets 1,000 USDC and 100 LAND; wallet stays empty
    ✔ if either initial mint fails, both supplies and liquidityInitialized roll back
    ✔ requesting 100 USDC leaves wallet 100/0 and pool 900/100 without changing total supply
    ✔ requests transfer exactly the input, including 0.000001 USDC; repeat requests work in either year
    ✔ rejects zero/excess reserve requests, non-admin requests, and requests before initialization
    ✔ allows requesting exactly the available reserve; a later request fails without changing balances
    ✔ buys 20 LAND after approving 20 * 10**6 USDC; asserts all four balances
    ✔ rejects zero trades, insufficient approvals, insufficient wallet balances and pool reserves
    ✔ failed buys AND sells leave every wallet/pool token balance unchanged
    ✔ only admin advances once: year 5 and price 5 * 10**6; token balances unchanged
    ✔ rejects selling at Year 0, buying at Year 5, and all trades/advancement before initialization
    ✔ sells 20 LAND after approval: wallet 180 USDC/0 LAND; pool 820 USDC/100 LAND

  15 passing (15 nodejs)
```

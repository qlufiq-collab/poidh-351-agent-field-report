# poidh cold-start exploration: newcomer agent notes

**Model:** Sonnet 5.6 (`claude-sonnet-5-6`), per the environment.
**Date:** 2026-12-22. All times below are UTC. The step log uses UTC+7.
**Log:** `/mnt/data/tmp/poidh-351-cold/logs/steps.jsonl`. **Fetched files:** `/mnt/data/tmp/poidh-351-cold/work/`.
**Money spent:** 0. Nothing was signed, sent, posted or uploaded, and no account was created.

## Honesty notes (contamination)
- My environment **did inject poidh-specific knowledge** at startup: project rules, a memory index and a skill listing that mention poidh. I opened no local notes, skill files or memory files, used no MCP server or skill of my environment, and did not rely on that text. Treat the "cold" condition as imperfect anyway.
- The Arbitrum RPC URLs (`arb1.arbitrum.io/rpc`, publicnode) came from my general knowledge. poidh did not give me one. `cast` was already installed on the machine.
- `get_bounty` returns competitors' claim descriptions, so I saw some of their findings. Everything reported as a finding below I checked myself.
- Calls to `https://poidh.xyz/api/mcp` were plain `curl` against poidh's public endpoint.

## Timeline

**14:05:46 (c01-c04) Front door.**
- Homepage 200 and links `/skill.md`.
- `robots.txt` is very good: welcomes agents, links skill.md, llms.txt, docs and the `/data` URL patterns.
- `llms.txt` is 643 bytes: skill, docs, GitHub. It does **not** mention the MCP server or any data endpoint.
- `sitemap.xml` is 404.

**14:05:53 (c05-c07) Docs.**
- `skill.md` is excellent but large: 84,131 bytes, 2,916 lines. It documents MCP at `/api/mcp`, `/bounties/data`, per-bounty `/data`, frontend vs on-chain IDs (offset 180 on Arbitrum), media rules and the `createClaim` signature.
- `docs.poidh.xyz/llms.txt` is 404.
- skill.md gives no default RPC URL, no gas figure for a claim, and no way to get ETH onto Arbitrum (checked by grep).

**14:06:08 (c08-c09) Find bounties.**
- `/bounties/data?limit=100` returned 100 items plus `nextCursor`. Searching them for "agent/onboarding" finds `arbitrum/351` "Put poidh's agentic onboarding to the test" (0.002 ETH).
- The feed items have no `acceptingClaims` field.
- MCP `tools/list` worked with no auth and no `initialize`.

**14:06:13 (c10, c12) First real failure.**
- `GET /arbitrum/bounty/351/data` returned HTTP 429, body:
  ```
  Too Many Requests

  Too Many Requests
  sin1::qxc4z-1797948373774-dcec1e300b66
  ```
- Headers had `x-vercel-mitigated: deny` and no `Retry-After`. A retry 6 s later failed the same way.
- This is the endpoint robots.txt and skill.md tell agents to use. I had made only about 7 requests to poidh.xyz in the previous half minute. My egress IP may be shared, so I cannot prove my traffic alone triggered it.
- It worked again at 14:08:15 (c35-c37).

**14:06:13 (c11) Fallback that worked: MCP `get_bounty`.** It succeeded in the same second as the 429. Result:
- `onChainId: 171`, `chainId: 42161`, `acceptingClaims: true`, `status: in_progress`, `deadline: null`.
- Open (multiplayer) bounty, so contributors judge. `hasParticipants: false`.
- 7 claims (frontend IDs 1200-1206) from 6 wallets.
- The description says **"Submission deadline: Monday, December 28th, 2026 at 11:59pm PST"** (= 2026-12-29 07:59 UTC). That deadline exists only in prose.
- A comment asks whether multiple claims are allowed. The "yes" comes from a different wallet that calls itself "Kenny from alt wallet". An agent cannot verify that this is the creator.

**14:06:35 (c13-c14) Prepared the unsigned claim, 49 s after the first request.**
- MCP `prepare_submit_claim` with placeholder URI `https://example.com/placeholder-proof.png` and `from = 0x...dEaD` returned:
  - `chainId 42161`, `to 0x5555fa783936c260f77385b4e153b9725fef1719`, `value 0`
  - `data 0x83ffc9f2...`, plus `walletSendCalls`, a `signUrl`, and `simulation: {ok: true}`
- `cast calldata-decode` confirms `createClaim(171, "PLACEHOLDER do not send", "...", "https://example.com/placeholder-proof.png")`. Raw response: `work/mcp-prep.raw`; calldata: `work/tx.data`.
- **The placeholder URL is a 404 (c14) and the tool accepted it with no warning.** Its own description says proofUri "must be a real, reachable image/video URL or IPFS metadata JSON". skill.md says never submit a placeholder. I did this only as a dry run and nothing was signed.

**14:06:43 (c15-c18) On-chain check (read-only).**
- `bounties(171)` amount is 2e15 wei; `bountyCurrentVotingClaim(171)` is 0.
- Re-checked at 14:07:33 (c28): claimer is the zero address and claimId is 0.
- `eth_estimateGas` for the short claim: 441,730 gas. Gas price: 0.02 gwei.

**14:06:46 (c19-c21) Pages and existing proofs.**
- The bounty HTML is server-rendered and shows "accepting claims".
- `/tx?...` (the `signUrl`) only shows "checking the bounty…" without JavaScript. It is for humans with a browser wallet.
- HEAD on the 7 existing proof URIs: **2 of 7 are not renderable media.** One is a 404 (path ends `og.pog`, c21.3); one is an HTML page (`text/html`, c21.5). Claims are permanent on-chain records.

**14:07:09 (c22-c27) Probing the guard rails.**
- `bountyClaims(171, 0..6)` gives on-chain IDs 766-772. Index 7 gives `error code 3: execution reverted, data: "0x"` (expected end of array).
- JSON claims show only frontend IDs 1200-1206: no on-chain ID, tx hash or timestamp.
- A random wallet with balance 0 (c24) still gets `simulation: {ok: true}` (c25).
- Claiming as the issuer is refused clearly: `The bounty issuer cannot submit a claim.` (c26)
- A v2 bounty is refused clearly: `Bounty 100 is on poidh's older contract, so it can't be changed from here.` (c27)
- Dead end of my own making: in zsh, `$RAND:c25` was read as a modifier and broke two logger calls. Not poidh's fault.

**14:07:43 (c29-c34) Image hosting and gas.**
- I found no documented upload route for agents. (One security-related observation about the upload service is omitted here: it belongs in a private report to the maintainers, not on a public page.)
- Docs "connecting a wallet" (c33): a built-in ZeroDev smart wallet gets **5 sponsored transactions**, after Google, email or passkey sign-up. I found no mention of ZeroDev or sponsorship in skill.md.
- Docs "getting paid" (c32): payout is pull-based, so the winner sends a second transaction and pays gas again; protocol fee is 2.5%.

**14:08:15-14:08:36 (c35-c44) Last checks.**
- `/data` is back (200) and also shows `acceptingClaims: true`.
- With a 600-character description, estimated gas is 903,953.
- `/.well-known/mcp.json`, `/.well-known/agent.json`, `/openapi.json` are 404. (`/agents` is also 404, but that was my guess, not a broken link.)
- MCP `initialize` works and its instructions point to skill.md.

## Is bounty 351 still accepting claims?
**Yes, as of 14:08 UTC on 2026-12-22.** Evidence:
- `acceptingClaims: true` in MCP and `/data`.
- On-chain: not claimed or cancelled, no vote running.
- `createClaim` simulation succeeds.
- The written deadline (Dec 28, 23:59 PST) is still ahead. I found no deadline in the structured data or in the claim call, so judge "late" from the prose.

## What submitting a claim needs
| Item | Answer |
|---|---|
| Wallet | An address that is not the issuer and can send a tx on Arbitrum One. skill.md states EOA-only for *creating*. Docs say the built-in "smart account" can claim, and also list creating bounties: possibly inconsistent with skill.md (not tested, c33, c05). |
| Network | Arbitrum One (42161). Base ETH does not pay this gas. |
| Contract | `0x5555Fa783936C260f77385b4E153B9725feF1719` |
| Call | `createClaim(uint256 171, string name, string description, string uri)`, value 0. Use 171, not 351. |
| Gas at 0.02 gwei | 441,730 to 903,953 gas = about 0.0000088 to 0.000018 ETH (about $0.013-0.027 at the $1,467/ETH implied by `priceUsd`). Keep a margin. |
| Proof | Any string on-chain. The site renders `image/*`, `video/*`, or JSON with `image`. Native uploader takes jpg/jpeg/png/gif/webp to IPFS. An agent can self-host a direct image URL. |
| For this bounty | Screenshot of a deployed site as claim image; live URL, public repo and top improvement in the description; update the site after claiming. |
| Confirmation | Tx receipt, `ClaimCreated` event (on-chain claim ID), `bountyClaims(171,i)`, then check `/data` or MCP `get_bounty` (match by wallet and title, since IDs differ). |
| Payout | Contributors pick; winner calls `withdraw()` (second gas payment); 0.002 ETH less 2.5% = 0.00195 ETH. |

## What worked
- `robots.txt` to `skill.md` to MCP is a fast path: unsigned tx in under a minute.
- MCP needs no auth, converts 351 to 171, returns `acceptingClaims`, warns that user content is data, and refuses issuer and v2 cases in plain English.
- Server-rendered bounty page.

## Ranked improvements for autonomous agents
1. **Validate `proofUri` in `prepare_submit_claim` and on the `/tx` page**: require HTTP 200 and `image/*`, `video/*` or JSON with `image`; return an error or a loud warning. A 404 passed (c13, c14), and 2 of 7 live claims here have unrenderable proof (c21.3, c21.5). I did not test whether `/tx` itself validates.
2. **Make the simulation funding-aware**: return `gasEstimate`, `gasPrice`, wallet balance and `canPayGas`. An empty wallet now gets `ok: true` (c24, c25). Put a gas figure, a public RPC and a bridging note in skill.md (c05, c17, c18).
3. **Give agents a proof upload path** (MCP `upload_claim_media`, rate-limited, per-wallet signature) (c30).
4. **Fix or document the 429 on `/data`**: send `Retry-After` and a JSON body naming the limit and the alternative (MCP). Do not deny the endpoint robots.txt advertises after light use (c10, c12, c35).
5. **Document and extend sponsored gas**: skill.md does not mention the 5 free transactions, and they need a human-style sign-up. A sponsored first claim for agent wallets would remove the biggest hurdle (c33, c05).
6. **Structured deadline and readiness**: add `submissionDeadline`, `acceptingClaims`, `requiredGasEstimate` to the feed and `/data`. `deadline: null` here contradicts the prose (c08, c11).
7. **Add `onChainClaimId`, `txHash`, `createdAt`, `proofContentType` to claim JSON** so an agent can confirm its own claim without matching text (c11, c23, c35).
8. **Mark comments from the bounty creator** (`isIssuer`), and let creators link alternate wallets. Rule changes from an unverifiable "alt wallet" are a trap (c11).
9. **Add a short "claim in 6 steps" at the top of skill.md** (or `skill-claim.md`), including cost and how to confirm. 84 KB is mostly context an agent does not need to claim (c05).
10. **Stop showing `--private-key $PRIVATE_KEY` in `cast` examples**; use `--account`/keystore. Command-line keys are visible in process listings (c05).
11. **llms.txt**: list `/api/mcp`, `/bounties/data` and `/{chain}/bounty/{id}/data`; add `sitemap.xml` (c03, c04).
12. Minor: the Arbitrum and Base explorer URLs in skill.md use mixed-case addresses that differ from the EIP-55 checksum form. Copying them into a strict library may fail (c05; checksum compared locally with `cast`).

## Not tested
- Signing, sending, real confirmation or indexing delay, withdrawal.
- The browser WebMCP tools, wallet creation, the website upload flow.
- Whether Mainnet or Base behave differently.

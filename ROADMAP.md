# Roadmap

Candidates, not promises. Nothing here has a date. Items move to [CHANGELOG.md](CHANGELOG.md) when they land.

## Next: close the two measured limits (0.1.x)

Both are described, with measurements, in the README under [Core limits](README.md#core-limits). The fix is designed and not yet implemented.

- Requests from any account other than the mandate's agent should not change that mandate's refusal counters or storage. Today anyone who knows a live mandate serial can freeze it.
- Stored action and target strings should have a length limit. Today refused requests with long strings grow the gate's storage.
- Add sandbox tests for both, then record a new testnet run.

## Open questions

- Stamp key loss. If the owner's stamp key is lost, the escrow stays locked, and the key cannot be changed later. A recovery or rotation path is not designed yet.
- Evidence gaps listed under "Not proven" in the README: a stuck factory refund, a gate created with a key that is not a valid curve point, and the storage-reserve coverage counts.

## Not planned before an audit

- Mainnet deployment.

## Out of scope for now

- NEAR Intents, USDC, negotiation between agents, and hiring other agents.

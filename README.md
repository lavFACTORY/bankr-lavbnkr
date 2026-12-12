# lavbnkr skill for the Bankr bot

A skill that lets an agent read and manage lavBNKR staking receipts on Base: deposit, claim, collect,
cooldown, close, and reading the on-chain card.

## Layout

```
bankr-lavbnkr/
  SKILL.md                    what the skill is, when it triggers, the hard rules
  references/contracts.md     addresses, ABIs, selectors, verification hashes
  references/flows.md         calldata for every action, in order
  references/pitfalls.md      what breaks in practice
  references/verification.md  on-chain walkthrough of receipt #3 from mint to burn
```

## Why this is useful to the Bankr ecosystem

* It turns a live staking product into something an agent can operate without a human reading a page.
* Every figure it reports comes from a contract call, and the addresses are pinned, so an agent cannot be
  pointed at a wrong deployment without the addresses changing in this file.
* The position is a transferable ERC-721 with its own ERC-6551 account, so an agent can hold it, act on it,
  and hand it over, without a custodian.

## Submitting

1. Fork `BankrBot/skills`.
2. Copy the `bankr-lavbnkr/` folder into the skills directory the repository expects.
3. If the repository wants a manifest with extra fields, add them to the front matter of `SKILL.md`.
4. Open a pull request that says what the skill does and links the receipt and the renderer on the explorer.

## Verification before you run it

Read `references/contracts.md` and compare the receipt source hash with the one in the file. If they differ,
stop: the deployment is not the one this skill was written against.


---

Official catalog submission: [BankrBot/skills#918](https://github.com/BankrBot/skills/pull/918)

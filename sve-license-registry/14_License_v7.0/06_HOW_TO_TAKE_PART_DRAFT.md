> **DRAFT. NOT SIGNED. NOT IN FORCE.** The operative license is **SVE License v6.0**. This folder changes nothing in it and gives nobody a right or a duty.

# How a new version is made

The rules are in §15 of the draft. Example: v7.0.

| Step | What happens | How long |
|---|---|---|
| 1. Discuss | Anyone comments or proposes, as an issue at https://codeberg.org/skovnats/sve-archive | at least 90 days |
| 2. Freeze | The final text gets a SHA-256 hash and a timestamp | 1 day |
| 3. Sign | The Author signs, or at least two people from his published list, all in agreement | |
| 4. Notice | The signed text is public. Anyone may challenge it. The Author can veto it | at least 30 days |
| 5. In force | On the date named in the signed text | |

**Early signature.** In a real need the Author may sign before the 90 days are over and says publicly why. The version still starts only 90 days after the text was first published, and at least 7 days after the signed text was. Comments stay welcome the whole time and afterwards (§15.7).

**Nobody can change the principles** (§13.5), neither two people nor two thousand.

## How to support a version

Support is not a vote. It shows what people think. Sign the hash of the **final** text, never this draft:

```
I support SVE License v7.0, SHA-256 <hash of the final PDF>
```

One way, with a key made for this purpose:

```bash
ssh-keygen -t ed25519 -C "sve-support" -f sve_support               # once
ssh-keygen -Y sign -f sve_support -n sve-support support.txt        # creates support.txt.sig
```

Publish `support.txt`, `support.txt.sig` and `sve_support.pub`. Never publish the private key `sve_support`.

**Protect your identity.** Do not publish an `.asice` or another qualified signature as support. Its certificate can show your full name and, in Estonia, your personal code. A name of your choice is enough.

## What applies to v7.0 itself

v7.0 comes from the Author under §0.1 of v6.0. The proposal was published on 26 December 2026. The Author aims to sign around 20 March 2027, or earlier if there is a need. In no case does it start before 26 March 2027. No list of trusted people has been published yet, so today only the Author can issue a version.

# Git Doesn't Verify Identity 🤯

**This repo demonstrates that Git does not verify commit author identity.**

Every commit below was made by one person, but Git lets you set any name and email as the author. GitHub then links commits to whatever account matches that email — no verification required.

## How it works

```bash
git config user.name "Anyone"
git config user.email "anyone@users.noreply.github.com"
git commit -m "I didn't actually write this"
```

Git is a distributed tool from the Linux kernel era. It was designed for trust-based collaboration, not identity verification. GitHub displays author metadata as-is.

## How to protect against this

- **Enable [Vigilant Mode](https://docs.github.com/en/authentication/managing-commit-signature-verification/displaying-verification-statuses-for-all-of-your-commits)** — marks unsigned commits as "Unverified"
- **Use GPG/SSH commit signing** — cryptographically proves authorship
- **Require signed commits** on protected branches

## Disclaimer

⚠️ **This is an educational demonstration.** No one listed as a commit author actually contributed to this repo. This exists to raise awareness about Git's identity model. Don't use this for anything malicious.

Made with 🦞 by [@predddddd](https://twitter.com/predddddd)

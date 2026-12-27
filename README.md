# will-drafter: an AI skill for drafting a simple will

A Claude skill that interviews you (or you and your spouse), catches common mistakes, and drafts:
- a state-compliant **will** (two separate mirror wills for a couple)
- a **letter of wishes** (funeral, sentimental items: the non-binding stuff)
- a **signing checklist** (witnesses, notary)
- an **action-items** list (beneficiary designations, power of attorney, health care directive)

It's not a lawyer. It produces a solid draft you can sign properly or take to an estate attorney for a quick, cheap review. Oregon rules are built in. For other states, it researches the rules and tells you what it couldn't verify.

## Install

**Claude Code (all projects):**
```sh
git clone https://github.com/tylerwalts/will-drafter-skill.git ~/.claude/skills/will-drafter
```
Then in any folder, run `claude` and say "help me write a will" (or `/will-drafter`). Update with `git -C ~/.claude/skills/will-drafter pull`.

**Claude Code (one project, pinned):** clone it into `<project>/.claude/skills/will-drafter`, or pin a release tag with your own dependency tooling. Releases are tagged `vX.Y.Z`; see `CHANGELOG.md`.

**Claude.ai / Claude desktop:** zip this folder without `.git` (`git archive --prefix=will-drafter/ -o will-drafter.zip HEAD`), then go to Settings → Capabilities → Skills → Upload skill. Start a chat and say "help me write a will."

**Any other AI:** paste `SKILL.md` as the first message, then paste the files from `references/` when it asks. (This works, but the full skill works better.)

## Tips
- Before you start, save your **beneficiary designations** (401k, IRA, life insurance, HSA) and a recent statement for each account as PDFs or screenshots in your working folder. Beneficiary forms override your will, and people often misremember who they named, sometimes an ex-spouse.
- Run it twice: once to draft, then in a fresh session say "audit my estate plan." A second pass, or a different AI model, catches different things.
- If you'll see an attorney, ask for the **attorney brief**. It turns the review into a short sign-off.
- Never put passwords or crypto seed phrases in the folder; just note where they're kept. What you share goes to your AI provider, so consider turning off training on your data in its privacy settings.
- Couples: do it together. The skill checks what happens to each person's family after the second death. It offers a 50/50 mirror split or a contribution split (each family gets what its spouse brought), and can produce a fairness report comparing every death order.
- Uncertain estate size (stock-heavy, depends on life insurance paying)? Ask for conditional gifts: one funding account, capped amounts in priority order, an optional insurance trigger, and a minimum for the surviving spouse.
- Your answers are saved to `estate-plan/<name>/answers.md` in your working folder, so updating later is quick.
- Your personal info stays in your own folder. Nothing about you is stored in this skill.

## Contributing a state
See `references/states/_ADDING_A_STATE.md`. Add a file for your state and share it back.

## License
© 2026 Tyler Walters. Licensed under [Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/). The full text is in `LICENSE`.

You may use, share and adapt this skill, including commercially, as long as you **credit** "will-drafter by Tyler Walters" with a link to this repo, **note your changes**, and **release your adapted version under CC BY-SA 4.0** as well. Wills and other documents you generate with the skill are yours. The license covers the skill itself, not your output.

This skill produces drafts, not legal advice.

# Changelog

## v1.2.0 — 2026-12-26
- **Beneficiary-form pitfalls** (planning check 2): ex-spouse still named (ERISA overrides state divorce-revocation statutes for employer plans), required spousal waiver for 401(k)s and pensions, stale designations after marriage, no beneficiary named, minors named directly
- **Document-first intake** (Step 0): beneficiary designation printouts, account statements, deeds, and existing POAs and directives in the folder before the interview
- **Research log**: each law check recorded in `estate-plan/sources.md` with date, source URL, and result; entries older than a year are rechecked
- **Decisions section** in `answers.md`: each choice with the alternatives and the user's reason
- **Attorney brief** (`attorney-brief.md`, optional output) to make attorney review a short sign-off
- **Audit mode**: "audit my plan" reruns all checks without redrafting and reports findings by severity; a fresh-session audit is suggested before signing
- **Privacy and digital assets**: never record passwords or seed phrases, only where they're kept; one-time note that shared documents go to the AI provider; optional `digital-inventory.md`
- **Red flags**: serious illness or an urgent will goes to an attorney; blended-family flag names the QTIP trust option
- **Documents outside the will** (new planning check 15): immediate vs. springing POA, backup agents, statutory forms, unfunded trusts. Hygiene is now check 16.

## v1.1.0 — 2026-12-26
- **Guardians** (Article 2A): guardian of the person and of the property for minor children, with backups, optional reasons and upbringing wishes; matching interview questions and planning check 6
- **After-born and adopted children** (Article 1): three clause options, interview question, and planning check 6, tied to the state's omitted-child statute
- **Ademption** (Article 5): each gift of an item says whether it lapses or carries over to replacement property and proceeds; interview question and planning check 5
- **Per stirpes vs. per capita at each generation**: user chooses (with a worked example), template fallbacks take either, and Article 12 defines only the term used
- **Executor powers** (Article 2): adds investment and retention, business continuation or wind-up, tax elections, in-kind distribution, claim settlement, and hiring advisers; planning check 9 prunes powers that don't apply
- **Researching a new state** (`_ADDING_A_STATE.md`): adds electronic wills, Uniform Probate Code adoption, witness count, omitted children, ademption, default per-stirpes meaning, guardian terminology, and the probable-cause exception to no-contest clauses
- Oregon: adds electronic wills, non-UPC status, omitted children (ORS 112.405), ademption, and guardian/conservator notes, all marked **VERIFY**
- Opening declaration now states sound mind and free will

## v1.0.2 — 2026-12-24
- Relicense from MIT to **CC BY-SA 4.0**, a better fit for a prose skill, and it keeps adaptations open. v1.0.1 remains available under MIT.

## v1.0.1 — 2026-12-24
- Add MIT license

## v1.0.0 — 2026-12-24
First release as a standalone repo.
- Mirror-will drafting for couples with a three-scenario plan summary (together, spouse A first, spouse B first)
- **Contribution split** residuary option (Article 7, Option B): each family receives what its spouse contributed, whoever dies first; fraction fixed at the first death, applied at distribution
- **Conditional gifts** (Article 5 alternative): single funding account, ceilings with priority order, valuation at distribution, optional life-insurance trigger, spouse floor from all sources
- Planning checks 12–14: conditional gifts, mirror consistency, fairness review (`fairness-report.md`)
- Optional outputs: plan summary, fairness report, values snapshot with the survivor's A/B worksheet, advance directive worksheet, remains appointment
- Oregon: SB 1511 estate-tax change recorded as not passed (checked 2026-12-13)

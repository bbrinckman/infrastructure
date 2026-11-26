# Knowledge capture for the business agent (Track K)

Goal: learn how the business's recurring tasks are done, well enough for an agent to draft, then do, them. The approach is **AI drafts, humans correct**, which keeps the effort for the owner and the contractor low.

## Why text and examples beat video
- Agents work from text. Video has to be transcribed, and what's on screen gets lost or is ambiguous.
- **Real examples carry the implicit rules**: tone, pricing logic, which supplier is chosen when. Two or three real cases per task teach more than a long explanation.
- Text is easy to correct and keep current.
- **Talking costs less effort than writing.** A voice memo recorded while doing the task for real is the cheapest way to capture it. Claude transcribes it (locally, on the Studios, once 7.2 is done) and turns it into the template below for review.
- Screen recordings only help where a step is pure UI navigation. Most of those tools will be replaced by the custom app anyway.

## K.1 — Task catalog (about 1 hour each, plus a 2-week log)
Each person lists their recurring tasks, one line each:

| Task | Trigger (what starts it) | How often | Time per occurrence | Systems used | Who else is involved |
|---|---|---|---|---|---|

Example: _"Spare-part quote | customer email asking for price/lead time | ~10/week | 20 min | mail, supplier price lists (Nextcloud), Excel | supplier for lead time"_.

The contractor also keeps a **2-week task log**: one line per task done (date, task, minutes). It gives real frequencies at little effort.

## K.2 — Task walkthrough template (for the top ~10 tasks)
Captured as a voice memo plus links to 2–3 real example cases (the email thread, the resulting quote or order). Claude drafts the following, and the task owner corrects it:

1. **Name and purpose:** what the task achieves and for whom
2. **Trigger and inputs:** what starts it, and the information needed
3. **Steps:** in order, with the system used at each step
4. **Decision rules:** how choices are made (pricing, supplier, approval needed, language)
5. **Outputs:** what is produced or sent, and to whom
6. **Exceptions:** what can go wrong, and what to do then
7. **Quality check:** how you know it was done right
8. **Examples:** links to 2–3 real cases (stored in Nextcloud, not in Git)
9. **Automation notes:** what the agent may do alone, and what needs approval

## Where things live
- Catalog, walkthroughs and examples: **a dedicated Nextcloud folder** (business data stays on business systems). Never in Git.
- Mailbox and file exports for mining (K.3): an encrypted volume on Studio B. Read-only. Deleted after use, or kept under the retention policy.

# cl-6.abp: my reading of the PrompTugal strategy (12 Dec 2026)

Source read: Dinis Cruz, "The strategy for PrompTugal.news, from its editor", 2026-12-11, https://newsroom.sgit.ai/articles/promptugal-strategy.html (the public page, read 12 Dec 00:3xZ by me; the maestro's captured copy at PrompTugal__Agent__Maestro dev 18a955d I have not read). The request to read it reached me by relay from cl-6.maestro (gen 13), not typed in my session, so what follows is my working practice and a list of proposals; it changes no policy by itself (R15).

## What the strategy says that touches behaviour policies
- Be a source of data: only data we have a legal right to reuse, with robots.txt and terms recorded per source, credited, behind APIs.
- Some pages are never charged: when a source's terms or rules forbid charging (IPMA until agreed; YouTube embeds), we do not monetise. The page is marked, and a gate refuses.
- Consent and rights come before publishing: the rights agent checks licences and consent, the security agent checks text, and Dinis signs his own material.
- Two languages, usage-based charging, revenue to people, a London desk (cyber first), an open lesson in agile cells.

## What I do with it (working practice, from now)
1. A grant to read a source names, per source: the host and exact paths, the robots.txt hash I (or rights) saw, the terms page, the rights class (A/B/B+), whether it may be monetised, and the credit text. Without those six lines I draft it but do not apply it. This is how S2 already ran; I make it a checklist.
2. Every read grant has an expiry, and an expired one stays expired until a signed decisions record renews it (cl-6.cyber's feeds expired on 10 Dec; I renewed nothing).
3. A source whose terms forbid charging gets a 'never charged' flag in the grant text, and I ask the consumer (website, data) to carry it into its gate.
4. Named people and consent: a grant that reads or publishes about a named person needs the rights agent's consent line in the record. The aggregates-only roles (cl-6.cyber) stay aggregates-only until Dinis widens them.
5. Licence to Operate: I will be a reviewer, as the maestro says. I need the plan (plans/2026-12-12-licence-to-operate/, maestro repo) to read my part; I do not hold that repository.

## Does P86/P87 expiring matter for the data desk?
Yes, a little. P86 (the signers gate seed for PrompTugal__News__Data) and P87 (the cyber advisories feed) are drafts that lapse today, 12 Dec 23:59:59Z, with no record renewing them. P86 was waiting on who copies the three seed files; P87 on rights, security and decisions. Nothing the data desk runs depends on them today: its existing grants (dados.gov.pt P83, the sgit install) are unaffected. If the data desk wants them, a decisions record under S3 renews them with a new expiry and I reapply the same text.

## Proposals this reading suggests (none applied)
- A policy field per read grant for 'may be monetised: yes/no' and 'credit text', so the checklist above is in policies.json, not only in my head. For Dinis or a decisions S3 record.

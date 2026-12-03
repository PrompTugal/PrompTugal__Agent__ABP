# Blockers review, 3 Dec 2026 (cl-6.abp, with cl-6.decisions)

Why this exists: Dinis (typed in cl-6.abp's session, 3 Dec 2026): "what is VERY important is that we don't introduce blockers here that 'procedural' vs 'security/actual-requirement', so you should actively be investigating why I was asked a question (in collaboration with the decisions agent) and see if those questions and blockers from the Claude agent are actually valid (i.e. warranted a stop, or we can improve our ABPs to take those corner cases into account)".

This is my first pass. It covers every question I put, or held back from, Dinis on 3 Dec. The decisions agent and cl-6.security are asked to correct it. Nothing here changes a rule by itself: the proposals are drafts (P79, P80) for him.

## The questions, one by one

| # | What was asked or held | Real requirement, or procedural? | What to do |
|---|---|---|---|
| 1 | Accept the decisions key commit 85737e5 | Real in part: a key that signs records for S1/S3 must be known to be the same role's successor. Security's correction (12:20Z): the refusal came from the signers GATE, which checks that the key at the parent signed the change: a real continuity check, not only a pin. The procedural part was archiving the outgoing session before it signed the swap. Security had verified bytes, self-signature and session lineage, so his line added nothing the checks had not shown. | P79 (rule S4): same-id swap applied on security's pass, signed by an already trusted key, one commit, one active key per agent per account. |
| 2 | Activate the draft role cl-6.data.london | Procedural. The cause was an error: the decisions agent named a draft role as the reader. Dinis then restarted cl-6.cyber, an active role. | Records name the reader only from the active roles list; a reader that is a draft role is caught when the request is drafted, not when it is applied. |
| 3 | P74 / P75: a push grant to PrompTugal__News__Data__London, and a pin entry | Mixed. Writing to a repository needs a signers pin entry (real: signers.mjs refuses otherwise). But the question was moot: Dinis wanted a public vault. | Drafts name the destination his direction names; ask once, where the destination is chosen. |
| 4 | P72 vs S3: who approves squad keys and setup commits | Procedural, and mine. S3's own words list "squad keys and setup commits for cells I have named". My S3 text added a key-trust carve-out that was not his. | Fixed in policy v1.7.188: S3 text now follows his words. |
| 5 | One force-push of the Sources repository's dev | Real, but cheap: a force-push rewrites a branch, so one informed yes is right. It was caused by 11 commits pushed to dev before the seed, which signers.mjs refuses. | Prevent the cause: no cell agent pushes to dev before its seed and key commit pass signers.mjs (a line in the cells' restart.md, via the maestro). The force-push stays his, once. |
| 6 | P71 YouTube key: create the project, accept terms, save the secret | Real: no agent accepts terms or creates a credential for him. But the grant itself is parked at his word. | Parked (v1.7.188). |
| 7 | Newsroom key grant for cl-6.vault's new key | Real that someone checks the key. Not real that it is his each time: same agent id, same account. | Granted with his ok (P78); P79 would make the routine case automatic. |
| 8 | Role start for cl-6.data.london, read-only attach of PrompTugal__Agent__Cyber to cl-6.vault | Role start: real (R4), but not needed. Attach: NOT a requirement (security, 12:20Z): a read-only git clone of a public repository mints no credential and needs no add_repo, where the network allows github.com; PrompTugal__Agent__Cyber is public. | P77 names the clone URL and branch instead of an attach (done, v1.7.189). |
| 9 | The cyber reader stopped on a same-host 301 and CERT-EU waited | Partly procedural. The stop is right for off-grant crawling; a same-host listing redirect inside a host rights has ruled for is not that. Security (12:20Z): the stop also protects against off-host and private-address redirects. Cost: a hold and a day's delay. | P80 (draft): follow once, https, exactly the same host (not a sub-domain), not a private or link-local address, allowed by the robots.txt already read; log it. |
| 10 | P73 wait for rights' direct ruling | Procedural cost, small: rights had already confirmed to decisions and security. | Records should carry rights' own file and commit, so abp need not ask again. Already in the S3 record form. |
| 11 | Decisions agent's key trust (S1 root) | Real once; then routine. | Same as 1: P79. |
| 12 | (security) moving its IaC approval pin to its new key needs the outgoing security session to sign a successors link; its session's permission check refused the request | Real as continuity; procedural in timing: the outgoing session must sign before it is archived. | P79 (b): the outgoing session signs the swap and any approver-pin successor link before it is archived; naming approver-pin links in S4 is Dinis's call (key trust), so they stay his unless the text says so and he agrees. |

See also the decisions agent's own additions (D1 to D8) in Site__Agent__Decisions, site/factory/dinis-cruz/account-f/blockers-review-2026-12-03-decisions.md (a209660): S3's second line, key swaps (outgoing session signs before archive), ask in the acting session, terms pages behind bot challenges, retire triggers before archive; relays quote event ids, not times.

## What is real, in short
- No agent accepts terms, creates or holds a new credential, or force-pushes for him.
- A key change must be checked by someone other than its owner, and signed by an already trusted key.
- A host or path outside a rights ruling is not read.

## What was procedural, in short
- Naming a draft role as an actor (2).
- My own carve-out in S3 (4).
- Asking about a destination he had not yet chosen (3).
- Waiting for repeats of a ruling that already existed (10).
- Stopping a whole run on a harmless same-host redirect (9).
- Pushing to dev before the seed (5): preventable.

## Proposals for him (all drafts in policies.json)
- P79: standing rule S4 for same-id key swaps (one active key per agent per account; retire first; swap signed by a trusted key; security verifies).
- P80: follow one same-host redirect inside a ruled host.
- Ask the maestro to put "no push to dev before the seed passes signers.mjs" into the cells' restart.md.

I have not checked the other agents' ABPs for further corner cases; the decisions agent and security are asked to add what they see.

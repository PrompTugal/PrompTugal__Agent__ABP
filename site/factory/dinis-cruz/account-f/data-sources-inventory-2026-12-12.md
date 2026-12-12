# cl-6.data: sources run in the capture phase (inventory from cl-6.data, 12 Dec 2026, News__Data fb6fec6)

Source: cl-6.data's message of 01:47Z 12 Dec (its own reading of each card and collector; I read none of them). Wakes 07:03 and 18:03 UTC, one request at a time. "Rights" is the ruling cl-6.data knows of; "?" = none known. Capture phase: hosts are recorded, not blocked (observe mode; Dinis, 6 Nov). Each source needs a grant (P99, draft) before enforcement; a source rights has ruled not cleared stops now.

| # | Source | Host(s) | Requests per wake | robots.txt | Terms (card) | Rights ruling | Status for me |
|---|---|---|---|---|---|---|---|
| 1 | base-gov-pt | dados.gov.pt | up to 3 data | read | IMPIC Outra (Domínio Público) | 6a3a19b, Addenda 8/9 | granted (P83) |
| 2 | eurostat-tourism | ec.europa.eu | 3, 2.5 s | no | Eurostat reuse with acknowledgement | ? | needs ruling |
| 3 | events-pt | www.cm-lagos.pt, cm-tavira.pt, teatrodasfiguras.pt (agendalx closed dc0f8b3) | a few per host | AgendaLX only | facts, own words, link | AgendaLX closed; others ? | needs ruling |
| 4 | IPMA x6 | api.ipma.pt | ~36 (city forecasts) | no | free, credited, not for profit; ruling waits on Dinis | ? | needs ruling; Dinis |
| 5 | meteoalarm-pt | feeds.meteoalarm.org | 1 | no | MeteoAlarm re-use terms | ? | needs ruling |
| 6 | adsb-faro | api.adsb.lol | 1 | no | ODbL | ? | needs ruling |
| 7 | cams | beachcam.meo.pt, meteorologia.aemtg.pt, www.portodelisboa.pt (skylinewebcams 'not read') | 1 each | no | register/cams.json | ? | needs ruling; collector must skip skylinewebcams |
| 8 | social | public.api.bsky.app | 5, each 403 | no | | ? | pause (403) |
| 9 | youtube-replays | www.googleapis.com | 1, 403 | no | class E, parked by Dinis | E | pause |
| 10 | tfl x4 | api.tfl.gov.uk | 1 each | no | TfL TDS (OGL-based) | ? | needs ruling |
| 11 | ea-flood, ea-thames-tide | environment.data.gov.uk | ~20 and 7, 2.5 s | no | OGL v3 | ? | needs ruling |
| 12 | carbon-intensity-london | api.carbonintensity.org.uk | 2 | no | CC BY 4.0 | ? | needs ruling |
| 13 | open-meteo-london | api.open-meteo.com | 1 | no | CC BY 4.0, free tier non-commercial | ? | needs ruling (non-commercial) |
| 14 | contracts-finder | www.contractsfinder.service.gov.uk | 6 | no | OGL v3 | ? | needs ruling |
| 15 | nvd-cve, nvd-kev | services.nvd.nist.gov | up to 4, 1; 7 s | no | NVD API terms | ? | needs ruling |
| 16 | cisa-kev | cisa.gov | | no | | not cleared (Addendum 7) | STOPPED; P98 (GitHub copy) draft |
| 17 | enisa-pubs, euvd | | | | | | WITHHELD, not read |
| 18 | storm-charles-archive | | once, 17 Nov | | | | not run |

My reading: only #1 has a grant of mine (P83). The rest run with no grant; cl-6.rights holds the rulings. I do not stop a source on my own say (capture phase); I ask rights to rule, source by source, and I write one grant per group when it does. Pause now: #8 and #9 (403 each wake), plus any source rights says it has not ruled.

## Rights' rulings (cl-6.rights, 12 Dec, direct; it read each robots.txt today)
- RULED, may continue: eurostat-tourism (ec.europa.eu robots sha fc082fc26f8bfdd4, group *; allowed /eurostat/api/dissemination/...; not /eurostat/SDMX/diss-web/rest/, /eurostat/tgm/, search or login; reuse authorised with the source acknowledged (Decision of 12 Dec 2011); credit 'Source: Eurostat'; one request per dataset per run); events-pt cm-lagos.pt (robots sha 848b423d7245; agenda pages only; facts, own words, link, read date; no descriptions, images or prices); KEV via https://raw.githubusercontent.com/cisagov/kev-data/develop/known_exploited_vulnerabilities.json (CC0; credit 'Source: CISA KEV catalogue, CC0 1.0; not endorsed by CISA or DHS'; P98); base-gov-pt (P83 stands).
- STOP NOW: open-meteo-london (robots 'User-agent: * Disallow: /'; non-commercial tier), social (403 each wake), cams skylinewebcams.com (robots Disallow /cams/: stays 'not read'); youtube-replays class E, parked.
- PAUSE until ruled: events-pt cm-tavira.pt and teatrodasfiguras.pt (R19 open with Dinis); IPMA x6 (Dinis decides; rights' view: reads may continue only for free pages, no licence chip, no charge; a person writes to IPMA); meteoalarm-pt; adsb-faro; tfl x4; ea-flood, ea-thames-tide; carbon-intensity-london; contracts-finder; nvd-cve. Rights reads the terms of tfl, ea, carbon-intensity, contracts-finder and nvd first.

## Rights, later on 12 Dec (cl-6.rights, Agent__Rights eb7135b, register/data-sources-inventory-12dec.md)
- NOW CLEAR: ea-flood and ea-thames-tide (environment.data.gov.uk): Open Government Licence; credit 'this uses Environment Agency flood and river level data from the real-time data API (Beta)'; robots star group disallows /pubutil/, /doc/, /data/ at the root only, /flood-monitoring/... is not disallowed; pace: ONE call to /flood-monitoring/data/readings?latest every 15 minutes (their advice), not station by station (so cl-6.data's ~20 and 7 GETs per wake do NOT fit: the collector must change); carbon-intensity-london (api.carbonintensity.org.uk): CC BY 4.0, credit National Energy System Operator (NESO), CC BY 4.0, changes noted; contracts-finder: OGL v3.0, robots 404, credit 'Contains public sector information licensed under the Open Government Licence v3.0', polite pace, no sole trader named.
- STILL PAUSED: nvd-cve (terms page is a JavaScript app; a person reads it in a browser); tfl x4 (terms page 403 to rights; D5 with Dinis). Any 403 or challenge returns a source to pause.

## Per-source details from cl-6.data (News__Data 539f123, 01:58Z 12 Dec; not read by me)
Security passes: only collectors cl-6.data changed since 1 Dec carry a pass by hash; the older ones (from data.b@, before cl-6.security existed) have none.
- base-gov-pt: dados.gov.pt/robots.txt, dataset API, IMPIC zip; up to 3 data requests, API 2 s, file 10 s, under 100 MB; collector sources/base-gov-pt/collect.mjs blob 6e1fdf7 (134f6f7), security passed (pace patch rev 2). Granted (P83).
- eurostat-tourism: ec.europa.eu/eurostat/api/dissemination/statistics/1.0/data/<tour_occ_nin2|tour_occ_ninraw|tour_occ_nim>; 3 GETs, 2.5 s; blob cc406d8 (ae8fe2f), security passed (iso fix). Rights: ruled. Row ready (S3 record still needed).
- events-pt cm-lagos.pt: /robots.txt then /municipio/eventos; 2 GETs; blob f3476a0 (pause patch, security sha256 f15f78b7). Rights: ruled. Row ready.
- events-pt cm-tavira.pt: data lists it 'ready to run' (wp-json tribe events, up to 5 pages; resume patch sha256 2747058b with security); rights says PAUSE (R19 open with Dinis). CONFLICT: paused until rights rules; data to confirm.
- ea-flood, ea-thames-tide: cleared by rights, but the collectors (blobs 90a981e, 0d76678) make ~20 and 7 calls and have no security pass: to be rewritten as ONE readings?latest call, passed, then granted.
- carbon-intensity-london: api.carbonintensity.org.uk/regional/regionid/13 and the 48 h forecast; 2 GETs, once a day; blob 8c7467d, no security pass. Cleared by rights; needs security's pass.
- contracts-finder: robots.txt, then /Published/Notices/OCDS/Search, 6 windows of 4 h, about 7 GETs a wake; blob 8c8c6d9, no security pass. Cleared by rights; needs security's pass.
- KEV (P98): waits on a decisions record.
- IPMA x6: data says 'abp's call'. It is not mine: Dinis decides (rights' view: free pages only, no licence chip, no charge; a person writes to IPMA).

## cm-tavira.pt and teatrodasfiguras.pt (cl-6.rights, 12 Dec, Agent__Rights 90240c9 stands)
- cm-tavira.pt: RULED (supersedes rights' earlier 01:47Z pause, written after cl-6.decisions read Dinis's 01:52:05Z words at source, 09a630a). robots.txt 404 on www.cm-tavira.pt (none; sha prefix 9448f8a1159c is of the 236-byte 404 page), no group naming Claude. No terms page; footer 'Todos os direitos reservados'; basis: a public body's own agenda, facts only. Paths: the tribe-events listing through wp-json (events list endpoint), up to 5 pages a wake, GET only; no event detail pages, images, search or login paths. Form: title (cut as for Lagos), date, place, organiser, link, read date; no descriptions, poster text, prices or performer names. Credit 'Source: Câmara Municipal de Tavira (cm-tavira.pt), <exact URL>, read <date>'. Monetise: pointers only. Pace: one request at a time, at least 2 s apart, identifying agent name; any 403, 429 or challenge stops the day and returns it to pause. Rights has not read the wp-json endpoint; cl-6.data's first-wake output goes to rights for a check. Collector: resume patch sha256 2747058b passed by security, not committed. Row ready (S3 record still needed).
- teatrodasfiguras.pt: STILL OFF. Dinis's words were 'if they allow us'; robots (Disallow /private/ only) show no refusal and no yes; a private organiser's 'all rights reserved' needs a written yes, which a person sends (draft in register/written-requests-drafts.md).

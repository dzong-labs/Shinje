---
title: UEBA pairs fixed attack rules with learned baselines over Sungma's events
type: note
summary: Shinje consumes events from Sungma, the ReBAC authorization service, and scores them two ways. Fixed rules drawn from MITRE ATT&CK work from day one; learned baselines find departures from each deployment's normal activity. Covers the candidate models, the public datasets, the event fields needed and how to keep an existing compromise out of the baseline.
status: evolving
created: 2026-12-23
---

# UEBA pairs fixed attack rules with learned baselines over Sungma's events

Shinje will consume an event stream from [Sungma](https://github.com/dzong-labs/Sungma), a relationship-based access control (ReBAC) service, and score the activity in it. Fixed rules catch behavior that is suspicious in any deployment. Learned baselines catch behavior that is unusual for one user or entity.

The score is an input to the RAdAC policy, which stays deterministic. The policy combines it with signals such as resource sensitivity, then allows, denies or requires stronger proof. This keeps each decision auditable and lets the policy define what happens when a score is stale or missing. Scoring runs asynchronously off the stream. A request reads the latest score, so model inference adds no latency to it.

## Attack signals that need no baseline

[MITRE ATT&CK](https://attack.mitre.org/) is a public catalog of adversary tactics and techniques. These signals apply its tactics to a ReBAC stream:

- **Enumeration** ([Discovery](https://attack.mitre.org/tactics/TA0007/)): a burst of checks across many objects, especially with a high "not member" rate.
- **Privilege escalation** ([Privilege Escalation](https://attack.mitre.org/tactics/TA0004/)): a subject granting itself access, or a grant that is used and then quickly removed.
- **Persistence** ([Persistence](https://attack.mitre.org/tactics/TA0003/)): new grants to dormant or newly created accounts.
- **Lateral movement** ([Lateral Movement](https://attack.mitre.org/tactics/TA0008/)): one identity suddenly reaching into unrelated parts of the graph.
- **Collection** ([Collection](https://attack.mitre.org/tactics/TA0009/)): a sharp rise in distinct sensitive objects accessed.
- **Honeytoken use**: any touch of a fake credential, record or resource planted to be found. This is a deception technique, not an ATT&CK tactic.

"Sudden", "dormant" and "sharp rise" start as fixed thresholds.

## Latent compromise

An attacker already present during training becomes part of the baseline. These measures reduce that risk:

- Run the fixed rules from day one, and exclude what they flag from training.
- Compare each account with peers in the same role. A compromised account can match its own history and still differ from its peers.
- Compare granted access with what the role needs. This requires no history.
- Look for regular, beacon-like timing. Legitimate automation looks similar.
- Keep a frozen older baseline beside the rolling one, so slow drift shows.

A patient attacker who uses legitimate access in ordinary amounts can pass all of these. Honeytokens and outside signals, such as endpoint alerts and threat intelligence, cover part of that gap.

## Candidate models

Start with per-user statistics or an isolation forest. A neural model has to catch something that baseline misses.

| Model | How it finds an anomaly | Fit |
|---|---|---|
| Per-user and peer-group statistics | Distance from the usual range | First baseline; easy to explain to an analyst |
| Isolation forest | Outliers separate from the rest in few random splits | First baseline over event features |
| Autoencoder | Trained to compress and rebuild normal data; rebuilds anomalies badly | Needs no labels; first neural model to try |
| Variational autoencoder | An autoencoder that learns a probability distribution | Gives a probabilistic score |
| Deep SVDD | Packs normal data into a tight sphere; flags what falls outside | Needs no labels |
| Self-organizing map | Places similar inputs together on a 2D grid | Clustering and visual exploration |
| LSTM or GRU | Learns event sequences; flags an unlikely next event | Per-user sequences; DeepLog is the known example |
| Graph neural network | Learns the graph of users and resources; flags unusual connections | Lateral movement; ReBAC data is already a graph |
| Transformer | Learns event sequences through attention | Long sequences; [LogBERT](https://arxiv.org/abs/2103.04475) applies it to system logs |

## Public datasets

No public dataset supplies a baseline for a deployment, because normal activity is specific to each one. Public data serves to build and benchmark the pipeline. Each deployment learns its baseline from its own stream, and simulated attacks injected into that stream test detection.

| Dataset | Contents | Use |
|---|---|---|
| [LANL Comprehensive, Multi-Source Cyber-Security Events](https://csr.lanl.gov/data/cyber1/) | 58 days of de-identified events from a real enterprise network: 1.6 billion events, 12,425 users, 17,684 computers, with labeled red-team events | Best fit: user-to-computer logins convert to subject, relation and object |
| [CERT Insider Threat Test Dataset](https://doi.org/10.1184/R1/12841247) | Synthetic logons, file access, email and device use, with org structure and labeled insider scenarios | Good fit: the org structure can seed a relationship graph |
| [Loghub](https://github.com/logpai/loghub): HDFS, BGL, Thunderbird | Hadoop and supercomputer system logs, the kind LogBERT was evaluated on | Poor fit: no user acting on a resource through a relationship |

Honeypots are another source of attack data. AWS runs [MadPot](https://www.aboutamazon.com/news/aws/amazon-madpot-stops-cybersecurity-crime), a network of decoys that lures attackers so their methods can be studied. Nearly everything a honeypot captures is suspicious, which eases the shortage of labeled attacks. Honeypots mostly see external scanning and exploitation, so they say little about insiders or compromised accounts.

## What Shinje needs from Sungma

Each check event needs:

- subject, relation and object
- result: member or not member
- timestamp
- the relationship path that proved a "member" answer
- a session or request ID

Shinje needs relationship changes as well as checks. A new grant followed by unusual access is a strong signal, and it takes both to see it.

Sungma's planned Watch service is meant to stream both: every change to facts and namespaces, and every check. Sungma's architecture and roadmap describe only the changelog so far.

## Open questions

- How Watch carries checks beside the changelog, and what order it guarantees between them.
- Which event fields Sungma will commit to publishing.

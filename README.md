# Growfinix Cybersecurity Internship — Task 1

## OSINT & Surface Reconnaissance

This repository contains my practical learning and demonstration evidence for Task 1 of the Growfinix Cybersecurity Internship.

## Objective

Practise passive reconnaissance workflows and learn how to document domain-related information, public search results, and possible exposure without treating unverified matches as confirmed findings.

## Tools used

- **Maltego Graph** — visualise relationships between domain, subdomain, and email entities.
- **Shodan** — practise hostname-based search.
- **theHarvester 5.0.0** — test passive collection using the crt.sh source.
- **nslookup** — inspect DNS records.

## Scope and important note

No specific authorised corporate mock domain, sandbox, or GitHub organisation was supplied for this exercise. Therefore:

- Nexora Technologies and the entities under `nexora.example` are fictional training data manually entered in Maltego.
- Live DNS and theHarvester practice queries used `example.com`.
- Search matches found on GitHub were not verified as belonging to Nexora Technologies.
- This repository is a training demonstration. It does not claim a confirmed vulnerability, exposed company asset, or credential leak.

## Work performed and observations

### 1. Maltego

Created a demonstration graph containing:
- `nexora.example` — simulated main domain.
- `mail.nexora.example` — simulated subdomain.
- `admin@nexora.example` — simulated email entity.

These entities were manually created to practise graph relationships; they were not discovered through live reconnaissance.

### 2. Shodan

Practised the query `hostname:example.com`. The search interface displayed 153,501 results. These results included unrelated hosts and do not establish assets belonging to Nexora Technologies. They are recorded only as a search-interface practice result, not as target findings.

### 3. GitHub public search

Searched for the simulated address `admin@nexora.example`. The captured interface showed code and commit search matches, but those matches were not verified as belonging to the fictional organisation. Password-like strings in third-party results were not copied, tested, or treated as valid credentials.

### 4. DNS lookups

Used `nslookup` to practise A/AAAA, MX, NS, TXT, SOA, CNAME-attempt, and reverse lookups against `example.com`. The observations are recorded in `Task1-DNS-Results.txt` and the evidence report. The CNAME attempt did not confirm a CNAME target.

### 5. theHarvester

Installed and tested theHarvester 5.0.0 using the crt.sh source against `example.com`. The captured run returned zero IPs, emails, people, and hosts for that source/query. An empty result from one source does not prove that no public information exists elsewhere.

## Repository contents

- `Growfinix_Task1_OSINT_Evidence_Report_Updated.pdf` — consolidated training evidence report.
- `ScreenShot/` — screenshots from the practical exercises.
- `Nexora Technologies _ Graph.html` — Maltego graph export.
- `Nexora-Technologies-OSINT-Final.html` — additional graph export.
- `Task1-DNS-Results.txt` — DNS command output.

## Limitations and next steps

The intended corporate-target mapping cannot be completed without an authorised mock target domain and, if applicable, an approved GitHub organisation or repository scope. If Growfinix provides these, the passive checks can be repeated within that approved scope and findings independently validated.

Never test, use, or attempt to log in with credentials discovered in public code. Record only the minimum necessary evidence and redact secrets.

## Conclusion

This exercise provided hands-on practice with Maltego, Shodan, GitHub public search, DNS lookups, and theHarvester. The available evidence demonstrates tool familiarisation and documentation, but does not establish confirmed exposure for a real organisation.

**Internship:** Growfinix Technology — Cybersecurity
**Task:** 1 — Open Source Intelligence (OSINT) & Surface Reconnaissance
**Report status:** Training / demonstration evidence

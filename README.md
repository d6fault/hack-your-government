# Can you hack your government?

Vulnerability disclosure policies and bug bounty programs are becoming standard across industry and government. Beginning with the U.S. Department of Defense in 2016, government agencies worldwide have implemented vulnerability disclosure programs. In the United States, CISA's Binding Operational Directive 20-01 (September 2020) required every federal agency to publish a VDP; in the EU, NIS2 Article 12 (2024) obliged every member state to designate a coordinated-disclosure coordinator.

This is a list of government agencies that have bug bounty programs or vulnerability disclosure policies. Please submit a pull request if any government agencies are missing from this list.

**Last full review: 1 December 2026.** Every link in this revision was fetched live during that review. Entries whose link could not be confirmed are marked `?` in Notes, and entries whose policy could not be read are marked `Unknown` in Recognition.

> **Note:** This list is not an invitation to hack any of the listed organizations. Ensure that you comply with all listed terms of an organization's vulnerability disclosure policy. Publishing a policy is not the same as authorizing testing: read the scope, the prohibited-activities list, and the disclosure timeline before you touch anything.

## How to read this list

| Type | Meaning |
|---|---|
| VDP | Vulnerability disclosure program. Report and get it fixed; no money. |
| Bug bounty | Pays money, either as a standing program or a time-limited event. |
| Coordinated disclosure | A national CERT or CSIRT accepts and coordinates reports but publishes no researcher-facing testing policy or safe harbor. |

**Recognition is a separate column**, because "VDP" said nothing about what the reporter actually gets. The values are:

| Value | Meaning |
|---|---|
| Hall of fame | A published, named list of acknowledged reporters exists or is promised: a wall of fame, a thanks page, or a bounty-platform leaderboard |
| Public credit | Named credit in advisories or an acknowledgement section, with no standing named list |
| CVE credit | The organisation is a CVE numbering authority and its policy says the reporter is credited in the CVE record |
| Award | A formal non-cash award, prize, ranking, certificate, or points scheme |
| Acknowledgment | The policy promises to acknowledge or thank the reporter, usually privately and within a stated number of business days |
| No public credit | The policy explicitly keeps the report or the reporter's identity confidential, or withholds credit |
| None stated | The policy does not address recognition at all. Common, and worth knowing |
| Unknown | The policy could not be read, so nothing is claimed |

Several values can apply at once and are joined with `+`. **"None" in the Rewards column means no money; it says nothing about recognition.** A program can pay nothing and still name you, and several do.

A "safe harbor" statement is the agency promising not to pursue legal action against good-faith research. Many government programs, including several national CERTs, offer **none** — that is called out in Notes where it is known.

### Recognition at a glance

Across the 277 program entries in the tables below:

| Recognition | Programs |
|---|---|
| Acknowledgment + No public credit | 87 |
| None stated | 66 |
| Acknowledgment | 39 |
| Hall of fame | 23 |
| No public credit | 13 |
| Unknown | 12 |
| Public credit | 10 |
| Acknowledgment + Public credit | 9 |
| Award | 5 |
| Hall of fame + Acknowledgment | 3 |
| Hall of fame + Award | 3 |
| Hall of fame + Public credit | 2 |
| Public credit + Award | 1 |
| Public credit + CVE credit | 1 |
| Award + Hall of fame | 1 |
| Award + Public credit + Hall of fame | 1 |
| Award + Public credit | 1 |

The pattern worth noting: a plain acknowledgement is the norm in the United States, where most federal policies promise to confirm receipt and then say they will not share your name without permission. A named hall of fame is concentrated in Europe and in programs that run on Bugcrowd or HackerOne. Several agencies state outright that they give no recognition at all, among them the Department of Transportation, the FAA, the National Mediation Board, the FHFA, the MCC and the Udall Foundation.

---

## United States: Federal

### Executive departments

| Organization | Type | Rewards | Recognition | Link | Notes |
|---|---|---|---|---|---|
| U.S. Department of Agriculture (USDA) | VDP | None | Acknowledgment + No public credit | https://www.usda.gov/vulnerability-disclosure-policy | Bugcrowd `usda-vdp`. Safe harbor |
| U.S. Department of Commerce | VDP | None | Acknowledgment + No public credit | https://www.commerce.gov/vulnerability-disclosure-policy | Umbrella for NOAA, USPTO, NIST, Census. The old `doc.gov` path no longer serves the policy |
| U.S. Department of Defense (DoD) | VDP | None | Acknowledgment + Public credit | https://hackerone.com/deptofdefense | HackerOne, run with DC3. Covers public DoD systems including `.mil` |
| U.S. Department of Defense (DoD) | Bug bounty | Varies | Acknowledgment + Public credit | https://hackerone.com/deptofdefense | "Hack the Pentagon" lineage: recurring, time-limited, invitation-only challenges |
| U.S. Department of Education (ED) | VDP | None | Acknowledgment | https://www.ed.gov/about/ed-overview/required-notices/vulnerability-disclosure-policy | The bare `/vulnerability-disclosure-policy` path now returns 403 |
| U.S. Department of Energy (DOE) | VDP | None | Acknowledgment + Public credit | https://www.energy.gov/cio/articles/vulnerability-disclosure-policy | Intake hosted at doe.responsibledisclosure.com |
| U.S. Department of Health and Human Services (HHS) | VDP | None | Hall of fame | https://www.hhs.gov/vulnerability-disclosure-policy | Covers FDA, CDC, NIH, CMS. Intake at hhs.responsibledisclosure.com |
| U.S. Department of Homeland Security (DHS) | VDP | None | Public credit | https://www.dhs.gov/vulnerability-disclosure-policy | Bugcrowd `dhs-vdp` |
| U.S. Department of Housing and Urban Development (HUD) | VDP | None | Acknowledgment | https://www.hud.gov/vulnerability-disclosure-policy | Implemented under HUD Handbook 2400.45 |
| U.S. Department of Justice (DOJ) | VDP | None | Acknowledgment + No public credit | https://www.justice.gov/jmd/vulnerability-disclosure-policy | Run by JMD/OCIO; covers components including the U.S. Marshals |
| U.S. Department of Labor (DOL) | VDP | None | Acknowledgment | https://www.dol.gov/vulnerability-disclosure-policy | Full safe harbor |
| U.S. Department of State | VDP | None | Acknowledgment + No public credit | https://www.state.gov/bureau-of-diplomatic-technology/vulnerability-disclosure-policy | HackerOne `us-department-of-state` |
| U.S. Department of the Interior (DOI) | VDP | None | Acknowledgment + No public credit | https://www.doi.gov/vulnerability-disclosure-policy | Bugcrowd `doi-vdp`; umbrella for NPS, BLM, BIA, USGS, FWS, Reclamation |
| U.S. Department of the Treasury | VDP | None | Acknowledgment | https://home.treasury.gov/vulnerability-disclosure-policy | Umbrella for the IRS and Treasury bureaus |
| U.S. Department of Transportation (DOT) | VDP | None | Acknowledgment + No public credit | https://www.transportation.gov/vulnerability-disclosure-policy | The `dot.gov` path now returns 403. FAA runs its own |
| U.S. Department of Veterans Affairs (VA) | VDP | None | Acknowledgment + No public credit | https://www.va.gov/vulnerability-disclosure-policy | Bugcrowd `va-vdp` |

### Major sub-agencies and components

| Organization | Type | Rewards | Recognition | Link | Notes |
|---|---|---|---|---|---|
| Centers for Medicare and Medicaid Services (CMS) | VDP | None | Acknowledgment + No public credit | https://security.cms.gov/learn/cms-vulnerability-disclosure-program-vdp | Bugcrowd `cms-vdp`; always open |
| Centers for Medicare and Medicaid Services (CMS) | Bug bounty | $250 to $7,000 | None stated | https://bugcrowd.com/engagements/cms-bbpublic | Bugcrowd. Launched 2 Dec 2025, **paused** as of Nov 2026. KYC required to be paid. Full safe harbor |
| Federal Aviation Administration (FAA) | VDP | None | Acknowledgment + No public credit | https://www.faa.gov/web_policies/vulnerability_disclosure_policy | DOT component |
| Federal Emergency Management Agency (FEMA) | VDP | None | Acknowledgment | https://www.fema.gov/about/website-information/vulnerability-disclosure-policy | DHS component. Current policy effective 12 Jun 2024 |
| U.S. Customs and Border Protection (CBP) | VDP | None | Unknown | https://www.cbp.gov/document/directives/vulnerability-disclosure-program-policy-and-rules-engagement | DHS component |
| Cybersecurity and Infrastructure Security Agency (CISA) | VDP platform and CVD program | None | None stated | https://www.cisa.gov/resources-tools/services/vulnerability-disclosure-policy-vdp-platform | Runs the shared federal VDP platform used by roughly 60 agencies, and the national coordinated vulnerability disclosure program |
| Defense Cyber Crime Center (DC3) | VDP | None | None stated | https://www.dc3.mil/Missions/Vulnerability-Disclosure/Vulnerability-Disclosure-Program-VDP/ | DoD component; operates the DoD VDP |
| National Park Service (NPS) | VDP | None | Acknowledgment + No public credit | https://www.nps.gov/aboutus/vulnerability-disclosure-policy.htm | DOI component; Bugcrowd `nps-vdp` |
| Bureau of Land Management (BLM) | VDP | None | Acknowledgment + No public credit | https://www.blm.gov/info/notices/vulnerability-disclosure | DOI component |
| Bureau of Indian Affairs (BIA) | VDP | None | Acknowledgment + No public credit | https://www.bia.gov/vulnerability-disclosure-policy | DOI component; Bugcrowd `bia-vdp` |
| Bureau of Reclamation | VDP | None | Acknowledgment + No public credit | https://www.usbr.gov/main/vulnerability/vulnerabilitydisclosure.html | DOI component; Bugcrowd `usbr-vdp` |
| U.S. Fish and Wildlife Service (FWS) | VDP | None | Acknowledgment + No public credit | https://www.fws.gov/vulnerability-disclosure-policy | DOI component |
| U.S. Geological Survey (USGS) | VDP | None | Acknowledgment + No public credit | https://www.usgs.gov/usgs-vulnerability-disclosure-policy | DOI component |
| Office of Surface Mining Reclamation and Enforcement (OSMRE) | VDP | None | Acknowledgment + No public credit | https://www.osmre.gov/vulnerability-disclosure-policy | DOI component |
| Internal Revenue Service (IRS) | VDP | None | Acknowledgment | https://www.irs.gov/about-irs/vulnerability-disclosure-policy | Treasury bureau. TIGTA audited the program in September 2024 |
| U.S. Marshals Service | VDP | None | Acknowledgment + No public credit | https://www.usmarshals.gov/vulnerability-disclosure-policy | DOJ component |
| U.S. Patent and Trademark Office (USPTO) | VDP | None | Acknowledgment + No public credit | https://www.uspto.gov/about-us/security/vulnerability-disclosure-policy | Commerce component |
| Ginnie Mae | VDP | None | Acknowledgment + Public credit | https://www.ginniemae.gov/site-policies/ginnie-mae-vulnerability-disclosure-policy | HUD corporation |
| U.S. Postal Service (USPS) | VDP | None | Acknowledgment + Public credit | https://www.usps.com/vulnerability-disclosure-policy/ | HackerOne `usps`. Launched 2021, scope expanded to `*.usps.gov` in 2024. Government-owned corporation |
| Amtrak | VDP | None | Unknown | https://hackerone.com/amtrak | National Railroad Passenger Corporation, government-owned |
| Smithsonian Institution | VDP | None | Acknowledgment + No public credit | https://www.si.edu/vulnerability-disclosure-policy | Trust instrumentality of the United States. **Explicitly offers no compensation**; 100-day disclosure window |
| USPS Office of Inspector General | VDP | None | Acknowledgment + No public credit | https://www.uspsoig.gov/vulnerability-disclosure-policy | Independent OIG |
| Federal Housing Finance Agency OIG | VDP | None | Acknowledgment + No public credit | https://www.fhfaoig.gov/vulnerability-disclosure-policy | Independent OIG |
| Tennessee Valley Authority OIG | VDP | None | No public credit | https://www.tvaoig.gov/sites/default/files/document/2024-05/Vulnerability-Disclosure-Policy_0.pdf | PDF |

### Independent agencies, boards, commissions, and government corporations

| Organization | Type | Rewards | Recognition | Link | Notes |
|---|---|---|---|---|---|
| Administrative Conference of the United States (ACUS) | VDP | None | Acknowledgment + No public credit | https://www.acus.gov/vulnerability-disclosure-policy | |
| Advisory Council on Historic Preservation (ACHP) | VDP | None | Acknowledgment + No public credit | https://www.achp.gov/vulnerability-disclosure-policy | |
| African Development Foundation (USADF) | VDP | None | Acknowledgment + No public credit | https://www.adf.gov/vulnerability-disclosure-policy | |
| American Battle Monuments Commission (ABMC) | VDP | None | Acknowledgment + No public credit | https://www.abmc.gov/vulnerability-disclosure-policy | |
| Armed Forces Retirement Home (AFRH) | VDP | None | Acknowledgment + No public credit | https://www.afrh.gov/vulnerability-disclosure-policy | |
| Barry Goldwater Scholarship and Excellence in Education Foundation | VDP | None | Acknowledgment + No public credit | https://goldwaterscholarship.gov/required-statements/vulnerability-disclosure-policy/ | Moved to the agency domain under /required-statements/; a scholarsapply.org mirror also serves it |
| Board of Governors of the Federal Reserve System | VDP | None | Acknowledgment + No public credit | https://www.federalreserve.gov/vulnerability-disclosure-policy | |
| U.S. Chemical Safety Board (CSB) | VDP | None | Acknowledgment + No public credit | https://www.csb.gov/vulnerability-disclosure-policy/ | Bugcrowd `csb-vdp` |
| Commission of Fine Arts (CFA) | VDP | None | Acknowledgment + No public credit | https://www.cfa.gov/vulnerability-disclosure-policy | |
| Commodity Futures Trading Commission (CFTC) | VDP | None | Acknowledgment | https://www.cftc.gov/vulnerability-disclosure-policy | |
| Consumer Financial Protection Bureau (CFPB) | VDP | None | Acknowledgment + No public credit | https://www.cfpb.gov/vulnerability-disclosure-policy | |
| Consumer Product Safety Commission (CPSC) | VDP | None | Acknowledgment + No public credit | https://www.cpsc.gov/vulnerability-disclosure-policy | |
| AmeriCorps | VDP | None | Acknowledgment + No public credit | https://americorps.gov/about/agency-overview/vulnerability-disclosure-policy | Corporation for National and Community Service |
| Council of the Inspectors General on Integrity and Efficiency (CIGIE) | VDP | None | Acknowledgment + No public credit | https://www.ignet.gov/vulnerability-disclosure-policy | |
| Court Services and Offender Supervision Agency (CSOSA) | VDP | None | Acknowledgment + No public credit | https://www.csosa.gov/vulnerability-disclosure-policy | Bugcrowd `csosa-vdp` |
| Defense Nuclear Facilities Safety Board (DNFSB) | VDP | None | Acknowledgment + No public credit | https://www.dnfsb.gov/vulnerability-disclosure-policy | Bugcrowd `dnfsb-vdp` |
| Denali Commission | VDP | None | Acknowledgment + No public credit | https://www.denali.gov/vulnerability-disclosure-policy | |
| Election Assistance Commission (EAC) | VDP | None | Acknowledgment + No public credit | https://www.eac.gov/vulnerability-disclosure-policy | Policy updated December 2025 |
| Environmental Protection Agency (EPA) | VDP | None | Acknowledgment + No public credit | https://www.epa.gov/privacy/vulnerability-disclosure-policy | |
| Equal Employment Opportunity Commission (EEOC) | VDP | None | None stated | https://www.eeoc.gov/vulnerability-disclosure-policy | Bugcrowd `eeoc-vdp` |
| Export-Import Bank of the United States (EXIM) | VDP | None | Acknowledgment + No public credit | https://www.exim.gov/vulnerability-disclosure-policy | |
| Farm Credit Administration (FCA) | VDP | None | Acknowledgment | https://www.fca.gov/vulnerability-disclosure-policy | |
| Farm Credit System Insurance Corporation (FCSIC) | VDP | None | Acknowledgment + No public credit | https://www.fcsic.gov/vulnerability-disclosure-policy | |
| Federal Communications Commission (FCC) | VDP | None | Acknowledgment + No public credit | https://www.fcc.gov/vulnerability-disclosure-policy | |
| Federal Deposit Insurance Corporation (FDIC) | VDP | None | Acknowledgment + No public credit | https://www.fdic.gov/policies/vulnerability/ | |
| Federal Energy Regulatory Commission (FERC) | VDP | None | Acknowledgment + No public credit | https://www.ferc.gov/vulnerability-disclosure-policy | |
| Federal Housing Finance Agency (FHFA) | VDP | None | Acknowledgment + No public credit | https://www.fhfa.gov/vulnerability-disclosure-policy | |
| Federal Labor Relations Authority (FLRA) | VDP | None | Acknowledgment + No public credit | https://www.flra.gov/vulnerability-disclosure-policy | |
| Federal Maritime Commission (FMC) | VDP | None | Acknowledgment + No public credit | https://www.fmc.gov/wp-content/uploads/2021/03/VulnerabilityDisclosurePolicy.pdf | HTML page was removed; policy now PDF only |
| Federal Mediation and Conciliation Service (FMCS) | VDP | None | Acknowledgment + No public credit | https://www.fmcs.gov/vulnerability-disclosure-policy | |
| Federal Mine Safety and Health Review Commission (FMSHRC) | VDP | None | Acknowledgment + No public credit | https://www.fmshrc.gov/vulnerability-disclosure-policy | |
| Federal Permitting Improvement Steering Council | VDP | None | Acknowledgment + No public credit | https://www.permitting.gov/vulnerability-disclosure-policy | |
| Federal Retirement Thrift Investment Board (FRTIB) | VDP | None | Acknowledgment + Public credit | https://www.frtib.gov/vulnerability-disclosure-policy | |
| Federal Trade Commission (FTC) | VDP | None | Acknowledgment | https://bugcrowd.com/engagements/ftc-vdp | Moved to Bugcrowd; the `ftc.gov` path was removed |
| General Services Administration (GSA) | VDP | None | Acknowledgment + No public credit | https://www.gsa.gov/vulnerability-disclosure-policy | Also HackerOne `gsa_vdp` |
| General Services Administration, Technology Transformation Services (GSA TTS) | Bug bounty | $250 to $3,000 | None stated | https://hackerone.com/gsa_bbp | HackerOne. The longest-running paid federal program; covers login.gov, cloud.gov, data.gov |
| Gulf Coast Ecosystem Restoration Council | VDP | None | Acknowledgment + No public credit | https://www.restorethegulf.gov/policies/ | Old path removed |
| Harry S Truman Scholarship Foundation | VDP | None | Hall of fame | https://www.truman.gov/vulnerability-disclosure-policy | |
| Institute of Museum and Library Services (IMLS) | VDP | None | Unknown | https://www.imls.gov/vulnerability-disclosure-policy | |
| Inter-American Foundation (IAF) | VDP | None | Unknown | https://www.iaf.gov/vulnerability-disclosure-policy/ | Page exists; blocked our automated fetch |
| James Madison Memorial Fellowship Foundation | VDP | None | Acknowledgment + No public credit | https://www.jamesmadison.gov/vulnerability-disclosure-policy | |
| Japan-United States Friendship Commission | VDP | None | Unknown | https://www.jusfc.gov/vulnerability-disclosure-policy | Redirect target unconfirmed `?` |
| Library of Congress | VDP | None | Acknowledgment | https://www.loc.gov/legal/security-copyright-and-privacy/vulnerability-disclosure-program/ | Legislative branch |
| Marine Mammal Commission (MMC) | VDP | None | Acknowledgment + No public credit | https://www.mmc.gov/vulnerability-disclosure-policy/ | |
| Merit Systems Protection Board (MSPB) | VDP | None | Acknowledgment + No public credit | https://www.mspb.gov/vulnerability-disclosure-policy/ | |
| Millennium Challenge Corporation (MCC) | VDP | None | Acknowledgment + No public credit | https://www.mcc.gov/vulnerability-disclosure-policy | |
| Morris K. Udall and Stewart L. Udall Foundation | VDP | None | Acknowledgment + No public credit | https://www.udall.gov/vulnerability-disclosure-policy | Updated April 2025 |
| National Aeronautics and Space Administration (NASA) | VDP | None | Acknowledgment + Public credit | https://www.nasa.gov/vulnerability-disclosure-policy | |
| National Archives and Records Administration (NARA) | VDP | None | Acknowledgment + No public credit | https://www.nara.gov/vulnerability-disclosure-policy | |
| National Capital Planning Commission (NCPC) | VDP | None | Acknowledgment | https://www.ncpc.gov/policies/vdp/ | Old path removed |
| National Council on Disability (NCD) | VDP | None | Acknowledgment + No public credit | https://www.ncd.gov/accountability/vulnerability-disclosure-policy/ | Old path removed |
| National Credit Union Administration (NCUA) | VDP | None | Acknowledgment | https://www.ncua.gov/vulnerability-disclosure-policy | |
| National Endowment for the Arts (NEA) | VDP | None | Acknowledgment + No public credit | https://www.arts.gov/vulnerability-disclosure-policy | |
| National Endowment for the Humanities (NEH) | VDP | None | Acknowledgment + No public credit | https://www.neh.gov/vulnerability-disclosure-policy | |
| National Labor Relations Board (NLRB) | VDP | None | Acknowledgment + No public credit | https://www.nlrb.gov/vulnerability-disclosure-policy | |
| National Mediation Board (NMB) | VDP | None | Acknowledgment + No public credit | https://nmb.gov/NMB_Application/index.php/vdp/ | |
| National Science Foundation (NSF) | VDP | None | Acknowledgment + No public credit | https://www.nsf.gov/vulnerability-disclosure-policy | |
| National Transportation Safety Board (NTSB) | VDP | None | Acknowledgment + No public credit | https://www.ntsb.gov/Pages/vulnerability-disclosure-policy.aspx | |
| Networking and Information Technology R&D (NITRD) National Coordination Office | VDP | None | Acknowledgment + No public credit | https://www.nitrd.gov/vulnerability-disclosure-policy/ | Interagency coordination office |
| Nuclear Regulatory Commission (NRC) | VDP | None | Acknowledgment + No public credit | https://www.nrc.gov/vulnerability-disclosure-policy | |
| Nuclear Waste Technical Review Board (NWTRB) | VDP | None | Acknowledgment + No public credit | https://www.nwtrb.gov/vulnerability-disclosure-policy | |
| Occupational Safety and Health Review Commission (OSHRC) | VDP | None | Acknowledgment + No public credit | https://www.oshrc.gov/vulnerability-disclosure-policy | |
| Office of Government Ethics (OGE) | VDP | None | Acknowledgment | https://www.oge.gov/vulnerability-disclosure-policy | |
| Office of Navajo and Hopi Indian Relocation (ONHIR) | VDP | None | Acknowledgment | https://www.onhir.gov/vulnerability-disclosure-policy | |
| Office of Personnel Management (OPM) | VDP | None | Acknowledgment | https://www.opm.gov/vulnerability-disclosure-policy | Bugcrowd `opm-vdp` |
| Office of Special Counsel (OSC) | VDP | None | Acknowledgment + No public credit | https://osc.gov/Vulnerability-Disclosure-Policy | Canonical policy, last updated March 2021. The path is case-sensitive and returns 404 to plain fetchers; the archived CISA registry lists a lowercase variant |
| Office of the Comptroller of the Currency (OCC) | VDP | None | Acknowledgment + No public credit | https://www.occ.gov/about/policies/vulnerability-disclosure-policy.html | Treasury bureau |
| Peace Corps | VDP | None | Acknowledgment + No public credit | https://www.peacecorps.gov/vulnerability-disclosure-policy/ | |
| Pension Benefit Guaranty Corporation (PBGC) | VDP | None | Acknowledgment + No public credit | https://www.pbgc.gov/vulnerability-disclosure-policy | |
| Postal Regulatory Commission (PRC) | VDP | None | Acknowledgment + No public credit | https://www.prc.gov/vulnerability-disclosure-policy | |
| Presidio Trust | VDP | None | Acknowledgment + No public credit | https://www.presidio.gov/presidio-trust/about/vulnerability-disclosure-policy | |
| Privacy and Civil Liberties Oversight Board (PCLOB) | VDP | None | Acknowledgment + No public credit | https://www.pclob.gov/vulnerability-disclosure-policy | |
| Railroad Retirement Board (RRB) | VDP | None | No public credit | https://www.rrb.gov/vulnerability-disclosure-policy | |
| Securities and Exchange Commission (SEC) | VDP | None | Acknowledgment + Public credit | https://www.sec.gov/vulnerability-disclosure-policy | Self-hosted |
| Selective Service System (SSS) | VDP | None | Acknowledgment + No public credit | https://www.sss.gov/vulnerability-disclosure-policy | |
| Small Business Administration (SBA) | VDP | None | No public credit | https://bugcrowd.com/engagements/sba-vdp | Bugcrowd. **Launched January 2025**; the `sba.gov` path was removed |
| Social Security Administration (SSA) | VDP | None | Acknowledgment | https://www.ssa.gov/vulnerability-disclosure-policy | |
| Social Security Advisory Board (SSAB) | VDP | None | Acknowledgment + No public credit | https://www.ssab.gov/vulnerability-disclosure/ | Old path removed |
| Surface Transportation Board (STB) | VDP | None | Acknowledgment + No public credit | https://prod.stb.gov/vulnerability-disclosure-policy | |
| Tennessee Valley Authority (TVA) | VDP | None | Acknowledgment + No public credit | https://www.tva.com/vulnerability-disclosure-policy | |
| U.S. AbilityOne Commission | VDP | None | Unknown | https://www.abilityone.gov/laws,_regulations_and_policy/ | The 2021 policy PDF has been removed from the site; the agency laws, regulations and policy page is the surviving reference |
| U.S. Access Board | VDP | None | Acknowledgment | https://www.access-board.gov/about/vulnerability-disclosure-policy/ | Old path removed |
| U.S. Agency for Global Media (USAGM) | VDP | None | Acknowledgment + No public credit | https://www.usagm.gov/vulnerability-disclosure-policy/ | |
| U.S. Agency for International Development (USAID) | VDP | None | Unknown | https://www.usaid.gov/vulnerability-disclosure-policy | Agency wound down through 2025; functions transferred to the Department of State from July 2025. USAID remains a statutory entity in closeout, and its IT systems are still covered by this policy |
| U.S. Arctic Research Commission (USARC) | VDP | None | Acknowledgment + Public credit | https://arctic.gov/vulnerability-disclosure-policy/ | |
| U.S. Commission on Civil Rights (USCCR) | VDP | None | Acknowledgment + No public credit | https://www.usccr.gov/vulnerability-disclosure-policy | |
| U.S. Interagency Council on Homelessness (USICH) | VDP | None | Acknowledgment + No public credit | https://www.usich.gov/vulnerability-disclosure-policy | |
| U.S. International Development Finance Corporation (DFC) | VDP | None | Acknowledgment + No public credit | https://www.dfc.gov/vulnerability-disclosure-policy | |
| U.S. International Trade Commission (USITC) | VDP | None | Acknowledgment + No public credit | https://www.usitc.gov/vulnerability-disclosure-policy | |
| U.S. Section of the International Boundary and Water Commission | VDP | None | Acknowledgment + No public credit | https://www.state.gov/vulnerability-disclosure-policy/ | Covered by the Department of State policy |
| U.S. Trade and Development Agency (USTDA) | VDP | None | Unknown | https://www.ustda.gov/vulnerability-disclosure-policy | |
| Administrative Office of the U.S. Courts | VDP | None | Acknowledgment + No public credit | https://www.uscourts.gov/privacy-security-policy/vulnerability-disclosure-policy | Judicial branch |

**Federal note:** the Department of Defense VDP covers NSA systems, so there is no separate NSA-branded program. The Intelligence Community is exempt from BOD 20-01 and publishes no public VDP.

---

## United States: States, territories, and local government

State-level coverage has roughly doubled since the previous revision. The old list had nine US entries in this section; there are now more than twenty programs, and several are statewide rather than single-agency.

### State and territorial programs

| Organization | Type | Rewards | Recognition | Link | Notes |
|---|---|---|---|---|---|
| State of California (CDT) | VDP | None standing | Hall of fame | https://bugcrowd.com/engagements/cdt-vdp-pro | Bugcrowd. Launched 2021, now covers roughly 150 state and city entities under `*.ca.gov`. Full safe harbor. A limited paid crowdsourced test ran separately in 2022 |
| State of Maryland (DoIT) | VDP | None | Hall of fame + Acknowledgment | https://doit.maryland.gov/services/cybersecurity/vulnerability_disclosure_program/Pages/default.aspx | Bugcrowd. The widest-reaching state VDP in the US: a 2025 state directive extends it to executive agencies plus local government and schools on the state network. Full safe harbor |
| State of New York (ITS) | VDP | None | Acknowledgment | https://its.ny.gov/vulnerability-disclosure | Covers `ny.gov` and state public IP space, including the DMV. Published October 2026 |
| State of New Jersey (NJCCIC) | VDP | None | Hall of fame + Acknowledgment | https://www.cyber.nj.gov/report/vulnerability-disclosure/vulnerability-disclosure-policy | Self-hosted form. Covers 30+ executive-branch entities including the Motor Vehicle Commission, Treasury, and State Police. 120-day disclosure window |
| State of Georgia (GTA/OIS) | VDP, invitation only, plus private paid bounty | Bounty up to $25,000 per vulnerability | None stated | https://gta.georgia.gov/cybersecurity-1/governance-risk-and-compliance/vulnerability-disclosure-program | Researcher membership is by invitation under an MOU. The paid bounty ran on the Georgia Gateway benefits portal through HackerOne and paid roughly $200,000, the first US state benefits-portal bounty |
| State of Minnesota (MNIT) | VDP | None | None stated | https://mn.gov/mnit/assets/Vulnerability-Disclosure-Policy_State-of-MN_MNIT_tcm38-552936.pdf | Statewide VDP under executive order 22-20, effective December 2022. PDF |
| Minnesota Secretary of State | VDP | None | Hall of fame + Acknowledgment | https://www.sos.mn.gov/about-the-office/about-the-office/vulnerability-disclosure-program/ | Election VDP, separate from the MNIT statewide program, on Bugcrowd |
| Iowa Secretary of State | VDP | None standing | Hall of fame + Public credit | https://sos.iowa.gov/vulnerability-disclosure-program | Bugcrowd, launched 2020. Paid components ran in 2022 and 2024 but the current policy pays nothing |
| Ohio Secretary of State | VDP | None | Hall of fame | https://www.ohiosos.gov/vulnerability-disclosure | Launched 2020 as the first state election VDP. Also on HackerOne. Scope excludes the rest of ohio.gov |
| South Carolina Election Commission | VDP | None | Acknowledgment | https://scvotes.gov/resources/vulnerability-disclosure-program/ | Election VDP coordinated with the election-sector ISAC. Covers scvotes.gov and the state voter registration system |
| Idaho Secretary of State | VDP | None | Acknowledgment | https://sos.idaho.gov/vulnerability-disclosure-policy/ | Election VDP, launched 2022 |
| New Hampshire Secretary of State | VDP | None | Acknowledgment | https://www.sos.nh.gov/vulnerability-disclosure-program | Election VDP, mandated by state law |
| State of Maine (MaineIT) | VDP | None | None stated | https://www.maine.gov/oit/sites/maine.gov.oit/files/inline-files/VulnerablityScanningProcedure.pdf | Policy revised September 2026; explicitly authorizes independent good-faith research. PDF |
| Commonwealth of Pennsylvania, Department of State | VDP | None | Unknown | https://www.pa.gov/agencies/dos/ | Reporting channel for the Department of State. Not statewide `?` |
| State of Delaware (DTI) | VDP | None | No public credit | https://delaware.gov/responsible-disclosure/ | Self-hosted form. The previous list graded this as partial safe harbor; it is now the narrowest of the state policies |
| District of Columbia (OCTO) | VDP | None | Acknowledgment | https://octo.dc.gov/publication/responsible-disclosure-policy | Full safe harbor, 3-business-day acknowledgement. Launched 2017, the earliest US local program |

### Local government programs

| Organization | Type | Rewards | Recognition | Link | Notes |
|---|---|---|---|---|---|
| City of New York (NYC Cyber Command) | VDP | None | Hall of fame | https://nyc.responsibledisclosure.com/hc/en-us | Launched October 2023. Covers NYC public IP space plus `nyc.gov` and `cityofnewyork.us`. Researchers are credited, not paid |
| City of Los Angeles | VDP | None | Hall of fame | https://hackerone.com/city_of_los_angeles_vdp | HackerOne, full safe harbor. Launched March 2023; wildcards `*.lacity.gov` and `*.lacity.org` |
| City of Seattle | VDP | None | Acknowledgment | https://www.seattle.gov/documents/Departments/Tech/Surveillance/POL208-VulnerabilityDisclosure_Policy%20%281%29.pdf | Policy POL-208. PDF |
| Metro Nashville and Davidson County | VDP | None | Acknowledgment | https://www.nashville.gov/sites/default/files/2025-09/ISM-19-Vulnerability-Disclosure-Policy.pdf | Policy ISM-19; authorizes good-faith research on `*.nashville.gov`. PDF |
| Cuyahoga County, Ohio | VDP | None | Acknowledgment | https://cuyahogacounty.gov/information-technology/security/disclosure | Web form plus security.txt. Limited legal protection |
| Anne Arundel County, Maryland | VDP | None | Hall of fame | https://www.aacounty.org/oit/vulnerability-disclosure-program | HackerOne; `*.aacounty.org`. Explicitly no payment |
| Howard County, Maryland | VDP | None | Hall of fame | https://www.howardcountymd.gov/News111424 | HackerOne. Covers county systems including water and election support |
| Polk County, Oregon | VDP | None | Acknowledgment | https://www.polkcountyor.gov/704/Vulnerability-Disclosure-Policy | Election-sector ISAC reporting partner, adopted 2023 |
| Douglas County, Oregon | VDP | None | Acknowledgment | https://www.douglascountyor.gov/DocumentCenter/View/21476/Vulnerability-Disclosure-Policy-PDF | Anonymous reports accepted |
| Collier County Sheriff's Office, Florida | VDP | None | Hall of fame | https://www.colliersheriff.org/my-ccso/vulnerability-disclosure-program | Bugcrowd |
| Fairfax County Public Schools, Virginia | VDP | None | Acknowledgment | https://www.fcps.edu/vulnerability-disclosure-program | Narrow scope: fcps.edu and fcpsschools.net |
| City of O'Fallon, Illinois | VDP | None | Acknowledgment | https://www.ofallon.org/665/Computer-System-Vulnerability-Disclosure | Explicitly no payment |
| City of Humble, Texas | VDP | None | None stated | https://www.cityofhumbletx.gov/report-a-security-vulnerability/ | No express safe harbor |
| City of Ironwood, Michigan | VDP | None | None stated | https://ironwoodmi.gov/vulnerability-disclosure/ | Contact-only disclosure page |
| Seadrift Police Department, Texas | VDP | None | Acknowledgment | https://www.seadrifttx.org/1291/Vulnerability-Disclosure-Policy-VDP | Criminal-justice information systems |
| Wayne County Board of Elections, Ohio | VDP | None | Acknowledgment | https://www.waynecountyoh.gov/vulnerability/ | Election-sector ISAC |
| Trumbull County Board of Elections, Ohio | VDP | None | Acknowledgment | https://boe.co.trumbull.oh.gov/pdfs/Trumbull%20Board%20of%20Elections%20VDP%20policy.pdf | Election-sector ISAC, adopted 2023 |
| Guernsey County Board of Elections, Ohio | VDP | None | Acknowledgment | https://boe.guernseycounty.gov/documents/guernsey-county-vulnerability-disclosure-policy-july-31-2024/ | Election-sector ISAC, dated July 2024 |
| Union County Board of Elections, Ohio | VDP | None | Acknowledgment | https://www.unioncountyohio.gov/media/Agencies/Board%20of%20Elections/VDP%20participant%20policy%20final%20082022.pdf | Election-sector ISAC |
| Municipal Services Commission, New Castle, Delaware | VDP | None | Acknowledgment | https://newcastlemsc.delaware.gov/vulnerability-disclosure-policy/ | Municipal utility |

**Local note:** dozens of small US cities and counties publish a `security.txt` contact but no researcher-authorizing policy. Those accept reports without granting authorization and are not listed here. No US territory and no tribal government was found to run a public VDP.

---

## International: Europe

### EU institutions and bodies

| Organization | Type | Rewards | Recognition | Link | Notes |
|---|---|---|---|---|---|
| European Commission (DIGIT) | VDP | None | Public credit | https://commission.europa.eu/legal-notice/vulnerability-disclosure-policy_en | Full safe harbor. Scope `*.ec.europa.eu`, `*.commission.europa.eu`, ASN 42848. 3-business-day response |
| European Commission open-source bounties | Bug bounty | Up to €5,000 per project; framework worth up to €7.7M | Hall of fame | https://www.yeswehack.com/news/european-commission-tender-won-yeswehack | YesWeHack framework renewed 2025. Recurring public programs include BIND 9, Jenkins, Nextcloud, Keycloak, ImageMagick, OpenProject |
| CERT-EU | Coordinated disclosure | None | None stated | https://cert.europa.eu/coordinated-vulnerability-disclosure-policy | Umbrella policy for all EU institutions, bodies, offices and agencies. 30/60/90-day staged disclosure. No safe harbor clause stated |
| ENISA | VDP | None | Hall of fame | https://www.enisa.europa.eu/responsible-disclosure-policy | Hall of recognition. ENISA is also a CVE numbering authority |
| ENISA European Vulnerability Database (EUVD) | Coordinated disclosure infrastructure | n/a | None stated | https://www.enisa.europa.eu/news/consult-the-european-vulnerability-database-to-enhance-your-digital-security | NIS2 Article 12 database, operational May 2025. Not a VDP |
| European Commission, Cyber Resilience Act Article 14 reporting | Coordinated disclosure, regulatory | n/a | None stated | https://digital-strategy.ec.europa.eu/en/policies/cra-reporting | Mandatory reporting from 11 September 2026: 24-hour early warning, 72-hour notification, 14-day final report |
| European Central Bank | Coordinated disclosure | None | No public credit | https://www.ecb.europa.eu/services/using-our-site/responsible-disclosure/html/index.en.html | 90-day embargo. States it runs no reward programme |
| EASA (aviation sector) | VDP with safe harbor | None stated | None stated | https://www.easa.europa.eu/en/eccsa/eccsa-request-assistance-vulnerability-disclosure | Grants safe harbor to good-faith reporters and coordinates with vendors |

Europol, Frontex, the EBA, the European Parliament and the Council of the EU have no agency-specific VDP; the CERT-EU umbrella applies to them.

### National governments

| Organization | Type | Rewards | Recognition | Link | Notes |
|---|---|---|---|---|---|
| Netherlands, NCSC-NL | VDP | Non-cash (thank-you gift) | Hall of fame | https://www.ncsc.nl/en/services/report-a-vulnerability | Full safe harbor. CVE numbering authority, wall of fame, 60-day target |
| Netherlands, central government (Rijksoverheid) | VDP | Non-cash | None stated | https://www.rijksoverheid.nl/service/kwetsbaarheid-melden | Same NCSC process. Still live; the previous revision should have kept this entry, not questioned it |
| Netherlands, Belastingdienst (tax administration) | VDP | None, explicitly no money | Hall of fame | https://www.belastingdienst.nl/wps/wcm/connect/bldcontenten/standaard_functies/individuals/contact/data-leak-vulnerability-abuse-computer-systems/coordinated-vulnerability-disclosure/coordinated-vulnerability-disclosure-cvd-rewards | Hall of fame and a trophy |
| United Kingdom, NCSC Vulnerability Reporting Service | VDP | None | Hall of fame | https://vulnerability-reporting.service.security.gov.uk/ | Accepts reports on behalf of UK government departments. 5-day response, 10-day triage. Replaces the old NCSC page |
| United Kingdom, NCSC own systems | VDP | None | None stated | https://hackerone.com/ncsc_uk | `*.ncsc.gov.uk` |
| United Kingdom, Home Office | VDP | None | None stated | https://www.gov.uk/guidance/report-a-vulnerability-on-a-home-office-system | Via HackerOne. The Department for Business and Trade runs an equivalent |
| France, ANSSI / CERT-FR | Coordinated disclosure | None | None stated | https://cert.cyber.gouv.fr/services/ | Conditional legal protection under the Digital Republic Law. Report via the ANSSI declaration form |
| France, DINUM (FranceConnect, ProConnect, Tchap) | Bug bounty | Up to €30,000 | Hall of fame | https://demarche.numerique.gouv.fr/commencer/public-bug-bounty-1 | YesWeHack. Recurring |
| France, France Identité and health agencies | Bug bounty | Roughly €2,000 and up by severity | Hall of fame | https://france-identite.gouv.fr/articles/france-identite-lance-son-bug-bounty-public.html | YesWeHack programs |
| Germany, BSI / CERT-Bund | Coordinated disclosure | None, explicitly no financial compensation | Hall of fame | https://www.bsi.bund.de/DE/IT-Sicherheitsvorfall/IT-Schwachstellen/Schwachstellenmeldungen/Schwachstellenmeldungen.html | Hall of fame. Legal basis is the BSI Act; safe harbor is a guideline expectation, not a statute |
| Belgium, CCB | Coordinated disclosure | None standing | None stated | https://ccb.belgium.be/cert/vulnerability-reporting-ccb | Full safe harbor under the NIS2 law of April 2024 |
| Belgium, CCB Hack the Government | Bug bounty event | Prizes; 2024 top prize worth over €10,000 | None stated | https://ccb.belgium.be/news/ethical-hackers-put-security-digital-government-test | Recurring annual event: 2024, 2025, and 2026 (November 2026 ran 12 systems and validated 305 findings) |
| Luxembourg, CIRCL | Coordinated disclosure | None | Public credit | https://www.circl.lu/pub/coordinated-vulnerability-disclosure/ | NIS2 Article 12 coordinator |
| Ireland, NCSC-IE | VDP | None | Hall of fame + Public credit | https://www.ncsc.gov.ie/cvdreport/ | Safe harbor for the NCSC's own systems; intermediary for others |
| Denmark, DDIS | VDP | Token of appreciation | None stated | https://fe-ddis.dk/vulnerability-disclosure.txt | Agency-level policy only; no national researcher VDP located |
| Norway, Kartverket | VDP | None (hall of fame) | Hall of fame | https://vdp.kartverket.no/responsible-disclosure-policy.txt | Agency-level only; no national researcher VDP located |
| Sweden, CERT-SE | Coordinated disclosure | None | None stated | https://www.cert.se/coordinatedvulnerabilitydisclosure/ | No explicit safe harbor |
| Finland, NCSC-FI / Traficom | Coordinated disclosure | None | Acknowledgment | https://www.kyberturvallisuuskeskus.fi/en/our-services/tilannekuva-ja-verkostojohtaminen/vulnerability-coordination/coordinated-vulnerability-disclosure-cvd-process | No safe harbor stated |
| Iceland, CERT-IS | Coordinated disclosure | None | None stated | https://cert.is/um-okkur/rfc-2350/ | No researcher safe harbor located |
| Estonia, RIA / CERT-EE | VDP plus paid bounty pilot | €3,000 to €4,000 documented in the 2022 pilot | Unknown | https://cert.ee/.well-known/disclosure-policy.html | Current reward range unconfirmed `?` |
| Latvia, CERT.LV | VDP | None | Public credit | https://www.cert.gov.lv/en/about-us/responsible-disclosure-policy | Reporting platform at cvd.cert.lv |
| Lithuania, NKSC | Coordinated disclosure | None | None stated | https://www.nksc.lt/pranesti-spraga.html | Safe harbor conditional on the stated rules |
| Poland, CERT Polska / NASK | Bug bounty | Pool of 1,000,000 PLN; up to 20,000 PLN per high-severity finding | Public credit | https://cert.pl/en/cvd/ | Launched November 2026 on its own platform at hack.cert.pl. Payouts require Polish tax residency |
| Czechia, NUKIB / GovCERT.CZ | Coordinated disclosure | None | No public credit | https://nukib.gov.cz/cs/kontakty/cvd-politika/ | Safe harbor stated |
| Czechia, Ministry of Regional Development | Bug bounty | €1,000 critical, €500 high | Hall of fame | https://www.hckrt.com/Catalog/Program?alias=mmr | Hackrate platform. Launched May 2025, paused March 2026 |
| Slovakia, NBU / SK-CERT | Coordinated disclosure | None | None stated | https://www.nbu.gov.sk/politika-pre-zodpovedne-oznamovanie-zranitelnosti/ | |
| Hungary, NCSC Hungary / NKI | Coordinated disclosure | None | None stated | https://incidens.nki.gov.hu/ | No standalone formal policy confirmed `?` |
| Romania, DNSC / CERT-RO | Coordinated disclosure | None | None stated | https://dnsc.ro/pagini/CVD | |
| Bulgaria, CERT Bulgaria | Coordinated disclosure | None | None stated | https://www.govcert.bg/en/ | Detailed public policy unconfirmed `?` |
| Croatia, NCSC-HR / CERT.hr | Coordinated disclosure | None | None stated | https://ncsc.hr/hr/prijava-ranjivosti | |
| Slovenia, SI-CERT | Coordinated disclosure | None | No public credit | https://www.cert.si/koordinirano-razkrivanje-ranljivosti/ | |
| Serbia, SRB-CERT / RATEL | Coordinated disclosure | None | None stated | https://www.cert.rs/files/shares/RFC2350v3-SRB-CERT.pdf | Finder-facing policy unconfirmed `?` |
| Ukraine, CERT-UA / SSSCIP | Coordinated disclosure | None | None stated | https://www.kmu.gov.ua/ | Formal CVD framework in place; policy PDF published by the government `?` |
| Moldova, Cybersecurity Agency / CERT-Gov MD | Coordinated disclosure | None | None stated | https://asc.gov.md/cadrul-national | |
| Austria, CERT.at / GovCERT Austria | Coordinated disclosure | None | No public credit | https://www.cert.at/de/services/schwachstelle-melden/ | National CVD policy 2026. No general safe harbor |
| Austria, City of Vienna | Bug bounty | $200 to $3,500 | Hall of fame | https://digitales.wien.gv.at/bugbounty/ | Bugcrowd. Launched January 2025. Full safe harbor. Municipal, not national |
| Switzerland, BACS (formerly NCSC.ch) | Coordinated disclosure plus federal bounty | Federal bounty range unconfirmed `?` | Public credit | https://www.bacs.admin.ch/en/framework-conditions-and-rules-cvd | Federal bounty run through Bug Bounty Switzerland. No legal safe harbor under Swiss law |
| Italy, ACN / CSIRT Italia | Coordinated disclosure | None | None stated | https://www.acn.gov.it/portale/csirt-italia/cvd | Safe harbor unconfirmed `?` |
| Spain, INCIBE-CERT | VDP | None (hall of fame) | Public credit | https://www.incibe.es/en/incibe-cert/about-us/vulnerability-disclosure-policy | Spanish CNA. No explicit safe harbor |
| Portugal, CNCS / CERT.PT | Coordinated disclosure | None | None stated | https://www.cncs.gov.pt/pt/certpt/rfc-2350-en/ | Statutory safe harbor reported for good-faith research |
| Greece, EL-CSIRT | Coordinated disclosure | None | None stated | https://cyber.gov.gr/ | Safe harbor unconfirmed `?` |
| Malta, CSIRTMalta / MDIA | Coordinated disclosure | Possible, amount unconfirmed `?` | None stated | https://digitalskills.mdia.gov.mt/skills-intelligence/the-national-coordinated-vulnerability-disclosure-policy/ | |
| Cyprus, National CSIRT-CY | Coordinated disclosure | None | None stated | https://www.csirt.cy/ | No standalone formal policy confirmed `?` |
| Turkey, USOM / TR-CERT | Coordinated disclosure | None | None stated | https://www.usom.gov.tr/bildirim | No standalone researcher VDP confirmed `?` |
| Jersey, Jersey Cyber Security Centre | Coordinated disclosure | None | None stated | https://jcsc.je/report-a-vulnerability/ | Replaces the old gov.je page, which now serves no policy content |

Georgia (the country) has no reachable national VDP page and is omitted.

---

## International: Asia-Pacific

| Organization | Type | Rewards | Recognition | Link | Notes |
|---|---|---|---|---|---|
| Australia, ASD / ACSC | Coordinated disclosure | None | None stated | https://www.cyber.gov.au/report-a-vulnerability | National reporting service. Partial safe harbor only: a limited-use obligation stops the information being used for regulatory purposes, but there is no blanket immunity |
| New Zealand, NCSC | Coordinated disclosure | None, expressly no bounty | None stated | https://www.ncsc.govt.nz/report/how-to-report-a-vulnerability/coordinated-vulnerability-disclosure-policy/ | 45-day disclosure clock. **Explicitly offers no safe harbor** |
| Japan, IPA and JPCERT/CC | Coordinated disclosure | None; annual Best Reporter award | Public credit + Award | https://www.ipa.go.jp/en/security/vulnerabilities/partnership.html | The Information Security Early Warning Partnership. Report to IPA, JPCERT/CC coordinates, JVN publishes. No legal safe harbor stated |
| Taiwan, TWCERT/CC | VDP plus paid event rounds | Event rounds pay NT$3,000 to NT$100,000 by severity | Public credit + CVE credit | https://www.twcert.org.tw/en/cp-59-98-f496f-2.html | Standing policy with a 90-day clock and a CVE numbering authority. The paid rounds are separate national vulnerability-hunting events |
| Taiwan, HITCON ZeroDay | VDP | None | Hall of fame | https://zeroday.hitcon.org/about | Non-profit community platform and the main route for website vulnerabilities, including government sites |
| Hong Kong, HKCERT | Coordinated disclosure | None | None stated | https://www.hkcert.org/incident-reporting | Government-sponsored through the HKPC. No formal VDP or bounty |
| Singapore, GovTech | VDP | None | Acknowledgment | https://www.tech.gov.sg/report-vulnerability/ | Covers all government internet-facing applications. **Explicitly no safe harbor**: no exemption from the Computer Misuse Act. Also on YesWeHack |
| Singapore, GovTech Crowdsourced Vulnerability Discovery Programme | Bug bounty | US$250 to US$5,000; special bounty up to US$150,000 | Award + Hall of fame | https://www.tech.gov.sg/products-and-services/for-citizens/crowdsourcing/crowdsourced-vulnerability-discovery-programme/ | Seasonal invitation-only rounds plus a year-round reward programme. More than US$150,000 paid historically |
| Singapore, CSA / SingCERT | Coordinated disclosure | None | None stated | https://www.csa.gov.sg/resources/singcert/csa-as-a-cve-numbering-authority--cna-/ | Responsible vulnerability disclosure, CVE numbering authority. Report via go.gov.sg/vulnreport |
| South Korea, KISA / KrCERT/CC | Bug bounty | Up to KRW 10,000,000 per vulnerability | Hall of fame | https://knvd.krcert.or.kr/overview/bugbounty | National vulnerability reward system running since 2012, reviewed quarterly. Open to Korean participants. Reporting indicates the 2026 budget was exhausted and payments paused |
| South Korea, KISA Hack the Challenge | Bug bounty event | Up to KRW 1,000,000 per finding plus ministerial awards | Award | https://www.hackthechallenge.kr/ | Season 1 ran June to November 2025. A 2026 always-on white-hat pilot has a KRW 20,000,000 pool |
| Malaysia, MyCERT / CyberSecurity Malaysia | Coordinated disclosure | None | Public credit | https://www.mycert.org.my/portal/full?id=6ccc6fe0-f16e-4979-8bd4-17a25205ee1c | Acknowledgement offered. No cash, no stated safe harbor |
| Indonesia, BSSN VVIP Program | VDP | None (certificate) | Award | https://vvip-program.bssn.go.id/ | Voluntary Vulnerability Identification and Protection Program for public-sector systems. Testing only on pre-approved targets |
| Philippines, DICT Safe Harbour Policy and Bug Bounty Program | Bug bounty plus conditional safe harbor | Severity-based, set per agency | Award + Public credit + Hall of fame | https://www.ncert.gov.ph/ | Established by DICT circular in 2026. First pilot agency was the Department of Social Welfare and Development. Conditional safe harbor `?` |
| Thailand, NCSA / ThaiCERT | Coordinated disclosure | None | None stated | https://www.thaicert.or.th/en/support-coordination-activities/ | No public testing rules, no safe harbor, no bounty |
| Vietnam, VNCERT/CC | Coordinated disclosure | None current | None stated | https://vncert.vn/ | Incident intake. A time-limited national bug bounty campaign ran in 2021 to 2022 and has ended |
| India, CERT-In | Coordinated disclosure | None | Public credit | https://www.cert-in.org.in/RVDCP.jsp | Responsible Vulnerability Disclosure and Coordination Policy. 120-day target. **No safe harbor**: reporting does not imply exemption |
| India, NCIIPC | VDP | Recognition; a separate critical-infrastructure pen-test scheme pays up to INR 1,000,000 | Acknowledgment | https://nciipc.gov.in/RVDP.html | Responsible Vulnerability Disclosure Program for Critical Information Infrastructure. This was requested in an open issue on the original repository |
| India, UIDAI (Aadhaar) | Bug bounty | Severity-based, amounts not published | None stated | https://www.uidai.gov.in/ | Structured programme launched March 2026 with 20 vetted researchers. Assets are the UIDAI website, myAadhaar, and the Secure QR app |
| Pakistan, PKCERT Cyber Patriot Program | VDP | None in the VDP; a 2026 competition proposed PKR 2,700,000 in prizes | Award + Public credit | https://pkcert.gov.pk/cyber-patriot-program.asp | Explicit good-faith safe harbor subject to conditions; anonymous reporting allowed |
| Bangladesh, BCSI National VDP | VDP | None stated | Acknowledgment | https://bcsi.gov.bd/nvdp/ | Launched December 2024. Invitation-only for verified researchers; safe harbor claimed but no legal immunity text |
| Bangladesh, BGD e-GOV CIRT | Coordinated disclosure | None | None stated | https://www.cirt.gov.bd/service | Incident response and VAPT service, not a researcher VDP |
| Sri Lanka CERT | Coordinated disclosure | None | None stated | https://www.cert.gov.lk/ | Incident intake only |
| China, CNCERT/CC and CNVD | VDP plus paid crowd-testing | Points redeemable for gifts; crowd-test projects pay, for example CNY 10,000 critical | Hall of fame + Award | https://www.cnvd.org.cn/ | **Not a conventional voluntary VDP.** The 2021 vulnerability regulation mandates reporting to the ministry within 48 hours, bars pre-patch disclosure and proof-of-concept publication, and bars sharing with foreign parties. Treat as non-voluntary |
| China, CNNVD | VDP | Historical contribution payments of CNY 20,000 to 50,000 | Award | https://www.cnnvd.org.cn/ | Ministry of State Security-overseen database. Content not machine-readable; treat as unconfirmed `?` |
| Bhutan, GovTech Agency / BtCIRT | VDP | Not stated | Unknown | https://tech.gov.bt/vulnerability-disclosure-program/ | Page loads with minimal content `?` |
| Maldives, NCSA | VDP | None (verifiable certificates) | Award | https://hub.ncsa.gov.mv/resources/bug-bounty-program | Non-commercial, CVSS-based tiering, no express safe harbor |

Nepal, Mongolia, Macau, and the Pacific island states have no public researcher VDP that could be confirmed.

---

## International: Middle East

| Organization | Type | Rewards | Recognition | Link | Notes |
|---|---|---|---|---|---|
| Israel, Israel National Cyber Directorate | VDP | None published | Public credit | https://www.gov.il/en/pages/cve_policy | CVE numbering authority, 90-day disclosure. No explicit legal safe harbor. Its 2024 report shows 1,207 reports from 313 researchers |
| United Arab Emirates, Cyber Security Council | VDP plus a national bug bounty programme | Policy is non-monetary; the bounty programme pays per program | Award | https://u.ae/en/about-the-uae/strategies-initiatives-and-awards/policies/cyber-activities/National-Vulnerability-Disclosure-Policy | National policy updated July 2026. The National Bug Bounty Programme platform URL could not be confirmed `?` |
| Saudi Arabia, NCA | Vulnerability reporting plus national bounty platform | Per-program on bugbounty.sa; over SAR 5,000,000 earned platform-wide | Hall of fame + Award | https://nca.gov.sa/en/services/report-a-security-vulnerability/ | National platform at bugbounty.sa is run by the Saudi Federation for Cybersecurity |
| Jordan, NCSC Bug Bounty JO | Bug bounty | Financial rewards confirmed, no published range | None stated | https://ncsc.jo/AR/Pages/Bug_Bounty_JO | National platform launched 2023. The bugbounty.jo domain returned an SSL error `?` |
| Qatar, NCSA / Q-CERT | Coordinated disclosure | None | None stated | https://qcert.ncsa.gov.qa/services/vulnerability-management | Vulnerability management services for critical sectors; no public researcher VDP |
| Bahrain, NCSC | Coordinated disclosure | None | None stated | https://www.ncsc.gov.bh/ | Incident reporting only |
| Oman, OCERT | Coordinated disclosure | None | None stated | https://cert.gov.om/ | Incident intake only |
| Egypt, EG-CERT | Coordinated disclosure | None | None stated | https://egcert.eg/ | Incident response, VAPT and red-team services for government and critical infrastructure; no public VDP |
| Morocco, DGSSI / maCERT | Coordinated disclosure | None | None stated | https://www.dgssi.gov.ma/en/ | Reporting to the DGSSI is required for critical vulnerabilities but there is no public VDP |
| Tunisia, tunCERT / ANCS | Coordinated disclosure | None | None stated | https://www.ancs.tn/fr/vulnerabilites | Publishes advisories; no bounty |

---

## International: Africa

| Organization | Type | Rewards | Recognition | Link | Notes |
|---|---|---|---|---|---|
| Kenya, KE-CIRT/CC | VDP | None published | None stated | https://ke-cirt.go.ke/report-a-vulnerability/ | Anonymous reporting offered. The national NCSA also runs a coordinated disclosure form |
| Nigeria, ngCERT | Coordinated disclosure | None | No public credit | https://cert.gov.ng/vulnerability-report/individual | Runs coordinated disclosure and CVE support under an RFC 2350 policy published in 2025 |
| South Africa, Cybersecurity Hub (CSIR) | Coordinated disclosure | None | None stated | https://www.cybersecurityhub.gov.za/ | National CSIRT; incident coordination only |
| Ghana, Cyber Security Authority / CERT-GH | Coordinated disclosure | None | None stated | https://www.csa.gov.gh/cert-gh | National point of contact; advisories only |
| Rwanda, NCSA / Rw-CSIRT | Coordinated disclosure | None | None stated | https://cyber.gov.rw/ | Incident reporting and a CVD mechanism |
| Mauritius, CERT-MU | Coordinated disclosure | None | None stated | https://cert-mu.govmu.org/cert-mu/ | Intake form hosted on the government e-service portal |

---

## International: Latin America and the Caribbean

| Organization | Type | Rewards | Recognition | Link | Notes |
|---|---|---|---|---|---|
| Chile, CSIRT Nacional / ANCI | VDP | None (hall of fame and an acknowledgement letter) | Hall of fame + Award | https://csirt.gob.cl/servicios/reporte-ciudadano/ | **Conditional statutory safe harbor** under Article 55 of Law 21.663. The strongest VDP found in the region |
| Dominican Republic, CNCS / CSIRT-RD | VDP | None | Hall of fame | https://cncs.gob.do/divulgacionresponsable/ | Conditional safe harbor for good-faith research; scope `*.gob.do` and `*.gov.do`; 90-day non-disclosure; launched January 2024 |
| Brazil, GSI / CTIR Gov | Coordinated disclosure | None | None stated | https://www.gov.br/gsi/pt-br/assuntos/ctir | RFC 2350 coordinator for the federal administration. No dedicated researcher VDP or bounty. The electoral court runs separate time-limited public tests of the voting system |
| Argentina, CERT.ar | Coordinated disclosure | None | None stated | https://www.argentina.gob.ar/ciberseguridad/certar/reportar-incidente | The incident form explicitly includes reporting a vulnerability, but there is no VDP, safe harbor or bounty |
| Colombia, ColCERT | Coordinated disclosure | None | No public credit | https://www.colcert.gov.co/ | Report by email with PGP |
| Mexico, CERT-MX (Guardia Nacional) | Coordinated disclosure | None | Unknown | https://www.gob.mx/gncertmx | National CERT. Note that cert.org.mx is UNAM-CERT, a university team, not the government CERT |
| Peru, CNSD | Coordinated disclosure | None | No public credit | https://www.gob.pe/14084-reportar-incidentes-de-seguridad-digital | Ethical-hacking services exist but only for public-institution representatives |
| Uruguay, CERTuy / AGESIC | Coordinated disclosure | None | None stated | https://www.gub.uy/agencia-gobierno-electronico-sociedad-informacion-conocimiento/tramites-y-servicios/servicios/certuy | Incident management and vulnerability analysis for public bodies |
| Costa Rica, CSIRT-CR | Coordinated disclosure | None | No public credit | https://www.micitt.go.cr/micitt/csirt-cr-rfc-2350 | RFC 2350 incident description |
| Panama, CSIRT Panama | Coordinated disclosure | None | None stated | https://cert.pa/ | Incident intake |
| Jamaica, JaCIRT | Coordinated disclosure | None | No public credit | https://www.cirt.gov.jm/index.php/form/report-an-incident | A national disclosure framework is in progress but no operational VDP yet |
| Trinidad and Tobago, TT-CSIRT | Coordinated disclosure | None | None stated | https://ttcsirt.gov.tt/ | Incident response and vulnerability assessment; no researcher-facing VDP |
| Regional, CSIRTAmericas (OAS/CICTE) | Coordination network | None | None stated | https://www.csirtamericas.org/en | 54 CSIRTs across 22 countries. Not an operational disclosure policy |

---

## Paid government bug bounties: current snapshot

| Program | Jurisdiction | Reward | Recognition | Status (December 2026) |
|---|---|---|---|---|
| GSA Technology Transformation Services | United States | $250 to $3,000 | None stated | Open, longest-running paid federal program |
| CMS Public Bug Bounty Program 2026 | United States | $250 to $7,000 | None stated | Paused |
| DoD Hack the Pentagon challenges | United States | Varies | Acknowledgment + Public credit | Recurring, time-limited, invitation only |
| Maryland Hack the State | United States | Undisclosed | Hall of fame + Acknowledgment | Two events run, 2024 and 2026 |
| Georgia Gateway benefits portal | United States | Up to $25,000 per vulnerability | None stated | Ran in 2023, roughly $200,000 paid |
| European Commission open-source programs | EU | Up to €5,000 per project | Hall of fame | Recurring |
| DINUM FranceConnect, ProConnect, Tchap | France | Up to €30,000 | Hall of fame | Recurring |
| CERT Polska / NASK | Poland | 1,000,000 PLN pool | Public credit | Launched November 2026 |
| City of Vienna | Austria | $200 to $3,500 | Hall of fame | Open since January 2025 |
| Belgium Hack the Government | Belgium | Prizes | None stated | Annual event |
| Czech Ministry of Regional Development | Czechia | €1,000 critical | Hall of fame | Paused March 2026 |
| Singapore GovTech | Singapore | US$250 to US$150,000 | Award + Hall of fame | Seasonal plus year-round |
| South Korea KISA | South Korea | Up to KRW 10,000,000 | Hall of fame | Payments reported paused in 2026 |
| Taiwan NICS vulnerability-hunting rounds | Taiwan | NT$3,000 to NT$100,000 | Public credit + CVE credit | Recurring events |
| India UIDAI | India | Not published | None stated | Launched March 2026 |
| Saudi Arabia bugbounty.sa | Saudi Arabia | Per program | Hall of fame + Award | Open |
| Philippines DICT SHPBBP | Philippines | Per agency | Award + Public credit + Hall of fame | Launched 2026 |

---

## Moved, retired, or corrected since the previous revision

| Entry | Previous link | Now |
|---|---|---|
| Department of Commerce | `https://www.doc.gov/vulnerability-disclosure-policy` | `https://www.commerce.gov/vulnerability-disclosure-policy` |
| Department of Energy | `https://doe.responsibledisclosure.com/hc/en-us` | `https://www.energy.gov/cio/articles/vulnerability-disclosure-policy` (the intake portal is still live) |
| Department of Education | `/vulnerability-disclosure-policy` | `/about/ed-overview/required-notices/vulnerability-disclosure-policy` |
| Department of Transportation | `https://www.dot.gov/vulnerability-disclosure-policy` | `https://www.transportation.gov/vulnerability-disclosure-policy` |
| Department of Justice | `https://www.justice.gov/vulnerability-disclosure-policy` | `https://www.justice.gov/jmd/vulnerability-disclosure-policy` |
| Department of the Treasury | `https://www.treasury.gov/vulnerability-disclosure-policy` | `https://home.treasury.gov/vulnerability-disclosure-policy` |
| Department of State | `https://www.state.gov/vulnerability-disclosure-policy/` | `https://www.state.gov/bureau-of-diplomatic-technology/vulnerability-disclosure-policy` |
| Environmental Protection Agency | `/vulnerability-disclosure-policy` | `/privacy/vulnerability-disclosure-policy` |
| National Science Foundation | `/vulnerability-disclosure-policy` | `/policies/digital/vulnerability-disclosure` |
| Federal Maritime Commission | `/vulnerability-disclosure-policy/` | PDF only |
| Federal Trade Commission | `/vulnerability-disclosure-policy` | Bugcrowd `ftc-vdp` |
| Gulf Coast Ecosystem Restoration Council | `/vulnerability-disclosure-policy` | `https://www.restorethegulf.gov/policies/` |
| National Capital Planning Commission | `/vulnerability-disclosure-policy` | `/policies/vdp/` |
| National Council on Disability | `/vulnerability-disclosure-policy` | `/accountability/vulnerability-disclosure-policy/` |
| Small Business Administration | `/vulnerability-disclosure-policy` | Bugcrowd `sba-vdp` (relaunched January 2025) |
| Social Security Advisory Board | `/vulnerability-disclosure-policy` | `/vulnerability-disclosure/` |
| U.S. Access Board | `/vulnerability-disclosure-policy` | `/about/vulnerability-disclosure-policy/` |
| Office of Special Counsel | `/vulnerability-disclosure-policy` | https://osc.gov/Vulnerability-Disclosure-Policy |
| U.S. AbilityOne Commission | `https://www.abilityone.gov/laws,_regulations_and_policy/documents/` | https://www.abilityone.gov/laws,_regulations_and_policy/ |
| Barry Goldwater Scholarship Foundation | `https://goldwaterscholarship.gov/vulnerability-disclosure-policy/` | `https://goldwaterscholarship.gov/required-statements/vulnerability-disclosure-policy/` |
| Ohio Secretary of State | `/vulnerability-disclosure-policy/` | `/vulnerability-disclosure` |
| Iowa Secretary of State | `/pdf/IOWA_SOS_VDP_Policy.pdf` | `https://sos.iowa.gov/vulnerability-disclosure-program` |
| Delaware | `/help/responsible-disclosure.shtml` | `https://delaware.gov/responsible-disclosure/` |
| District of Columbia | OCTO PDF attachment | `https://octo.dc.gov/publication/responsible-disclosure-policy` |
| UK NCSC | `https://www.ncsc.gov.uk/section/about-this-website/vulnerability-disclosure` | Replaced by the government-wide Vulnerability Reporting Service |
| Government of Jersey | `https://www.gov.je/Pages/DisclosurePolicy.aspx` | `https://jcsc.je/report-a-vulnerability/` (the old page still returns 200 but serves no policy) |
| Netherlands NCSC and central government | flagged in the previous revision | Both are still live and were wrongly questioned; no change needed |
| EU-FOSSA 2 | project site | Project ended; bounty function superseded by the 2025 YesWeHack framework |

---

## Notable absences

No public researcher-facing VDP or bounty could be confirmed for these. They are listed so the absence is recorded rather than guessed at.

**United States.** The Intelligence Community and ODNI are exempt from the federal VDP directive and publish nothing. NIST publishes the federal VDP guidance but runs no consumer-facing program. No US territory (Puerto Rico, Guam, US Virgin Islands, American Samoa, Northern Mariana Islands) and no tribal government was found to run a public VDP. Among states, no public VDP was found for Alabama, Alaska, Arizona, Arkansas, Colorado, Florida, Hawaii, Indiana, Kansas, Kentucky, Louisiana, Michigan, Mississippi, Missouri, Montana, Nebraska, Nevada, New Mexico, North Carolina, North Dakota, Oklahoma, Oregon, Rhode Island, South Dakota, Tennessee, Utah, Vermont, Virginia, Washington, West Virginia, Wisconsin, or Wyoming. Connecticut's 2026 bill to create a state bounty died in committee. Among large cities, none of Chicago, San Francisco, Boston, Austin, Denver, Phoenix, Houston, Miami-Dade, Portland, Atlanta, Dallas, San Jose, Detroit or Philadelphia publishes one.

**Elsewhere.** Georgia (the country), Nepal, Mongolia, Macau, Qatar, Bahrain, Kuwait, Oman, Egypt, Morocco, Tunisia, South Africa, Ghana, Nigeria, Rwanda, Mauritius, Brazil, Argentina, Colombia, Peru, Uruguay, Costa Rica, Panama, Jamaica and Trinidad and Tobago run intake or coordination channels without a researcher-facing policy or reward.

---

## How this revision was produced

Every link above was fetched during a single review on 1 December 2026, using live HTTP requests and a rendered-content crawler. Status was recorded for each URL. Where a site blocked the automated fetch with a bot rule but the page is known to be live, the row is marked accordingly. Entries that could not be confirmed carry a `?` in Notes rather than a guessed URL.

The Recognition column comes from a separate audit of every policy page in December 2026, which read each program's own wording on credit rather than inferring it from the program type. Where a policy was silent, the value is `None stated` rather than a guess, and where a policy could not be read at all the value is `Unknown`.

Two caveats worth stating plainly. First, a policy page is not an authorization: several programs listed here, including the national CERTs of New Zealand, Singapore and India, state explicitly that they grant no safe harbor, and testing their systems may still be an offence. Second, government URLs churn. At least nine federal policy paths moved or were removed in the two years before this revision, and the same rate of change should be expected after it.

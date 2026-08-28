# Where this came from

Catalogue entry [#314](https://forum.sproutos.me) in r/ideabank, ranked
**26 of 100** by `ops/rank/rank100.py` with score 6
(signals: artefact, compulsion; source: consumer-appstore).

> #314 — Amateur radio: a licensed hobby with an exam, and every app rates 3.86 to 4.17

## Product
Software for radio amateurs. From the US App Store today:
| App | Rating / ratings |
|---|---|
| Amateur Radio Toolkit | **4.02 / 367** |
| RepeaterBook | **4.17 / 243** |
| Ham Radio Toolbox | 4.74 / 172 |
| EchoLink | **3.98 / 40** |
| Callsign Search | 4.18 / 38 |
| Echo: Global SDR Receiver | 5.00 / 28 |
| HamSphere | 3.86 / 7 |

**The best-known apps in the hobby rate 3.98–4.17.** In a catalogue where hobby apps routinely rate 4.7+, this is unusual.

## Why it works
Amateur radio has every property this catalogue looks for and none of the software to match:
- **It is licensed.** You must pass an exam to transmit — the #180 shape, with a lifelong callsign as the credential
- **It has registers**: callsign databases, repeater directories, band plans, licence conditions. All public, all fragmented
- **It has logs**: contacts must be logged, and awards (DXCC, WAS) are earned by confirming logged contacts against other operators' logs — a **verification problem**, which is a genuinely interesting technical job
- **It is international**, with different licence classes and band privileges per country
> The apps rate ~4.0 because they are hobby projects by operators, not products. **A licensed hobby with public registers, mandatory logging and an award system is exactly the structure that has worked repeatedly elsewhere in this catalogue** (#246 pilot logbooks at 4.93, #288 diving) — and here it is being served at 4.02.

## Market
Small but committed and global, with an older, technical, spending demographic. Declining in some countries and growing in others; the emergency-communications role keeps it institutionally relevant.

## Niche
- **Licence exam preparation** — the compulsory-exam shape, per country, per class. This catalogue's most repeatable finding (#180, #204, #254, #299) and it applies directly
- **Logging with award tracking and confirmation**, done properly and cross-platform (LoTW, eQSL and Clublog are the existing infrastructure)
- **Repeater and band-plan data per country**, which is a public-register aggregation problem (#253, #295)
- **Adjacent licensed radio users**: marine VHF (a licensed certificate), aviation radio, PMR business radio licensing, drone operator registration and remote-pilot certificates. **Drone licensing in particular is new, growing fast, and mandatory in the UK and EU** — a young register with no incumbent tooling

## Why we might not win
Small market and a culture that builds its own tools for free. **The drone-operator adjacency is the growth one** — same regulatory structure, brand-new, mandatory, expanding, and with a population that expects to buy apps.

---

**This is storefront evidence, not verified pain.** Learnings Part IV checked five
catalogue entries against what users actually say in their own forums; four failed.
Before writing product code here, do that check: search the trade's own forum in
their vocabulary, and quote a real complaint. If you cannot find one, kill this repo.

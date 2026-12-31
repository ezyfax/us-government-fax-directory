# US & Canada Government Fax Directory & 2027 Online Fax Pricing Index

[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](./LICENSE)

Open, machine-readable reference dataset of **28 official US & Canadian (+1) government fax destinations** (IRS, CRA, VA, SSA/Medicare/DDS, National Personnel Records Center, Federal Student Aid, FMLA) alongside a verified **2027 Online Fax Pricing & Auto-Renewal Index** across 17 US/Canada fax services and **10 free no-login browser fax & PDF tools**.

Maintained by [Brick It All LLC](https://ezyfax.com/about/) · Live directory: [ezyfax.com/irs-fax/](https://ezyfax.com/irs-fax/) · Free tools: [ezyfax.com/tools/](https://ezyfax.com/tools/) · Live pricing benchmark: [ezyfax.com/fax/online-fax-pricing-index/](https://ezyfax.com/fax/online-fax-pricing-index/)

> **Disclaimer:** Government fax numbers, office routing splits, and signature requirements can change without notice. Always cross-check against the official `.gov` or `canada.ca` form instructions linked in each row before transmitting sensitive filings.

---

## Dataset Files

| File | Format | Contents |
|---|---|---|
| [`data/us-canada-government-fax-directory.csv`](./data/us-canada-government-fax-directory.csv) | CSV | Flat table of all 28 verified US & Canadian government forms, official fax lines, signature rules, cover-sheet rules, and `.gov` blank PDF links |
| [`data/us-canada-government-fax-directory.json`](./data/us-canada-government-fax-directory.json) | JSON | Structured JSON including per-office route arrays (`label`, `fax_number`, `note`) and verification timestamps |
| [`data/2027-online-fax-pricing-index.csv`](./data/2027-online-fax-pricing-index.csv) | CSV | Pay-per-fax rates for 1, 5, and 20-page packets across 9 non-subscription services |
| [`data/2027-online-fax-auto-renewal-math.csv`](./data/2027-online-fax-auto-renewal-math.csv) | CSV | 12-month cost comparison of one-time passes vs. auto-renewing fax trials and monthly plans |
| [`data/2027-online-fax-pricing-index.json`](./data/2027-online-fax-pricing-index.json) | JSON | Complete pricing, auto-renewal math, busy-line fee policies, and return-number availability |

---

## 1. Verified US & Canada Government Fax Directory (28 Forms)

*Last verified: December 31, 2026.*

| Form (Official Blank PDF) | Agency | Official Fax Line(s) | Signature Requirement | Cover Sheet | Step-by-Step Guide |
|---|---|---|---|---|---|
| [Form SS-4 (EIN)](https://www.irs.gov/pub/irs-pdf/fss4.pdf) | Internal Revenue Service (IRS) | `855-641-6935 (US) · 855-215-1627 (Intl)` | Screen or pen (pen for Designee) | Optional | [Guide](https://ezyfax.com/fax/irs-form-ss-4/) |
| [Form 5472 & 1120](https://www.irs.gov/pub/irs-pdf/f5472.pdf) | Internal Revenue Service (IRS) | `855-887-7737 (Ogden)` | Signed (attach to pro forma 1120) | Optional | [Guide](https://ezyfax.com/fax/irs-form-5472/) |
| [Form 7004 (Foreign DE)](https://www.irs.gov/pub/irs-pdf/f7004.pdf) | Internal Revenue Service (IRS) | `855-887-7737 (Ogden PIN Unit)` | No signature required (code 12) | Optional | [Guide](https://ezyfax.com/fax/irs-form-7004/) |
| [Form 2553 (S-Corp)](https://www.irs.gov/pub/irs-pdf/f2553.pdf) | Internal Revenue Service (IRS) | `855-887-7734 (KC) · 855-214-7520 (Ogden)` | Pen required (officer + all shareholders) | Optional | [Guide](https://ezyfax.com/fax/irs-form-2553/) |
| [Form 2848 (POA)](https://www.irs.gov/pub/irs-pdf/f2848.pdf) | Internal Revenue Service (IRS) | `855-214-7519 (Memphis) · 855-214-7522 (Ogden) · 855-772-3156 (Intl)` | Pen required (taxpayer & rep) | Optional | [Guide](https://ezyfax.com/fax/irs-form-2848/) |
| [Form 8821](https://www.irs.gov/pub/irs-pdf/f8821.pdf) | Internal Revenue Service (IRS) | `855-214-7519 (Memphis) · 855-214-7522 (Ogden) · 855-772-3156 (Intl)` | Pen required (taxpayer only) | Optional | [Guide](https://ezyfax.com/fax/irs-form-8821/) |
| [Form 4506-T](https://www.irs.gov/pub/irs-pdf/f4506t.pdf) | Internal Revenue Service (IRS) | `855-587-9604 (Austin) · 855-821-0094 (KC) · 855-298-1145 (Ogden)` | Pen recommended (within 120d) | Optional | [Guide](https://ezyfax.com/fax/irs-form-4506-t/) |
| [Form 8962 (12C)](https://www.irs.gov/pub/irs-pdf/f8962.pdf) | Internal Revenue Service (IRS) | `Printed on your Letter 12C` | Attach Form 1095-A (signed letter if needed) | Optional (no SSN) | [Guide](https://ezyfax.com/fax/irs-form-8962/) |
| Notice CP2000 | Internal Revenue Service (IRS) | `7 IRS offices (877-477-xxxx on notice)` | Pen recommended (both if joint) | Optional (no SSN) | [Guide](https://ezyfax.com/fax/irs-cp2000-audit-notice/) |
| [Form SS-8](https://www.irs.gov/pub/irs-pdf/fss8.pdf) | Internal Revenue Service (IRS) | `855-242-4481 (all states)` | Pen or screen (no stamp) | Optional | [Guide](https://ezyfax.com/fax/irs-form-ss-8/) |
| [Form 3115](https://www.irs.gov/pub/irs-pdf/f3115.pdf) | Internal Revenue Service (IRS) | `844-249-8134 (Auto) · 877-773-4950 (Non-auto)` | Pen recommended (signed copy) | Optional | [Guide](https://ezyfax.com/fax/irs-form-3115/) |
| [Form 8918](https://www.irs.gov/pub/irs-pdf/f8918.pdf) | Internal Revenue Service (IRS) | `844-253-5607 (OTSA)` | Typed PDF + signed (Acrobat) | Required (no SSN/EIN) | [Guide](https://ezyfax.com/fax/irs-form-8918/) |
| [Form 8802 (6166)](https://www.irs.gov/pub/irs-pdf/f8802.pdf) | Internal Revenue Service (IRS) | `877-824-9110 (US) · 304-707-9792 (Direct)` | Signed (pay Pay.gov fee first) | Required (page count) | [Guide](https://ezyfax.com/fax/irs-form-8802/) |
| [Form 911 (TAS)](https://www.irs.gov/pub/irs-pdf/f911.pdf) | Internal Revenue Service (IRS) | `855-828-2723 (US) · 304-707-9793 (Intl)` | Signed (both if joint) | Optional | [Guide](https://ezyfax.com/fax/irs-form-911/) |
| [Form 8857](https://www.irs.gov/pub/irs-pdf/f8857.pdf) | Internal Revenue Service (IRS) | `855-233-8558 (all states)` | Taxpayer must sign & date | Optional | [Guide](https://ezyfax.com/fax/irs-form-8857/) |
| [Form 8655](https://www.irs.gov/pub/irs-pdf/f8655.pdf) | Internal Revenue Service (IRS) | `855-214-7523 (Ogden RAF, max 25)` | Pen or Pub. 1474 e-signature | Optional | [Guide](https://ezyfax.com/fax/irs-form-8655/) |
| [Form 14039 / 14039-B](https://www.irs.gov/pub/irs-pdf/f14039.pdf) | Internal Revenue Service (IRS) | `855-807-5720 (unless notice gives line)` | Signed (mail if e-file reject) | Required (Confidential) | [Guide](https://ezyfax.com/fax/irs-form-14039/) |
| [Form 433-F (ACS)](https://www.irs.gov/pub/irs-pdf/f433f.pdf) | Internal Revenue Service (IRS) | `Printed on ACS notice (or 800-829-1040)` | Signed Sec. H (both if joint) | Optional (no SSN) | [Guide](https://ezyfax.com/fax/irs-form-433-f/) |
| [Form W-9 (TIN Request)](https://www.irs.gov/pub/irs-pdf/fw9.pdf) | Internal Revenue Service (IRS — send to requester only) | `Requester / payer only (never IRS)` | Signed Part II (page 1 only) | Optional (no SSN/EIN) | [Guide](https://ezyfax.com/fax/irs-form-w-9/) |
| Form 8832 | Internal Revenue Service (IRS) | `Mail only (KC or Ogden — no fax)` | Signed by owners or officer | N/A (certified mail) | [Guide](https://ezyfax.com/fax/irs-form-8832-notice/) |
| [VA Form 21-526EZ](https://www.va.gov/find-forms/about-form-21-526ez/) | U.S. Department of Veterans Affairs (VA) | `844-531-7818 (US) · 248-524-4260 (Intl)` | Pen recommended | Optional (no SSN) | [Guide](https://ezyfax.com/fax/va-disability-claim/) |
| [SF-180 (DD-214)](https://www.gsa.gov/reference/forms/request-pertaining-to-military-records) | National Personnel Records Center (NARA) | `314-801-9195 (Std) · 314-801-0764 (Urgent)` | Signed within 1 year | Optional | [Guide](https://ezyfax.com/fax/dd-214-sf-180-military-records/) |
| [PSLF Form](https://studentaid.gov/sites/default/files/public-service-application-for-forgiveness.pdf) | U.S. Department of Education (Federal Student Aid) | `540-212-2415 (pages 1–4 only)` | Pen or drawn (never typed) | Optional | [Guide](https://ezyfax.com/fax/pslf-student-loan-form/) |
| [CMS-40B & L564](https://www.cms.gov/medicare/cms-forms/cms-forms/downloads/cms40b-e.pdf) | Social Security Administration (SSA) / CMS | `Local SSA office (SSA.gov/locator)` | Signed Sec. 3 + employer L564 | Optional (no SSN) | [Guide](https://ezyfax.com/fax/cms-40b-medicare/) |
| [Form SSA-44 (IRMAA)](https://www.ssa.gov/forms/ssa-44.pdf) | Social Security Administration (SSA) / CMS | `Local SSA office (SSA.gov/locator)` | Signed Step 5 (each spouse) | Optional (no SSN) | [Guide](https://ezyfax.com/fax/ssa-44-medicare-irmaa/) |
| [Form SSA-827 (DDS)](https://www.ssa.gov/forms/ssa-827.pdf) | Social Security Administration (SSA) / DDS | `Regional DDS line on barcode sheet` | Signed & dated (valid 12 mo) | Use DDS barcode sheet as Page 1 | [Guide](https://ezyfax.com/fax/ssa-827-disability-fax/) |
| [FMLA (WH-380-E / F)](https://www.dol.gov/sites/dolgov/files/WHD/legacy/files/WH-380-E.pdf) | U.S. Department of Labor (Employer HR) | `Employer HR or leave administrator` | Health care provider signs & dates | Optional (Medical cover) | [Guide](https://ezyfax.com/fax/fmla-medical-leave-form/) |
| CRA Tax Centres (Canada) | Canada Revenue Agency (CRA) | `204-984-5164 (Winnipeg) · 855-276-1529 (Sudbury) · 418-548-0846 (Jonquière) · 833-329-1160 / 833-329-1161` | Signed per CRA form rules | Optional (no SIN/BN) | [Guide](https://ezyfax.com/fax/cra-fax-numbers/) |

### Common Government Fax Pitfalls

1. **Form 8832 (Entity Classification Election):** The IRS does **not** accept Form 8832 by fax — it must be sent by mail to the Kansas City or Ogden service center.
2. **Wet-ink pen signatures vs. screen signatures:** Forms **2553** (S-Corp), **2848** (Power of Attorney), and **8821** (Tax Information Authorization) require handwritten signatures when faxed. **Form SS-4** accepts on-screen signatures unless a Third-Party Designee is named. **PSLF** accepts handwritten or drawn signatures (never typed cursive fonts).
3. **Never write an SSN or EIN on an IRS cover sheet:** Several IRS intake units (including Letter 12C / Form 8962, CP2000, Form 8918, and SSA/Medicare packets) warn against exposing Social Security Numbers on cover pages.
4. **IRS peak congestion (9:00 AM – 5:00 PM ET):** IRS and VA toll-free fax lines frequently return busy signals during US business hours; off-peak evening transmissions (after 8:30 PM ET) have substantially higher first-try delivery rates.

---

## 2. 2027 Online Fax Pricing & Auto-Renewal Index (US & Canada +1)

Every price below was checked directly on each provider's published pricing page (no estimates or affiliate sheets).

### Pay-Per-Fax Pricing by Packet Size (No Subscription)

| Service | 1 Page | 5 Pages | 20 Pages | Checked |
|---|---|---|---|---|
| EzyFax | $3.49 flat | $3.49 flat | $3.49 flat | 2026-12-30 |
| 1Fax | Free (1p, max 10/email) | $2.50 | $10.00 | 2026-12-30 |
| FaxZero | Free (to 3p w/ ads) | $3.29 | $3.29 (to 25p) | 2026-12-24 |
| GotFreeFax | Free (to 3p) | $1.75 (to 10p) | $2.75 (to 20p) | 2026-12-31 |
| PerPageFax | $0.50 | $2.50 | $10.00 | 2026-12-24 |
| PayPerFax | $2.50 (to 2p + cover) | $4.75 | $16.00 | 2026-12-30 |
| WiseFax | $1.00 (1 token) | $4.75 (5 tokens) | $17.95 (20 tokens) | 2026-12-30 |
| Faxaroo | $2.00 | $6.00 | $21.00 | 2026-12-24 |
| FaxZen | $10.00 | $10.00 | $10.00 | 2026-12-24 |

### 1-Year Auto-Renewal Cost (If a Trial or Fax Number Stays Active)

| Service | Upfront | Renews At | 1-Year Cost | Checked |
|---|---|---|---|---|
| EzyFax single fax | $3.49 | Nothing renews | **$3.49** | 2026-12-30 |
| EzyFax 48-hour pass | $6.99 (100p) | Ends after 48h | **$6.99** | 2026-12-30 |
| EzyFax 14-day US fax # | $9.99 (100p, receive only) | Closes day 14 (opt-in $9.99/mo, 200p) | **$9.99** | 2026-12-31 |
| EzyFax + 14d return # | $13.48 (fax + #) | Closes after 14d | **$13.48** | 2026-12-30 |
| EzyFax Office Pack | $14.99 (150p) | Never expires | **$14.99** | 2026-12-30 |
| GotFreeFax private # | $7.95 / mo ($79/yr, 200p) | $7.95/mo or $79/yr | **$79.00–$95.40** | 2026-12-31 |
| Fax.Plus Basic | $83.99 / year | $83.99 / year | **$83.99** | 2026-12-24 |
| Dropbox Fax Home Office | $9.99 / mo ($7.49 mo 1) | $9.99/mo or $99.99/yr | **$99.99–$119.88** | 2026-12-31 |
| MetroFax Essential (550p) | $11.95 / mo ($9.96 yr) | $11.95/mo or $119.50/yr | **$119.50–$143.40** | 2026-12-31 |
| SRFax Healthcare Lite (HIPAA) | $12.60 / mo ($128.40/yr) | $12.60/mo or $128.40/yr | **$128.40–$151.20** | 2026-12-31 |
| MyFax Home Office | $5.00 (month 1) | $12.00 / month | **$137.00** | 2026-12-30 |
| iFax Basic (send only) | $14.99 / mo ($12.49 yr) | $14.99/mo or $149.99/yr | **$149.99–$179.88** | 2026-12-31 |
| eFax Plus (170p/mo) | $18.99 / mo ($15.83 yr) | $18.99 / month | **$189.96–$227.88** | 2026-12-30 |
| iFax Plus (1 # + HIPAA) | $29.99 / mo ($24.99 yr) | $29.99/mo or $299.99/yr | **$299.99–$359.88** | 2026-12-31 |
| WiseFax fax number | $4.25 (week 1) | $4.25/wk or $8/mo | **$96.00–$221.00** | 2026-12-30 |
| Faxly | $1.99 (48h trial) | $39.99 / 4 weeks | **$521.86** | 2026-12-24 |

### Busy-Line Policies, Return Fax Numbers & Browser PDF Tools

| Service | Busy-Line Policy | Return Fax # | Browser PDF Tools |
|---|---|---|---|
| EzyFax | $0 (hold released) | 14-day US # ($9.99 standalone or +$9.99 w/ fax) | Sign, redact, B&W, unlock PDF, SS-4 & letter writers |
| 1Fax | $0 (pay on delivery) | Send-only | None (upload ready file) |
| FaxZero | Retried / refunded | Send-only | None (ads on free cover) |
| PayPerFax | $0 if failed | Send-only | None (upload ready file) |
| WiseFax | Token billing | Auto-renewing ($4.25/wk+) | Basic document upload |
| Faxaroo | Keeps payment fee | Send-only | None (international support) |

### Honest Summary by Use Case

- **1–3 plain pages with no editing:** Free tiers on **1Fax** (1 page), **FaxZero** (3 pages with cover ads), or **GotFreeFax** (3 pages) cost $0.
- **International faxing outside US & Canada (+1):** **WiseFax**, **PayPerFax**, **Faxaroo**, **PerPageFax**, or **FaxZen**. EzyFax covers the US and Canada (+1) only.
- **7–20 pages, signed/redacted packets, password-locked PDFs, or a non-renewing 14-day EIN return fax number:** [EzyFax](https://ezyfax.com/) ($3.49 flat for 1–20 pages, $0 if the line stays busy after 5 tries, optional +$9.99 14-day US return fax number that closes automatically with zero subscription).
- **High-volume offices sending dozens of faxes monthly:** A standard monthly or annual plan such as **Fax.Plus** or **MyFax** makes more economic sense than pay-per-fax.

---

## 3. Step-by-Step Video Guides

Short 60fps screen walkthroughs for common high-stakes fax workflows on [`@ezyfax-com`](https://www.youtube.com/@ezyfax-com):

| Workflow | Video | Guide |
|---|---|---|
| Foreign-owned US LLC EIN (`Form SS-4` + 14-day US return fax number) | [Watch (0:50)](https://youtu.be/wlqhxgKiREc) | [ezyfax.com/fax/ein-for-foreign-owned-llc/](https://ezyfax.com/fax/ein-for-foreign-owned-llc/) |
| IRS `Form 5472` & Pro Forma `1120` to Ogden `855-887-7737` | [Watch (0:50)](https://youtu.be/mEGc2iik24A) | [ezyfax.com/fax/irs-form-5472/](https://ezyfax.com/fax/irs-form-5472/) |
| IRS `Form 2553` S-Corp election (Kansas City / Ogden state lookup) | [Watch (0:50)](https://youtu.be/xKtIvXcSZzw) | [ezyfax.com/fax/irs-form-2553/](https://ezyfax.com/fax/irs-form-2553/) |
| Medicare Part B `CMS-40B` & `CMS-L564` to local Social Security office | [Watch (0:54)](https://youtu.be/vxA7XcA2gt0) | [ezyfax.com/fax/cms-40b-medicare/](https://ezyfax.com/fax/cms-40b-medicare/) |
| Fax a password-protected PDF (browser-local unlock + permanent redaction) | [Watch (0:45)](https://youtu.be/tpxwTqWq1IM) | [ezyfax.com/fax/fax-password-protected-pdf/](https://ezyfax.com/fax/fax-password-protected-pdf/) |
| Send a fax from iPhone Safari with Apple Pay (no app, no subscription) | [Watch (0:47)](https://youtu.be/YiVrv4CuoUw) | [ezyfax.com/fax/fax-from-iphone/](https://ezyfax.com/fax/fax-from-iphone/) |

---

## 4. Free No-Login Browser Fax & PDF Tools

Ten free utilities at [ezyfax.com/tools/](https://ezyfax.com/tools/) (zero signup, zero watermarks, local browser file processing):

| Tool | URL | What It Does |
|---|---|---|
| **Free Fax Cover Sheet** | [ezyfax.com/tools/fax-cover-sheet/](https://ezyfax.com/tools/fax-cover-sheet/) | Fill in Standard, IRS, Medical, or Legal cover sheets and download a clean PDF or blank printable |
| **2027 Fax Cost & Auto-Renewal Calculator** | [ezyfax.com/tools/fax-cost-calculator/](https://ezyfax.com/tools/fax-cost-calculator/) | Compare 17 US & Canada fax services by page count, faxes per year, and 1-year auto-renewal traps |
| **IRS & Government Fax Number Lookup** | [ezyfax.com/tools/irs-fax-lookup/](https://ezyfax.com/tools/irs-fax-lookup/) | Interactive routing, state splits, wet-ink signature rules, and blank `.gov` forms for 28 filings |
| **US & Canada (+1) Fax Number Checker** | [ezyfax.com/tools/fax-number-checker/](https://ezyfax.com/tools/fax-number-checker/) | Validate any `+1` NANP fax number, flag blocked Caribbean/900 prefixes, and verify official agency lines |
| **Fax B&W Legibility Checker** | [ezyfax.com/tools/fax-bw-preview/](https://ezyfax.com/tools/fax-bw-preview/) | Preview exact 1-bit adaptive threshold & dithering output strictly inside your browser and save a B&W PDF |
| **Local Browser PDF Password Unlocker** | [ezyfax.com/tools/unlock-pdf/](https://ezyfax.com/tools/unlock-pdf/) | Remove known open passwords and print restrictions from bank or tax PDFs strictly in browser memory (zero upload) |
| **Free Fax Letter Generator** | [ezyfax.com/tools/fax-letter-generator/](https://ezyfax.com/tools/fax-letter-generator/) | Write, sign, and download free HIPAA medical records (45 CFR 164.524), CFPB cancellation, or custom letter PDFs locally |
| **Multi-PDF Fax Page Counter** | [ezyfax.com/tools/pdf-page-counter/](https://ezyfax.com/tools/pdf-page-counter/) | Count total pages across multiple PDFs and scans locally, detect skippable IRS instruction sheets, and estimate exact fax cost |
| **Permanent Local PDF Redactor** | [ezyfax.com/tools/redact-pdf/](https://ezyfax.com/tools/redact-pdf/) | Permanently black out SSNs, bank account numbers, and sensitive text into flattened pixels inside your browser (zero upload, zero recoverable text layer) |
| **Local PDF Merger & Page Remover** | [ezyfax.com/tools/merge-pdf/](https://ezyfax.com/tools/merge-pdf/) | Combine multiple PDFs and scans, reorder or rotate pages, and strip IRS instruction sheets strictly in browser memory (lossless vector merge) |

---

## Contributing & Corrections

Spot a changed IRS, CRA, VA, or SSA fax line or an updated provider price? Open an issue or pull request with the official `.gov`, `canada.ca`, or vendor pricing URL and verification date.

## License

Released under [CC0 1.0 Universal](./LICENSE) (Public Domain Dedication). Free to cite, mirror, or reuse in research, tax software, and documentation with or without attribution.

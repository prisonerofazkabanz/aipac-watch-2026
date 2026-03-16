# 2026 AIPAC Watch — Democratic Primary Tracker

An open-source, static-site accountability tool tracking Democratic incumbents in the 2026 electoral cycle who have received AIPAC and pro-Israel PAC funding, and their voting records on Israel-related legislation.

## 🚀 Deploy to GitHub Pages (Free)

1. Fork this repo
2. Go to **Settings → Pages**
3. Set source to `main` branch, root `/`
4. Your site will be live at `https://[your-username].github.io/aipac-watch-2026`

## 📁 File Structure

```
/
├── index.html        ← Main app (all-in-one HTML/CSS/JS)
├── data/
│   └── members.json  ← Extracted data file for easy updates
└── README.md
```

## 🔄 Updating Data

All member data lives in the `members` array inside `index.html` (search for `const members = [`).

### Adding a new member:
```javascript
{
  id: 23,                          // Increment from last entry
  name: "Rep. Jane Smith",
  chamber: "House",                // "House" or "Senate"
  state: "PA",
  district: "PA-7",
  primaryDate: "2026-05-19",       // ISO format YYYY-MM-DD
  generalDate: "2026-11-03",
  donations: 125000,               // Total USD, last 2 cycles
  votes: {
    hr8034: "YEA",                 // "YEA", "NAY", "ABSENT", or "N/A"
    hr7521: "YEA",
    ceasefireRes: "NAY"
  },
  badges: ["aipac-backed"],        // See badge options below
  challenger: {
    name: "Progressive challenger name",
    note: "Brief note on challenger"
  },
  fecId: "H2PA07XXX",             // From FEC.gov candidate lookup
  notes: "Context notes for this member"
}
```

### Badge Options:
| Badge Key        | Display                   | When to use |
|-----------------|---------------------------|-------------|
| `aipac-backed`  | 💰 AIPAC-Backed           | Received AIPAC PAC or bundled donations |
| `rejected`      | ✓ Rejected AIPAC $        | Publicly refused AIPAC money |
| `ceasefire`     | 🕊 Ceasefire Supporter     | Co-sponsored ceasefire resolution |
| `conditional`   | ⚖ Conditional Aid          | Called for conditions on weapons |

## 🔍 Data Sources

| Source | URL | What it covers |
|--------|-----|----------------|
| FEC.gov | https://www.fec.gov/data/ | Official campaign finance filings |
| OpenSecrets | https://www.opensecrets.org | Aggregated PAC + bundled totals |
| GovTrack | https://govtrack.us | Vote records on all legislation |
| VoteSmart | https://votesmart.org | Public statements, positions |
| Ballotpedia | https://ballotpedia.org | Primary dates, challenger info |

### Key FEC Committee IDs:
- **AIPAC PAC**: `C00697441`
- **United Democracy Project** (IE arm): `C00694323`
- **Democratic Majority for Israel**: `C00726000`

### Finding a candidate's FEC ID:
1. Go to https://www.fec.gov/data/candidates/
2. Search by name + state + cycle (2026)
3. Copy the candidate ID (format: H#ST##XXX for House, S#ST#XXXX for Senate)

## 📅 Primary Date Verification

Always verify primary dates at:
- **Ballotpedia**: https://ballotpedia.org/List_of_2026_United_States_congressional_elections
- **National Conference of State Legislatures**: https://www.ncsl.org/elections-and-campaigns/2026-state-primary-dates

## ⚖️ Legal & Ethical Notes

- This tool tracks **public FEC data** — all donation information is a matter of public record
- Vote records are official Congressional records (GovTrack, Clerk of the House, Senate.gov)
- Always include the FEC filing link so readers can independently verify
- Donation figures should note the cycle range they cover
- This is a nonpartisan transparency tool — consider tracking Republican incumbents and AIPAC spending in their races too

## 🤝 Contributing

Pull requests welcome for:
- New member data additions
- Updated donation figures after new FEC filing deadlines
- New primary challenger entries
- Corrected vote records
- Additional key legislation tracking

**FEC filing deadlines for 2026 cycle:**
- Q4 2025: January 31, 2026
- Q1 2026: April 15, 2026  
- Pre-primary reports: varies by state
- Mid-year: July 31, 2026

## 📜 License

MIT License — free to fork, modify, and redistribute. Attribution appreciated.

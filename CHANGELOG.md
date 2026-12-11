# Changelog

All notable changes to this dataset are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Dates use ISO 8601 (`YYYY-MM-DD`).

## [2026-12-11]

### Changed
- **`license_date` precision corrected.** The source gives licence dates to the month, so 203
  records that previously stated a day now carry a month-only value (`YYYY-MM`): 202 values of the
  form `YYYY-MM-01`, and Maerki Baumann &Co. Ltd. (ADGM Branch) (FSRA), 2026-01-15 → 2026-01. The
  3 year-only values are unchanged. No records were added or removed (206), and the source workbook
  is unchanged (last updated 2026-12-08).
- The JSON Schema now accepts `YYYY-MM` for `license_date`, alongside `YYYY` and `YYYY-MM-DD`;
  `README.md`, `data/README.md` and `CONTRIBUTING.md` describe the convention. Consumers that parse
  `license_date` as a full date need to accept the month-only form.
- This changelog: added the entries for the 2026-09-01 and 2026-10-01 releases and dated the
  initial release (2026-06-19).

## [2026-12-10]

### Changed
- Updated the UAE VASP dataset from the latest source workbook (source last updated 2026-12-08).
  Total public records: 206 (up from 200). `last_checked` updated to 2026-12-08.
  Regulator totals: VARA 95, FSRA 74, DFSA 24, CBUAE 7, SCA 6.

### Added
- 6 new records: Sokin DIFC Limited (DFSA, Money Services), ANIMOCA ASSET MANAGEMENT (AD) LIMITED
  (FSRA, Fund/Asset Management), Davensi AM FZCO (VARA, 2 records), Stake RWA FZE (VARA,
  Broker-Dealer Services), and ALTIZAM FINANCIAL LIMITED (FSRA, Issuing a Fiat-Referenced Token).

## [2026-11-01]

### Changed
- Updated the UAE VASP dataset from the latest source workbook (source last updated 2026-10-30).
  Total public records: 200 (up from 190). `last_checked` updated to 2026-10-30.
  Regulator totals: VARA 92, FSRA 72, DFSA 23, CBUAE 7, SCA 6.

### Added
- 10 new records: Prypco FZE (VARA, Category 1 VA Issuance), Standard Chartered Bank (VARA,
  Broker-Dealer Services), Bybit Fintech FZE (Bybit) (VARA, Exchange Services), Payward FZCO
  (VARA, 2 records), Rain MENA FZE (VARA, 2 records), SHIFT INVESTMENTS LIMITED (FSRA, 2 records),
  and Arab Bank (Switzerland) ME Limited (FSRA).

## [2026-10-01]

### Changed
- Updated the UAE VASP dataset from the latest source workbook (source last updated 2026-09-30).
  Total public records: 190 (down from 191). `last_checked` updated to 2026-09-30.
  Regulator totals: VARA 85, FSRA 69, DFSA 23, CBUAE 7, SCA 6.

### Added
- AEDC Stable Coin-L.L.C (DDSC) (CBUAE, Dirham Payment Token Issuance) restored: the source
  records no withdrawal date for it.

### Removed
- BITEXEN MENA LTD and BITEXEN CUSTODY LTD (FSRA), which were removed from the source workbook.

## [2026-09-01]

### Changed
- Updated the UAE VASP dataset from the latest source workbook (source last updated 2026-08-31).
  Total public records: 191 (up from 180). `last_checked` updated to 2026-08-31.
  Regulator totals: VARA 85, FSRA 71, DFSA 23, CBUAE 6, SCA 6.
- Two entities renamed in the source: Deribit FZE → Deribit FZE (by Coinbase), and Tungsten Custody
  Solutions Ltd → Tungsten Custody Solutions Ltd (a Zodia Custody company).
- Selini Capital FZE: `official_website` scheme corrected from `http://` to `https://` on the same
  host.

### Added
- 12 new records: Arbeat Group FZE (VARA, 2 records), DIMENT VA EXCHANGE SERVICES DMCC (DVA) (VARA),
  ARP Digital FZCO (VARA), Flowdesk Omega FZE (VARA), Deribit FZE (by Coinbase) (VARA,
  Broker-Dealer Services), Onchain Marketplace Ltd (Coinbase) (FSRA, 2 records), Capital Vault
  Virtual Services - L.L.C. - S.P.C (Capital.com) (SCA, 2 records), Arab Global Virtual Assets
  Services – L.L.C - S.P.C (SCA), and Remitly Fintech Services – L.L.C- S.P.C (CBUAE).

### Removed
- AEDC Stable Coin-L.L.C (DDSC) (CBUAE), excluded on a withdrawal marker in the source.

## [2026-07-31]

### Changed
- **Consolidated URL handling to a single approved URL per record.** The source workbook is now the
  sole authority for entity URLs: each record publishes exactly one URL in `official_website`, taken
  verbatim from the workbook's approved value or hyperlink target. It may point to the entity's own
  website, an official announcement, a regulator page, or another approved source.
- Updated the UAE VASP dataset from the latest source workbook (source last updated 2026-07-30).
  Total public records: 180 (up from 174). `last_checked` updated to 2026-07-31.
- 13 records now carry the workbook's hyperlink target where the cell displayed a label or a second
  URL; 2 records that were previously blank now carry an approved URL.
- Maerki Baumann &Co. Ltd. (ADGM Branch): `license_date` corrected in source, 2026-01-01 →
  2026-01-15.
- Revolut Stored Value Services L.L.C (CBUAE): `license_date` corrected, 2026-07-01 → 2026-06-01.

### Added
- 6 new records across 5 new entities: Revolut Stored Value Services L.L.C (CBUAE),
  BTCS (MIDDLE EAST) LTD (Bitcoin Suisse) (FSRA), Flipster FZE (VARA), Tribe Tokenisation FZE
  (VARA), and YHEGO Virtual Assets Exchange Service L.L.C (VARA, 2 records).

### Removed
- **`source_url` field removed from the public schema**, CSV files, and JSON output. Regulator and
  rulebook URLs are no longer preserved, inferred, or generated. The public schema is now 11
  columns. Documentation and the JSON Schema were updated accordingly. The Elementor tracker snippet
  does not read this field, so no website code change is required.

## [2026-07-01]

### Changed
- Updated the UAE VASP dataset from the latest source workbook. Total public records: 174.
  `last_checked` updated to 2026-07-01. No WordPress/Elementor snippet change required.

### Added
- 1 FSRA record: Maerki Baumann &Co. Ltd. (ADGM Branch).

## [2026-06-19]

### Added
- Initial repository structure created.
- Initial data import from working source spreadsheet (source last updated 2026-06-04):
  173 records across VARA (75), ADGM/FSRA (67), DIFC/DFSA (23), CBUAE (5), and SCA (3).
  `source_url` is regulator-level and `last_checked` is workbook-level for this initial release;
  `status` is the derived value "Listed in public register". Struck-through source rows were
  excluded pending verification.

### Changed
- Re-ingested from the human-amended source workbook. Two source-only columns flagged for exclusion
  were kept out of public output as intended, so `notes` is blank. `license_date` now accepts a
  year-only `YYYY` value where only the year is known (4 CBUAE records); the schema no longer treats
  year-only dates as invalid. `official_website` holds verified official URLs or is left blank
  (non-URL labels are not published). `trade_name` is left blank (no dedicated source column).
  One withdrawn entity was removed from the source; struck-through rows remain excluded.

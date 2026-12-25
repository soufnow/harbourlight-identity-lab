# Identity lab: *KQL for Identity Threat Hunting* by Adam Ward

This repository is the practice lab for **KQL for Identity Threat Hunting**, book 2 of the *KQL for SOC Analysts* series. It holds a month of fictional Microsoft Entra ID, Microsoft Graph and Microsoft 365 logs for Harbourlight Logistics, plus a second company, Corran Freight, for the book's capstone case.

Everything here is invented. Domains end in `.example`, public IP addresses come from the documentation ranges in RFC 5737, network numbers come from the documentation range in RFC 5398, and no real person's data appears anywhere. The tables, columns and values are shaped like the real ones, so the KQL you learn works in Microsoft Sentinel and Defender Advanced Hunting.

*Unofficial. Not affiliated with or endorsed by Microsoft.*

## Set it up (about 15 minutes)

You need a free Microsoft account and a web browser. No Azure subscription or credit card.

1. Go to **dataexplorer.azure.com**, sign in, and select **My cluster**.
   - New to the lab? Choose **Create cluster and database**, name the cluster `HarbourlightLab` and the database `HarbourlightIdentity`.
   - Already have the cluster from book 1? Add a new database named `HarbourlightIdentity`. Your book 1 database and score stay as they are.
2. Open **data → setup.kql** here, and select **Copy raw file**.
3. In Azure Data Explorer, select **Query**, make sure **HarbourlightIdentity** is the selected database, paste, select all, and press **Run**.
4. You should see **13 rows**, all **Completed**. Check it with:

```kql
SigninLogs
| count
```

You should get **6,884**.

The capstone (Chapter 19) uses its own database, `CorranFreight`, and the script in **capstone → setup.kql**. The book tells you when to set it up.

## What's here

| File | What it is |
|---|---|
| `data/setup.kql` | Builds the nine Harbourlight tables, the answer checker `CheckDrill()` and your scoreboard `MyScore()` |
| `data/*.csv` | The Harbourlight logs. `AADNonInteractiveUserSignInLogs` is split into two parts to fit GitHub's file-size limit; the setup joins them back together |
| `capstone/setup.kql` | Builds the Corran Freight tables for the capstone |
| `capstone/*.csv` | The Corran Freight logs |

| Table | Rows |
|---|---|
| SigninLogs | 6,884 |
| AADNonInteractiveUserSignInLogs | 33,803 |
| AADServicePrincipalSignInLogs | 2,415 |
| AuditLogs | 379 |
| MicrosoftGraphActivityLogs | 10,270 |
| OfficeActivity | 6,411 |
| IdentityInfo | 286 |
| AADUserRiskEvents | 6 |
| SecurityAlert | 26 |

## Dates

The setup moves the whole month forward in whole weeks, so the lab always ends within the last seven days. Times of day and days of the week never change, so they always match the book. Coming back after a break of more than a week? Run the setup again. It takes a couple of minutes and keeps your score.

## If something doesn't work

- **"Failed to resolve table" or nothing happens:** check that **HarbourlightIdentity** is selected above the query window, and that you selected the whole script before pressing Run.
- **The setup ran in the wrong database:** select HarbourlightIdentity and run it again. If it ran in book 1's *Harbourlight* database, run book 1's setup there afterwards to restore it.
- **A number doesn't match the book:** run the setup again, then re-check. If it still doesn't match, please open an issue (below).

## Changes since printing

None yet. If Microsoft changes the free cluster, the setup steps or a log's columns, the current steps will appear here.

## Get in touch

Found a mistake, or stuck on something the book doesn't answer? Open an issue in this repository's **Issues** tab. Please don't post drill answers there, so other readers can enjoy solving them.

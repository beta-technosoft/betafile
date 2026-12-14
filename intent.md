# Intent: Template Fit Assessment for RFP Response Matrix (Claude-assisted)

- **Originator:** Beta
- **Date:** 2026-12-04
- **Status:** Draft

## Problem

FCs need to produce a requirement analysis based on documents, videos, meeting notes, or other artifacts from the client.
These artifacts then need to be compared against the standard YANA DMS features at https://psyana70-ph.crm5.dynamics.com/

## Desired outcome

Break the requirements down into the outcome format provided in this folder:

https://technosoftdms.sharepoint.com/:x:/s/PSTeam/IQAvASgtVFQZQK4FrmWzxDNIASNOB5CD5c6bbw7tEVjq-9k?e=mAQWOA

This is only an example of the desired outcome. In the Fit/Gap column, the FC needs to decide whether each requirement is Standard, Configuration, Customization, or Not Supported:

- **Standard** means the feature already exists; nothing needs to be developed.
- **Configuration** means we only need to add metadata, either new fields or new entities, without developing any logic.
- **Customization** means development is required.
- **Not Supported** means it is not supported by MS D365 technology.

### Columns to fill

In the **Fit&Gap List** sheet (template `Requirement Analysis v001.xlsx`), fill only the following columns:

| Column | Header | Content |
|---|---|---|
| A | Business Area | Choose from the List sheet: New vehicle, Used vehicle, Service, Inventory, Accounting, CRM |
| B | GAP# | Sequential number: G0001, G0002, etc. |
| C | Process Name | Business process name (e.g. Purchase New Vehicle Process) |
| D | Details | Description of the requirement from the client artifact |
| E | Related Entity/Fields | Related YANA DMS entities/fields |
| F | YANA standard process | High-level explanation of how the process runs in standard YANA (main flow and the transactions/entities used), without step-by-step detail |
| H | Category | Process, Screen, Report, or Integration |
| I | Fit/Gap | Standard, Configuration, Customization, or Not Supported |

Columns G (DMS/FO/Otoleap), J (Necessity), and K (Workaround) are left empty.

## Systems and access

- **YANA DMS** (https://psyana70-ph.crm5.dynamics.com/): the FC logs in to the environment themselves when the analysis starts. Claude does not enter passwords; once the FC has logged in, Claude checks the standard features directly in that environment.

## Constraints

- Version the outcome file, e.g. v001. If there are changes, the file moves up to v002 and so on.
- Put the outcome in the folder https://technosoftdms.sharepoint.com/:f:/s/PSTeam/IgD35t5E5ihdQrePcghYGo0IAVzGZMPEKEZrkyfjK5paeT4?e=X4aZoe

## Open questions

- When an FC asks for an analysis, first ask for the client name and the YANA version being used.

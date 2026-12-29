# B2B contact list cleaning kit

A blank template, a checklist and a before-and-after example for tidying a business contact list in Excel, Google Sheets or LibreOffice. No code needed.

## What's here

| File | Use it for |
| --- | --- |
| `contact-list-template.csv` | A blank list with the column headings below |
| `cleaning-checklist.md` | Ten cleaning steps, in order, with spreadsheet formulas |
| `example-before.csv` | A messy 12-row list to practise on |
| `example-after.csv` | The same list after the checklist |

All people, companies and contact details in the examples are made up. The example statuses are worked out as of 29 December 2026.

## How to use it

1. Keep an untouched copy of your original list.
2. Copy your data into the template, matching the columns.
3. Work through `cleaning-checklist.md` from step 1 to step 10.
4. Contact only the rows marked `ready`.

To practise first, clean `example-before.csv` and compare your result with `example-after.csv`.

## Column guide

| Column | What goes in it |
| --- | --- |
| `first_name`, `last_name` | One name part per column |
| `job_title` | Full title, such as `Chief Information Officer` |
| `company` | One agreed spelling per company |
| `email` | Lowercase, no spaces |
| `phone` | Country code first, such as `+1 415 555 0142` |
| `country` | Full country name |
| `source` | Where the contact came from |
| `last_checked` | Date someone last confirmed the details, as `YYYY-MM-DD` |
| `opt_out` | `yes` or `no` |
| `status` | `ready`, `check` or `do_not_contact` |
| `notes` | Why a row needs checking, or what changed |

## What the example shows

The 12 messy rows become 10. Two are duplicates and are merged. Of the 10 left, 4 are `ready`, 5 are `check` and 1 is `do_not_contact`.

One merge matters more than the rest. Omar Haddad appears twice, and only one copy records the opt-out. Deleting the wrong copy would lose it, so the merged row keeps `opt_out` as `yes`.

## Limits

- A correctly written address can still bounce. These steps don't test whether a mailbox exists.
- Rules on contacting people differ by country. This kit is not legal advice.

## About

Maintained by someone who works at Infinyx Global, a B2B data and marketing company. Drafted with AI assistance and reviewed by the maintainer.

Found a mistake or have a cleaning step to add? Please open an issue.

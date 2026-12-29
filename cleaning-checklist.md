# Contact list cleaning checklist

Work on a copy, and go in order: later steps depend on earlier ones. The formulas assume the template's layout, with headings in row 1, `email` in column E and `opt_out` in column J. Put each formula in an empty column to the right of your data, then fill it down.

In some regions, spreadsheets use `;` instead of `,` between the parts of a formula.

- [ ] **1. Save the original.** Keep one copy that nobody edits.
- [ ] **2. Protect phone numbers.** When importing a CSV, set the phone column to Text. Otherwise the spreadsheet may drop the `+` or leading zeros.
- [ ] **3. Remove stray spaces.** For the first name: `=TRIM(A2)`. Repeat for each text column.
- [ ] **4. Tidy emails.** `=LOWER(TRIM(E2))`. Copy the results, then use Paste special > Values over the email column.
- [ ] **5. Standardise names, titles and countries.** Choose one form for each, such as `United States` rather than `USA` or `US`. Check capitals by eye, because automatic tools spoil names like McDonald.
- [ ] **6. Fix the dates.** Use `YYYY-MM-DD`. If a date could be read two ways, such as `03/04/2026`, leave the cell blank and mark the row `check`. Don't guess.
- [ ] **7. Find duplicates.** `=COUNTIF(E:E,E2)>1` shows `TRUE` for repeated emails. A blank email needs checking by name and company instead.
- [ ] **8. Merge duplicates carefully.** Keep the most recently checked details. If any copy says `opt_out` is `yes`, the merged row must say `yes`.
- [ ] **9. Look for email problems.** `=AND(LEN(E2)-LEN(SUBSTITUTE(E2,"@",""))=1,ISNUMBER(FIND(".",E2,FIND("@",E2)+2)),ISERROR(FIND(" ",E2)))` shows `FALSE` or an error for addresses that are clearly broken. Also look for shared inboxes such as `info@` or `sales@`.
- [ ] **10. Set the status.** Use the first line below that fits.

| If the row | Set `status` to |
| --- | --- |
| Has `opt_out` set to `yes` | `do_not_contact` |
| Has a missing or broken email, a shared inbox, no source, or no `last_checked` date | `check` |
| Was last checked more than 12 months ago | `check` |
| Has none of these problems | `ready` |

Twelve months is a starting point, not a standard. Choose a shorter period if your contacts change jobs often.

## After cleaning

- Keep the `do_not_contact` rows. If you delete them, the same people can return with the next import.
- Write down who cleaned the list and when.
- Limit who can open the file, and don't upload real contact data to a public place, including GitHub.

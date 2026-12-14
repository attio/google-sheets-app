# Google Sheets

Workflow steps find, create and update rows through the
[Sheets API](https://developers.google.com/sheets/api).
The [Drive API](https://developers.google.com/drive/api) lists spreadsheets. Both use the member's
Google OAuth connection so the picker and the step see the same files.

## Column matching and retries

- On sheets with headers, try an exact match first, then ignore case and surrounding whitespace.
  This distinguishes `Email` from `email` when both exist and keeps `ID` from pointing at column
  `ID` when the header is `Id`.
- Only fall back to column letters from A through ZZ. Treating an unmatched word like `Name`
  as a column address can pad a write with hundreds of thousands of empty cells.
- Keep HTTP backoff in the shared Sheets and Drive request layer. Network errors go back to the
  workflow for retry.

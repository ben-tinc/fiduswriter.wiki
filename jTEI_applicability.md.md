# Applicability of jTEI schema

## Current differences to jTEI

| Feature   | jTEI  | Exporter   |
|---|---|---|
| titleStmt/title  | one `<title type="main">` (but sub-elements or additional titles are possible) | one `<title type="full">`, additional children titles for 'full' and 'sub' title   |
| titleStmt/author | author wraps `<surname>` and `<forename>` in `<name>` or not at all, `<affiliation>` and `<email>` are mandatory as well | author wraps `<surname>` and `<forename>` in  `<persName>`; `<affiliation>` and `<email>` are present, if available |
| editionStmt | not valid | uses `editionStmt/edition/date` to store the date on which the TEI document is created |
| publicationStmt/address | `<address>` is not valid | `<address>` is not part of any document, and consequently not filled by the exporter. However, DHC documents have included it in the past and I would have assumed that conference organizers would use the Fidus Writer settings file to set their address so that we can include it as well. |
| body/div | only allows certain values for div `@types` (like "bibliography", "abstract", etc.) | uses `type="div1"` etc. to make the div hierarchy explicit, following the usage in DHConvalidator |
| body/list | specifies ordered lists as `<list rend="ordered">` | specifies ordered lists as `<list rend="numbered">`. Since this is already a deviation from DHC behavior, nothing prevents us from using the jTEI convention, here. |
# Applicability of jTEI schema

## Current differences to jTEI

| Feature   | jTEI  | Exporter   |
|---|---|---|
| titleStmt/title  | exactly one `<title type="main">` (but sub-elements or additional titles are possible) | one `<title type="full">`, additional children titles for 'full' and 'sub' title   |
| titleStmt/author | author wraps `<surname>` and `<forename>` in `<name>` or not at all, `<affiliation>` and `<email>` are mandatory as well | author wraps `<surname>` and `<forename>` in  `<persName>`, `<affiliation>` and `<email>` are present, if available |

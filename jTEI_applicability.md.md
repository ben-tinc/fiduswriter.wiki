# Applicability of jTEI schema

## Current differences to jTEI

| Feature   | jTEI  | Exporter   | Possible Solution |
|---|---|---|---|
| titleStmt/**title**  | one `<title type="main">` (but sub-elements or additional titles are possible) | one `<title type="full">`, additional children titles for 'full' and 'sub' title  | just use the jTEI convention |
| titleStmt/**author** | author wraps `<surname>` and `<forename>` in `<name>` or not at all, `<affiliation>` and `<email>` are mandatory as well | author wraps `<surname>` and `<forename>` in  `<persName>`; `<affiliation>` and `<email>` are present, if available | I don't understand why you would disallow `<persName>`, but we can use `<name>` just as well. 
| **editionStmt** | not valid | uses `editionStmt/edition/date` to store the date on which the TEI document is created | We could maybe store the date in `revisionDesc` instead? |
| publicationStmt/**address** | `<address>` is not valid | `<address>` is not part of any document, and consequently not filled by the exporter. However, DHC documents have included it in the past and I would have assumed that conference organizers would use the Fidus Writer settings file to set their address so that we can include it as well. | I believe it is probably correct to leave this info out. It should be included when the documents are assembled into a book of abstracts and actually published. |
| **div** | only allows certain values for div `@types` (like "bibliography", "abstract", etc.), but not for regular divs inside the text body | uses `type="div1"` etc. to make the div hierarchy *inside the body* explicit, following the usage in DHConvalidator | In principle, I agree with the assessment of the jTEI folks that hierarchy information inside type attrs is redundant. So I vote to leave it out. |
| body/**list** | specifies ordered lists as `<list rend="ordered">` | specifies ordered lists as `<list rend="numbered">`. | Since this is already a deviation from DHC behavior, nothing prevents us from using the jTEI convention, here. |
| **formula** | is not valid. No idea how jTEI people use formulae | uses `<formula notation="tex">` for mathematical formulae, in conformance with [the TEI guidelines](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-formula.html#index-egXML-d53e118922) | IMHO, we simply need to deviate from jTEI here. |
| **footnotes** | in jTEI, footnotes just appear in the main text body, leaving things such as styling and numbering to the XSLT scripts which generate the eventual publication formats; Consequently, `<div type="notes">` inside the `<back>` is not valid. | Like DHC, we render a styled and numbered sequence of `<note n="1" rend="footnote text" xml:id="ftn1">` inside a `<div type="notes">` in the `<back>`. | Depends on how backwards compatible we want to be. It would be easy enough to use the jTEI way. Else we would need to modify the schema. | 
| **bibliography** |  uses `<div type="bibliography">` | uses `<div type="bibliogr">` (like DHC) | Frankly, I consider this a nice opportunity to get rid of this weird abbreviation. |
| **bibliography URLs** | uses `<ref target="theURL">`; only allows "crossref" or "bibl" as values for `@type` | uses `<ref type="url" target="theURL">`. | `type="url"` seems redundant anyway, I don't see a reason to not use the jTEI convention. |

A very basic schema, which re-uses jTEI and additionally allows for `<formula>` tags inside paragraphs, could look like the following:
```xml
<?xml version="1.0" encoding="utf-8"?>
<grammar xmlns="http://relaxng.org/ns/structure/1.0"
         xmlns:xlink="http://www.w3.org/1999/xlink"
         xmlns:tei="http://www.tei-c.org/ns/1.0"
         xmlns:teix="http://www.tei-c.org/ns/Examples"
         datatypeLibrary="http://www.w3.org/2001/XMLSchema-datatypes"
         ns="http://www.tei-c.org/ns/1.0">

    <include href="https://vault.tei-c.org/P5/current/xml/tei/custom/schema/relaxng/tei_jtei.rng">
        
        <define name="p">
            <element name="p">
                <zeroOrMore>
                    <choice>
                        <element name="formula">
                            <attribute name="notation"/>
                            <text/>
                        </element>
                        <ref name="macro.paraContent"/>
                    </choice>
                </zeroOrMore>
            </element>
        </define>

    </include>
</grammar>
```
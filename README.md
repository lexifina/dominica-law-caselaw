# Dominica: case law in git

Judgments of the Eastern Caribbean Supreme Court in and for the Commonwealth of Dominica (the High Court of Justice and the Eastern Caribbean Court of Appeal) and of the Caribbean Court of Justice on appeal from Dominica, as the Eastern Caribbean Supreme Court publishes them on [judgments.eccourts.org](https://judgments.eccourts.org/category/commonwealth-of-dominica/): one file and one commit per decision, dated noon America/Dominica on the day of judgment the court records.

**What is in it now:** 461 decisions (366 High Court, 93 Court of Appeal, 2 Caribbean Court of Justice), 1992 to 2026, under `high-court/`, `court-of-appeal/` and `caribbean-court-of-justice/`, by year. The site lists 582 Dominica entries; the rest are listed below.

The text is the court site's own text of each judgment, as its WordPress API serves it (three come from the text layer of the linked PDF); 12 judgments whose PDF is page scans with no text layer are read by OCR (Tesseract, locally) and say so in their header and commit (`Text-source: text by OCR ...`); their text is checked against the vocabulary of the court's typed judgments and the year of judgment, and goes through the same protection, but is not proof-read; otherwise nothing is checked against the PDF. Each commit carries `Court:`, `Decided:`, `In-force:`, `Text-source:`, `Source:` and `Source-pdf:` trailers, and `Case-number:` where the site records one.

## Left out

105 protected matters are not taken: children, adoption, family and matrimonial disputes (including parties who share a surname), sexual offences and anonymised parties, judged from the title and the first page. They are not listed here.

- Pericson Isidore v Marpin 2k4 Ltd (https://judgments.eccourts.org/pericson-isidore-v-marpin-2k4-ltd/): no day of judgment recorded
- Mona Johnson v Michael Simpson Roberts (https://judgments.eccourts.org/mona-johnson-v-michael-simpson-roberts/): no day of judgment recorded
- Nathaniel Hodge v Clara John (https://judgments.eccourts.org/nathaniel-hodge-v-clara-john/): the PDF is page scans with no text layer (not OCRed)
- Verdun David v Elwin Bedneau (https://judgments.eccourts.org/verdun-david-v-elwin-bedneau/): the PDF is page scans with no text layer (not OCRed)
- Peter Winston v Dianne Telemaque (https://judgments.eccourts.org/peter-winston-v-dianne-telemaque/): the PDF is page scans with no text layer (not OCRed)
- Lucretia Gabriel v Joseph LeBlanc (https://judgments.eccourts.org/lucretia-gabriel-v-joseph-leblanc/): the site serves no text and its PDF link does not resolve
- Ronald Green v Petter Saint Jean et al and Maynard Joseph v Roosevelt Skerrit et al (https://judgments.eccourts.org/ronald-green-v-petter-saint-jean-et-al-and-maynard-joseph-v-roosevelt-skerrit-et-al/): the PDF is page scans with no text layer (not OCRed)
- Edison Lewis v Davina Dangleben et al (https://judgments.eccourts.org/edison-lewis-v-davina-dangleben-et-al/): the site serves no text and its PDF link does not resolve
- Josephine Grayson v Joycelyn Seaman (https://judgments.eccourts.org/josephine-grayson-v-joycelyn-seaman/): the site serves no text and its PDF link does not resolve
- Marina Marshall v Lenisha Augustine et al (https://judgments.eccourts.org/marina-marshall-v-lenisha-augustine-et-al/): the PDF is page scans with no text layer (not OCRed)
- MARIA GUYE v FAUSTINUS TOUSSAINT (https://judgments.eccourts.org/maria-guye-v-faustinus-toussaint/): the PDF is page scans with no text layer (not OCRed)
- NICHOLLOS ESPIRIT et al v SPEAKER OF THE HOUSE OF ASSEMBLY (https://judgments.eccourts.org/nichollos-espirit-et-al-v-speaker-of-the-house-of-assembly/): the PDF is page scans with no text layer (not OCRed)
- Samantha Berridge v The Police (https://judgments.eccourts.org/samantha-berridge-v-the-police/): the PDF is page scans with no text layer (not OCRed)
- Telford Shillingford v Police (https://judgments.eccourts.org/telford-shillingford-v-police/): the PDF is page scans with no text layer (not OCRed)
- Lyndon Joseph v The Police (https://judgments.eccourts.org/lyndon-joseph-v-the-police/): the PDF is page scans with no text layer (not OCRed)
- Randolph Williams v The Authorised Officer (https://judgments.eccourts.org/randolph-williams-v-the-authorised-officer/): the PDF is page scans with no text layer (not OCRed)

## Sources

| Source | Kind | Notes |
| --- | --- | --- |
| [Eastern Caribbean Supreme Court, judgments](https://judgments.eccourts.org/category/commonwealth-of-dominica/) | Judgments (text as served, PDFs) | Read on 26 November 2026 through `/wp-json/wp/v2/posts?categories=35`; robots.txt allows all; no terms of use for the judgments were found |

Built by `tools/caselaw_build.py` from the saved API response. Not legal advice and not an official publication. Licence: see `LICENSE`.

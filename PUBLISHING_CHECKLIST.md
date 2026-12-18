# Pre-publish checklist

Run through this for every article before removing `draft: true`.

## CQF guidelines
- [ ] No sentence copied from an exam paper, project brief, lecture slide or lab.
- [ ] No mention of exam numbers, question numbers or slide numbers.
- [ ] Every line of code was written for this article, or comes from a credited open-source library.
- [ ] Data comes from a public source that is named and linked (no CQF-provided datasets).
- [ ] Parameters and data differ from any exam, so nothing reads as an answer key.

## Quality
- [ ] The math has been re-derived and checked (see the "Fix before publishing" list in the plan).
- [ ] Results reproduce from a clean environment (`pip install -r requirements.txt`, then `quarto render`).
- [ ] Every chart has a title, labelled axes with units, and a one-line reading in the text.
- [ ] Limitations section is honest about what the model does not capture.
- [ ] Links to the code repository and data sources work.

# TenderProof demo

**Live page:** https://passportpowell.github.io/tenderproof-demo/

TenderProof is a reading test for AI tender tools. It asks five questions about each practice tender, checks the answers against the documents, and checks the advice on whether to bid. One false or unproven answer fails the test.

On 30 December 2026 I gave six AI models the same 60 practice tenders. The page shows their real replies on all 60, and how each was marked. You can also ask a tender questions, or decide for yourself. The answers to your questions are looked up in the tender; no AI writes them.

| Model | Tests passed, full instructions | Tests passed, short instructions |
|---|---|---|
| GPT-6.3 Astra | 10 of 10 | 10 of 10 |
| Claude Opus 5.6 | 10 of 10 | 10 of 10 |
| Gemini Neon | 10 of 10 | 10 of 10 |
| Gemini Hydrogen | 10 of 10 | 7 of 10 |
| GPT-6 Luna | 3 of 10 | 2 of 10 |
| Claude Haiku 5.5 | 2 of 10 | 2 of 10 |

Each test is six tenders and 30 answers. Each model had one try at each test, at medium effort, with no tools.

It's an early prototype.

## Files

- `index.html`: the page, its script and the recorded results.
- `fonts/`: the two fonts and their licences.

The TenderProof code isn't in this repository.

## Run it

Open `index.html` in any browser.

## Credits

I made up the buyers, the firm, the dates, the sums and the requirements. The tender titles come from Contracts Finder and contain public sector information licensed under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/).

Schibsted Grotesk and Source Serif 4 are used under the SIL Open Font License.

Built by [Otis Powell](https://www.otispowell.co.uk/).

# Broadcastwell

When buyers ask AI, does it name you?

Broadcastwell is AI visibility software for companies. We ask five AI engines the questions your buyers ask, keep every answer, and write the page for each question that leaves you out. The five are ChatGPT, Claude, Perplexity, Google AI Overviews and Google AI Mode.

[Check my company, free](https://app.broadcastwell.com/start?utm_source=github&utm_medium=social&utm_campaign=organic-dec26). We ask AI engines three questions your buyers might ask, and you can change each one. No card and no account needed.

## Plans and prices

Broadcastwell Fix is $49 a month, Growth is $199 a month and Done for you is $790 a month. Each is billed monthly, with no minimum term. The check with three questions is free. Our older services take no new orders. Prices of 23 December 2026. Today's prices are always on [the price page](https://broadcastwell.com/pricing).

Comparing tools? See [AI visibility software compared](https://app.broadcastwell.com/compare) and [the questions buyers ask before they choose](https://app.broadcastwell.com/answers).

The rest of this page is about the open files. You can download them, count them again and use them in your own work under each repository's license.

## Test one of our claims in one minute

Every answer in our Index has a receipt: the question, the engine, the time, the pages it cited and a hash of the full text. The verifier compares a receipt with the published dataset.

1. Open [receipt crm, question 1, ChatGPT, run 1](https://broadcastwell.github.io/receipt-verifier/?record=crm%7C1%7CChatGPT%7C1).
2. Wait about ten seconds. The page reads the public files from your browser.
3. Read the verdict and the nine checks under it. Each one says what it compared.

Change the 1 at the end to 2 and you have the next run of the same question. The code is in [receipt verifier](https://github.com/Broadcastwell/receipt-verifier).

## Count a study again in five minutes

We asked five engines "A or B?" about pairs of software products, three times each. How often does an engine pick one winner? Download [HEAD_TO_HEAD_DATA.csv](https://raw.githubusercontent.com/Broadcastwell/head-to-head-2026-10/main/HEAD_TO_HEAD_DATA.csv) and run this with Python 3 in the same folder:

```python
import csv
from collections import Counter

rows = [r for r in csv.DictReader(open("HEAD_TO_HEAD_DATA.csv", encoding="utf8"))
        if r["type"] == "head_to_head" and r["status"] == "scored"]
asked = Counter(r["engine"] for r in rows)
won = Counter(r["engine"] for r in rows if r["verdict_or_first_alternative"] in ("A", "B"))
for engine in asked:
    print(engine, won[engine], "of", asked[engine])
```

You should see this:

```text
ChatGPT 23 of 72
Claude 15 of 72
Perplexity 21 of 72
Google AI Overviews 11 of 71
Google AI Mode 5 of 72
```

That is 75 of 359 answers with one winner. In 271 of the others the engine picked both, each for another kind of buyer. In a spreadsheet, filter `type` to head_to_head and `status` to scored, then count A and B for each engine.

To see how steady an answer is, sort by `category`, `question_id` and `engine` and compare the three repeats. The answers are from 22 and 23 September 2026. An AI model coded them under a written rule, and the rule is in the repository.

## What is here

- [Head to Head](https://github.com/Broadcastwell/head-to-head-2026-10): See who the engines pick when a buyer asks A or B. 900 answers. DOI [10.5281/zenodo.23202939](https://doi.org/10.5281/zenodo.23202939).
- [State of GEO 2026](https://github.com/Broadcastwell/state-of-geo-2026): See which websites one engine cited in 860 answers, July 2026. DOI [10.5281/zenodo.21537013](https://doi.org/10.5281/zenodo.21537013).
- [Wrong About You](https://github.com/Broadcastwell/wrong-about-you-2026-10): Read what five engines state about 70 software vendors. Team review is in progress, and no statement is analyst verified. CC BY 4.0. DOI [10.5281/zenodo.23270124](https://doi.org/10.5281/zenodo.23270124).
- [The AI Written RFP](https://github.com/Broadcastwell/ai-written-rfp-2026-10): See which requirements the engines list before they name a vendor. Team review is in progress. DOI [10.5281/zenodo.23271935](https://doi.org/10.5281/zenodo.23271935).
- [The Agent Gap](https://github.com/Broadcastwell/agent-gap-2026-10): See where one AI agent got stuck on 70 vendor websites. DOI [10.5281/zenodo.23197560](https://doi.org/10.5281/zenodo.23197560).
- [AI crawler log](https://github.com/Broadcastwell/ai-crawler-log): Count the AI crawlers on your own website, and check which are real. It runs in your Cloudflare account.
- [AI Source Standard](https://github.com/Broadcastwell/ai-source-standard): Add "an AI assistant" to the question "How did you hear about us?" in your forms and CRM.
- [Connectors](https://github.com/Broadcastwell/bw-connectors): Read your Broadcastwell results in Slack, Looker Studio, n8n or your own code. A demo key for a made up company is included.

The largest file is not on GitHub: [the Absence Index](https://index.broadcastwell.com), 286 companies in 14 categories, September 2026, with every published answer. DOI [10.5281/zenodo.22907695](https://doi.org/10.5281/zenodo.22907695). [Every figure comes from the published method, v1.1.](https://broadcastwell.com/methodology)

Also free to read: [Shortlist Gap](https://doi.org/10.5281/zenodo.22982425), [what AI visibility costs](https://doi.org/10.5281/zenodo.22982429), [run to run noise](https://doi.org/10.5281/zenodo.22982431) and [The Absence Manual](https://docs.broadcastwell.com).

Where these files name a company: observed answers on stated dates, not a ranking and not a judgment of product quality.

Found a mistake? Open an issue in that repository, or write to us.

[Plans and prices](https://app.broadcastwell.com/fix/pricing) | [Sample account, a company we made up](https://app.broadcastwell.com/sample-account/home) | [Connect your tools](https://app.broadcastwell.com/connect)

Delivery lead: Priya Nair, Management Consultant.

Broadcastwell LLC, 517 E Kirkwood Ave, Bloomington, IN 47408. [hello@broadcastwell.com](mailto:hello@broadcastwell.com)

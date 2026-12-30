# Awesome AI SEO Experiments

Experiments on how AI assistants and AI search find, read and cite web pages: ChatGPT, Claude, Perplexity, Gemini and
Google's AI Overviews. Every entry states a method and reports numbers. Opinion pieces, tool roundups and vendor
landing pages are not listed.

Other lists cover tools and guides for GEO and AEO. This one covers only work you could repeat: a question, what was
done, and what came out.

Maintained by [Kei Watanabe](https://aiseolabnotes.com/about/), who writes [AI SEO Lab Notes](https://aiseolabnotes.com/).
Entries marked **(ours)** are from that site or from our papers.
Entries marked **(submitted by the author)** were sent in by the person or company that did the work.

## What gets listed

1. It asks one question about AI assistants or AI search and the open web.
2. It says what was done: the pages, prompts or logs, the dates, and how many.
3. It reports numbers, including results that showed nothing.
4. It is public and free to read.

## Access: crawlers, fetchers, robots.txt and firewalls

- **(ours)** [Does ChatGPT obey robots.txt when someone asks it to open your page?](https://aiseolabnotes.com/notes/robots-txt-and-user-fetchers/) - Test pages closed to each assistant, then asked for by a person.
- **(ours)** [Who asks for llms.txt? Seven days of one site's log](https://aiseolabnotes.com/notes/who-asks-for-llms-txt/) - A count by user agent from a request log.
- **(ours)** [We told Bing about 5,000 updated pages. It did not crawl them any sooner.](https://aiseolabnotes.com/notes/bing-url-submission/) - URL submission against a held-back group.
- [Scrapers selectively respect robots.txt directives: evidence from a large-scale empirical study](https://arxiv.org/abs/2505.21733)
- [Somesite I Used To Crawl: Awareness, Agency and Efficacy in Protecting Content Creators From AI Crawlers](https://arxiv.org/abs/2411.15091)
- [Consent in Crisis: The Rapid Decline of the AI Data Commons](https://arxiv.org/abs/2407.14933)
- [AI Crawler Access for AEO and GEO: How Startup Websites Treat AI Search and AI Training Crawlers in robots.txt](https://arxiv.org/abs/2611.36714)
- [Agent-Targeted Cloaking on the Web](https://arxiv.org/abs/2611.38549)
- [Free to Leave, Choosing to Stay: Websites and Google's AI Overviews Opt-Out](https://arxiv.org/abs/2611.37645)
- [Fetch, Read, Reuse: How AI Search Agents Bend the Web's Rules](https://arxiv.org/abs/2611.30546)
- [When 200 OK Is Not an Answer: Silent Fetch Failures in Agentic Web Content Acquisition](https://arxiv.org/abs/2611.00884)
- **(submitted by the author)** [What GPTBot Saw on My Site: No Images, No CSS, No Sitemap](https://benchjournal.com/gptbot-log-analysis/) - Seven days of raw server logs, 12 to 19 October 2026, from two sites on one host. On the first site (4,265 requests), robots.txt allowed GPTBot, but it got status 429 on 14 of 14 requests; on the second site, on 323 of 363. In later tests, a one-character change in the user agent (GPTBotX) returned 200, which the author reads as a user-agent rule at the host's CDN edge.
- **(submitted by the author)** [We checked 6,216 sites: does robots.txt let AI search in?](https://headlark.com/guides/ai-crawlers-study) - The live robots.txt of 6,216 sites from 17 public website showcases (not a random sample), read on 27 December 2026 for eight crawlers, home page only. 6,046 (97%) let OAI-SearchBot, Claude-SearchBot and PerplexityBot in. Of 575 sites that block GPTBot or ClaudeBot but not Googlebot, 146 (25%) also block at least one of those three.

## What an assistant can read on a page

- **(ours)** [Can ChatGPT and Claude read text that only JavaScript writes?](https://aiseolabnotes.com/notes/javascript-only-text/) - Pages whose key text exists only after a script runs.
- **(ours)** [Will ChatGPT read a Markdown, CSV or XML file?](https://aiseolabnotes.com/notes/file-types-chatgpt-reads/) - The same fact served in several file types.
- **(ours)** [Ask an assistant about your page twice: does the second ask reach your server?](https://aiseolabnotes.com/notes/asked-twice/) - Repeat asks checked against the server log.

## Measuring visits and attribution

- **(ours)** [Can you see a click from ChatGPT or Claude in your analytics? 40 clicks we made ourselves](https://aiseolabnotes.com/notes/chatgpt-clicks-are-tagged-claude-clicks-are-not/) - Known clicks followed into the log and into GA4.
- **(ours)** [ChatGPT traffic came back in GA4. In our CDN logs, the referrer never did.](https://aiseolabnotes.com/notes/chatgpt-traffic-came-back-in-ga4/) - The October 2026 week when ChatGPT links lost their tag.
- **(ours)** [AI bot hits went down where human clicks went up](https://aiseolabnotes.com/notes/bot-hits-down-clicks-up/) - Why we stopped using fetch counts as an outcome.
- **(ours)** [Our ChatGPT traffic grew 37x. We can't say how much of it was our work.](https://aiseolabnotes.com/notes/what-the-37x-was-worth/) - Notice of December 2026: visits jumped in January, more than nine weeks before the first page was rewritten, and our study can't tell what the rewriting did.
- **(ours)** [Disentangling Answer Engine Optimization from Platform Growth: A Log-Based Natural Experiment on ChatGPT Referral Traffic](https://arxiv.org/abs/2606.04362) - Version 1 is being corrected: rewriting the pages did not cause the jump of January 2026. [What was wrong](https://glasp.co/research/measuring-answer-engine-optimization).
- **(ours)** [Do AI Assistants Fetch Empty Pages More? A Pre-Specified Log Study of ChatGPT-User Fetches, Referred Visits and Index Crawls on a Long-Tail Site](https://arxiv.org/abs/2611.41860)
- [The Attribution Crisis in LLM Search Results](https://arxiv.org/abs/2508.00838)
- [Impact of AI Search Summaries on Website Traffic: Evidence from Google AI Overviews and Wikipedia](https://arxiv.org/abs/2602.18455)
- [Measuring Google AI Overviews: Activation, Source Quality, Claim Fidelity, and Publisher Impact](https://arxiv.org/abs/2605.14021)
- [Strategic Response of News Publishers to Generative AI](https://arxiv.org/abs/2512.24968)

## Does changing a page get it cited?

- **(ours)** [Long-form, FAQ, fresh dates, quotes: seven page formats we tested, and the week-1 result that vanished](https://aiseolabnotes.com/notes/seven-page-formats/) - Seven formats against held-back pages, read for four weeks.
- [GEO: Generative Engine Optimization](https://arxiv.org/abs/2311.09735)
- [C-SEO Bench: Does Conversational SEO Work?](https://arxiv.org/abs/2506.11097) ([code](https://github.com/parameterlab/c-seo-bench), [data](https://huggingface.co/datasets/parameterlab/c-seo-bench))
- [What Evidence Do Language Models Find Convincing?](https://arxiv.org/abs/2402.11782)
- [Do Large Language Models Favor Recent Content? A Study on Recency Bias in LLM-Based Reranking](https://arxiv.org/abs/2509.11353)
- [When Content is Goliath and Algorithm is David: The Style and Semantic Effects of Generative Search Engine](https://arxiv.org/abs/2509.14436)
- [What Generative Search Engines Like and How to Optimize Web Content Cooperatively](https://arxiv.org/abs/2510.11438) ([code](https://github.com/cxcscmu/AutoGEO))
- [E-GEO: A Testbed for Generative Engine Optimization in E-Commerce](https://arxiv.org/abs/2511.20867)
- [SAGEO Arena: A Realistic Environment for Evaluating Search-Augmented Generative Engine Optimization](https://arxiv.org/abs/2602.12187)
- [Humanity's Last Choice: A Common Evaluation Standard for Generative Engine Optimization](https://arxiv.org/abs/2610.23541)
- [What Drives AI Citations? Content, Retrieval and Model Knowledge in Generative Engine Optimization (GEO)](https://arxiv.org/abs/2610.15033)

## Which sources get cited, and how engines choose

- **(ours)** [Does ranking in Google mean ChatGPT reads your page? One month of glasp.co, page by page](https://aiseolabnotes.com/notes/google-and-assistants-pick-different-pages/) - Google clicks against assistant fetches for the same pages.
- [Search Arena: Analyzing Search-Augmented LLMs](https://arxiv.org/abs/2506.05334) ([code](https://github.com/lmarena/search-arena), [data](https://huggingface.co/datasets/lmarena-ai/search-arena-24k))
- [News Source Citing Patterns in AI Search Systems](https://arxiv.org/abs/2507.05301)
- [Source Coverage and Citation Bias in LLM-based vs. Traditional Search Engines](https://arxiv.org/abs/2512.09483)
- [Navigating the Shift: A Comparative Analysis of Web Search and Generative AI Response Generation](https://arxiv.org/abs/2601.16858)
- [Answer Bubbles: Information Exposure in AI-Mediated Search](https://arxiv.org/abs/2603.16138)
- [From Citation Selection to Citation Absorption: A Measurement Framework for Generative Engine Optimization Across AI Search Platforms](https://arxiv.org/abs/2604.25707) ([code](https://github.com/yaojingang/geo-citation-lab))
- [Synthetic Sources?: Auditing Generative Search Engine Citations for Evidence of AI-Generated Sources](https://arxiv.org/abs/2605.23684)
- [Prominence-Stratified Failure Modes in Retrieval-Augmented Commercial Recommendation: A 37,000-Run Audit](https://arxiv.org/abs/2605.27439)
- [From Public Posts to AI-Search Citations: Measuring the Fragility of AI Search](https://arxiv.org/abs/2610.11932)
- [Understanding ChatGPT Citations: Evidence from Production Web Search Across Model Generations](https://arxiv.org/abs/2610.15382)
- [Location, Location, Generation: Where You Ask Matters for Generative Engine Optimization](https://arxiv.org/abs/2610.24081)

## Measurement method

- **(ours)** [We read how 13 AI visibility trackers say they measure. Two state a margin of error for their own score.](https://aiseolabnotes.com/notes/how-ai-visibility-trackers-measure/) - A reading of published methods, not an experiment; listed because scores are compared with it.
- [Non-Determinism of "Deterministic" LLM Settings](https://arxiv.org/abs/2408.04667) ([code](https://github.com/breckbaldwin/llm-stability))
- **(submitted by the author)** [Run-to-run noise: what one AI answer tells you and what three do](https://broadcastwell.com/research/run-to-run-noise) ([data](https://doi.org/10.5281/zenodo.22982431)) - 140 buyer questions, three runs each on five engines, 22 to 23 September 2026. 1,765 of 8,458 single-run namings were not repeated by both other runs (count corrected by the author on December 23, 2026; the data files keep the first count, 1,785 of 8,055).
- **(submitted by the author)** [Track whether ChatGPT Search recommends your tool for $0.0012 a check](https://getlinkbunny.com/articles/track-chatgpt-search-recommendations-dataforseo) ([data](https://getlinkbunny.com/downloads/dataforseo/chatgpt-search-first-picks.csv)) - One question asked once a day for 15 days, November 15 to 29, 2026. Using the labels in the article's table, the first pick changed in 11 of 14 day-to-day comparisons.
- **(submitted by the author)** [Does ChatGPT recommend the same businesses every time?](https://tokino.ai/study/who-chatgpt-keeps-naming) ([data](https://tokino.ai/study/who-chatgpt-keeps-naming/counts.csv)) - Seven local trades in ten US cities, December 23 to 26, 2026: 700 ChatGPT answers, then 350 more one to three days later. Of businesses in 8 or more of the first 10 answers, 28 of 35 storefronts and 73 of 91 contractors were in at least 4 of the 5 later ones. Of those named once, 21 of 81 and 31 of 110 came back at all.

## Manipulation

- [Manipulating Large Language Models to Increase Product Visibility](https://arxiv.org/abs/2404.07981) ([code](https://github.com/aounon/llm-rank-optimizer))
- [Ranking Manipulation for Conversational Search Engines](https://arxiv.org/abs/2406.03589)
- [VoteGEO-Bench: Measuring the Impact of Generative Engine Optimization on Electoral Visibility](https://arxiv.org/abs/2610.21330)

One-line findings for each paper, checked against the paper, are in the [reading list](https://aiseolabnotes.com/papers/) on AI SEO Lab Notes.

## Contributing

Pull requests are open to everyone.

- One entry per pull request, placed under the question it answers.
- The entry must meet the four points under "What gets listed".
- **Say in the pull request whether the work is yours or your employer's.** Your own work is welcome; it gets a mark, as ours do.
- No affiliate links, no tracking parameters, no pages behind a sign-up.
- Spam, and entries that are only a product page, are closed without comment.

If the list is useful to you, a star helps other people find it. New experiments from our own site go out by email: [subscribe to AI SEO Lab Notes](https://read.aiseolabnotes.com/subscribe).

## License

[CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). The linked works belong to their authors.

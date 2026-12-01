Connect AI/ML API to help Captain search the web, read web pages, and take page screenshots.

## Setup

Create an AI/ML API key on the [API keys](https://aimlapi.com/app/keys) page and enter it when installing. Tool runs are billed to the AI/ML API account that owns the key, so add credits to that account first.

## Tools

- **Search Web:** Search the web and get the top 5 results with titles, links, and excerpts of up to 400 characters. Runs Tavily search through AI/ML API and costs up to $0.03 per search.
- **Read Web Page:** Read one public web page and get its main text as Markdown, truncated to 8,000 characters. Costs about $0.0013 per page.
- **Take Screenshot:** Take a screenshot of the visible part of a public web page and get a link to the image. Costs about $0.0062 per screenshot.

## Notes

- All tools call the [AI/ML API tools endpoint](https://tools.aimlapi.com/docs) (`POST /v1/tools/run`) with the same key. Prices are listed in the catalog at `https://tools.aimlapi.com/v1/tools` and can change.
- Search Web sets a $0.03 spending cap per search, so a search never costs more than that.
- Read Web Page gives the page 15 seconds to load to stay within Captain's 20-second limit. Pages behind a login can't be read.
- Take Screenshot usually takes 10 to 15 seconds, so very heavy pages can hit Captain's 20-second limit.
- Screenshot links are hosted by the screenshot provider and are public to anyone with the link.

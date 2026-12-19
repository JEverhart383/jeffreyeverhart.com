---
name: "WP Engine"
highlights:
  - "Educated 1000's of developers on headless CMS and web framework best practices across writing, videos, and live events"
  - "Grew a Discord community by 300% from 2022 to 2023"
  - "Supported a Node-based frontend hosting product for the world's largest managed WordPress company, built to compete with Netlify and Vercel"
  - "Contributed to open-source frameworks and plugins like Faust.js and WP GraphQL, which are used by ten of thousands of developers"
  - "Led a full rebuild of Headless Platform docs on Astro starlight, which now serves as the platform for all technical docs and earned a case study from Astro"
  - "Identified ~500K+ of clear incremental ARR opportunity across existing customers when Gatsby Cloud was acquired by Netlify, with the real opportunity size likely being multiples of this number. I called this the Great Gatsby heist"
kind: company
url: "https://developers.wpengine.com/docs/"
positions:
  # Newest first. Two titles, one org — this is exactly the case that makes
  # `organizations` the entity rather than `positions`.
  - title: "Senior Staff Developer Advocate"
    startDate: 2021-06-01   # PLACEHOLDER — set the real dates
    endDate: 2022-01-01
  - title: "Senior Developer Advocate"
    startDate: 2020-06-01   # PLACEHOLDER
    endDate: 2021-06-01
tags: []
---

### The Great Gatsby Heist

When Gatsby Cloud was acquired by Netlify and announced it was shutting down it's hosting platform, I saw thread after thread of upset developer complaining about Netlify in the WP GraphQL Slack workspace. After talking with an engineering manager on the headless team, we queried Gatsby plugin usage across the datawarehouse, which turned out to be significant. I then wrote a script to scrape the `x-powered-by` headers on those websites to create a list of accounts already using us for the headless CMS who would *be required* to move their frontend deployment in the next 90 days. The scraping logic was very simplistic based on a best guess of main domain, and the true opportunity was likely multiples of the initial ~500K ARR. 

The main differentiator of Gatsby Cloud was decreased build times, powered by lots of custom caching platforms like Vercel and Netlify didn't support. Since our platform was container-based and not serverless, we actually offered a lot better build performance than competitors. From this, we created a number of different resources sales and product marketing could use in their outbound efforts to these customers.

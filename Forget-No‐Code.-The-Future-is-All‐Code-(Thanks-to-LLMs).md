As the general population starts to become more familiar with LLMs (which seems increasingly likely), we hypothesize that code becomes more accessible and thus, software functionally becomes ‘no-code’ for any point on the technical spectrum. Open-source software disproportionately benefits from this if one can maximize an open-source library for LLM accessibility.

---

No-code tools have exploded in popularity over the last decade (e.g. [Gartner report](https://www.forbes.com/councils/forbestechcouncil/2023/04/04/how-will-the-no-code-market-grow-in-2023/)). Shopify, Zapier, and Webflow democratized access to technology, letting non-developers perform web operations (set up an eCommerce shop, perform integrative workflows, and design websites) that were previously restricted to developers. By letting more users access these tools, workplace productivity dramatically increased and so we saw corresponding adoption via B2B SaaS ([Zapier, for example](https://zapier.com/blog/no-code-report/)). 

But no-code came at a cost: limited customization. For example, at Roundtable we would often start using a no-code tool and then switch to a full-code solution when we needed anything other than a boilerplate solution. 

A similar trend can be found even more recently on the other end of the spectrum, where we have recently seen many examples of LLMs increasing developer productivity (GitHub copilot, Cursor, Claude/OpenAI, see [spend data on Ramp](https://ramp.com/blog/q2-2024-ai-spend-insights/?utm_content=editors-pick)). These gains are ultimately about easier accessibility. Programmers don’t need to load as much into their brain context to code anymore, and given the vast code training data that LLMs have, they can query using partial code and/or natural language to automatically generate code chunks.

---


These two trends seem to snowball on top of each other: there is a market demand for greater no-code tools, and LLMs provide an incredibly accessible API that enables large customization.
Open-source software may have a competitive advantage in this space because an LLM can store the open-source library in context and let users code with a natural language API. 

We are testing this hypothesis at RoundtableJS, an open-source JavaScript library for survey programming. Our cloud offering includes a code editor preloaded with the library, letting users program surveys using natural language ([link to video](https://www.loom.com/share/7e7f30aa96244542a62d6c6ed125f2d5?sid=01ce3e76-1a48-4222-bd65-6db11ee6a960)). This approach bridges the gap between the flexibility of custom coding and the accessibility of 'no-code' platforms. A non-technical user could request, "Create a multiple-choice question about customer satisfaction with a light blue color scheme," and the LLM will generate the RoundtableJS code.

---


A fun question to wrestle with is how do you design an ‘LLM-friendly’ library? We have spent quite some time doing so, but it is admittedly a work in progress. Making it as customizable as possible – in terms of styling, logic, and features – maximizes the chance that these users have a good experience and get the survey they ask for. We also designed it so that the survey is completely defined in a single script, reducing the complexity and increasing the speed of AI updates. As we collect more data on how people use the AI editor, we can start to optimize the library to fit users’ query semantics. In the long run, we believe this approach will make RoundtableJS ultimately accessible to users across the technical spectrum.

---

In summary, as LLMs become more prevalent and powerful, the distinction between 'code' and 'no-code' will blur. Users will be able to harness the full customization capabilities of programming languages without needing to fully master coding syntax. These trends may provide an especially strong tailwind for open-source projects. To build software for the future, you may want to build open source and for LLMs.

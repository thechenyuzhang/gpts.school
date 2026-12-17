# GPTs.school · From reading a whitepaper to writing a proposal

I bought the domain and built the first prototype because I wanted learners reading Web3 whitepapers to do something with the argument. Could a discussion change the proposal they wrote afterward?

The [React router](src/index.js) separates [conversation](src/App.js) at `/gpt` from [drafting](src/components/EmailCompose.js) at `/email`. That made each interaction easy to try independently. Carrying the reasoning from one screen to the next is the hard part left open.

## A paper exercise for the two screens

> **Fictional excerpt** · A shorter voting window lets a community act faster without reducing participation.

| Step | A learner's possible work |
|---|---|
| First draft | “We should close votes after two days.” |
| Discussion | “Who would miss a vote announced just before a weekend? How would we count them?” |
| Revised proposal | “Compare two-day and seven-day voting windows on similar proposals. Record both time to decision and the fraction of eligible members voting, split by weekday and weekend starts.” |

The revision gives the original promise a chance to fail. That is the change I would look for when evaluating the exercise. The example is hand-written. The client does not establish a saved course workflow, group discussion service or measured learning effect.

<details>
<summary>Explore the React routes</summary>

```sh
npm ci && npm start
```

Start at [the landing page](src/components/LandingPage.js) on `/`. Visit `/gpt` and `/email` separately and use fictional text to inspect the two interfaces. Other routes include image and portfolio experiments. Some integrations use historical APIs. Keep model credentials on a server.

</details>

[Project history (archive)](https://github.com/thechenyuzhang/gpts.school/blob/ac008c92cfe92d14b2fa8c147ce9dcb3db62ee4b/README.md)

[Chenyu Zhang](https://www.chenyuzhang.com/) · [More projects](https://www.chenyuzhang.com/#home)

# GPTs.school · Experiments in AI-assisted learning

The project began with a question about reading difficult whitepapers. How could a learner move from understanding an argument to discussing it and writing an original proposal? This repository collects early interface experiments around that goal.

## Follow one idea through three activities

Use the fictional claim “Shorter lessons make practice easier.” It is deliberately incomplete. It offers a simple way to distinguish comprehension from application.

| Activity | Prompt for the learner | What a reviewer can look for |
|---|---|---|
| Read | What is the claim and which words need definitions? | Distinguishes a claim from its evidence |
| Discuss | What would change your mind? | Names a comparison or alternative explanation |
| Write | Propose a small test to a classmate | Connects a concrete method to the original claim |

The three activities express a design goal. The current code preserves separate screens, so a reader should inspect how information crosses routes before assuming that a discussion becomes a saved proposal.

## Implementation

Follow [the router](src/index.js) to [the landing page](src/components/LandingPage.js), the [conversation screen](src/App.js) and [email drafting](src/components/EmailCompose.js). Other routes experiment with image creation and portfolio workflows.

Start the React development server and inspect `/`, `/gpt` and `/email`. For a walkthrough, use a short public excerpt and a fictional response. Keep model credentials server-side. Some API integrations date from the original prototype.

## Run locally

```sh
npm ci && npm start
```

## Prototype scope

The router connects several independent experiments. A complete course, group discussion backend and learning outcomes are outside what this snapshot establishes.

## A useful next experiment

Hold the excerpt constant and compare a first draft with a revision after questioning. Score whether the revision adds a testable assumption or a specific counterexample. A longer reply or a polished email alone would say little about understanding.

[Project history (archive)](https://github.com/thechenyuzhang/gpts.school/blob/ac008c92cfe92d14b2fa8c147ce9dcb3db62ee4b/README.md)

[Chenyu Zhang](https://www.chenyuzhang.com/) · [More projects](https://www.chenyuzhang.com/#home)

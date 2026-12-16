# GPTs.school • Experiments in AI-assisted learning

The project began with a question about reading difficult whitepapers. How could a learner move from understanding an argument to discussing it and writing an original proposal? This repository collects early interface experiments around that goal.

## How it works

Follow [the router](src/index.js) to [the landing page](src/components/LandingPage.js), the [conversation screen](src/App.js) and [email drafting](src/components/EmailCompose.js). Other routes experiment with image creation and portfolio workflows.

Start the React development server and inspect `/`, `/gpt` and `/email`. For a walkthrough, use a short public excerpt and a fictional response. Keep model credentials server-side. Some API integrations date from the original prototype.

## Local setup

```sh
npm ci && npm start
```

## What you can inspect

The router connects several independent experiments. A complete course, group discussion backend and learning outcomes are outside what this snapshot establishes.

Local verification covered syntax in 28 JavaScript or TypeScript files. The command above is a setup path. A complete application build remains unverified.

[Project history at the original revision](https://github.com/thechenyuzhang/gpts.school/blob/ac008c92cfe92d14b2fa8c147ce9dcb3db62ee4b/README.md)

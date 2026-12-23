# AI App Builder for iOS: How Newly Turns a Chat Into an App Store App — Real Pricing, Credit Costs, and When a Rival Fits Better

If you searched for an AI app builder for iOS, you probably want the same three things: describe your idea, watch it become a real iPhone app, and get it into the App Store without buying a Mac or learning Xcode. That's exactly what Newly does. You type what you want in a chat, its agent writes the app in React Native with Expo, previews it in your browser, and when you're ready it builds the app on a cloud Mac, signs it, and uploads it to App Store Connect for TestFlight and the App Store. Windows, Linux, and Chromebook all work, because the heavy lifting happens on Newly's machines.

This page covers what it costs (including the credit math that most reviews skip), what publishing actually requires, where Newly genuinely beats the alternatives, and where it doesn't — so you can decide without opening another tab.

## What Newly costs

There's no free plan and no free trial. A new account starts at 0 credits, and you need a positive balance before the agent will build anything. That's the single most important fact on this page, so let's get the full price list out first. Every tier includes the same features — the Newly Agent, iOS and Android builds, publishing to TestFlight, the App Store, and Google Play, app landing pages and domains, and human chat support. The only thing that changes between tiers is how many credits you get.

| Plan | Price | Credits/month | Get started |
| --- | --- | --- | --- |
| Apex 100 | $25/month | 100 | [ Start a plan](https://newly.app/?ref=li1t) |
| Apex 200 | $50/month | 200 | [ Start a plan](https://newly.app/?ref=li1t) |
| Apex 400 | $100/month | 400 | [ Start a plan](https://newly.app/?ref=li1t) |
| Apex 800 | $200/month | 800 | [ Start a plan](https://newly.app/?ref=li1t) |
| Apex 1,600 | $400/month | 1,600 | [ Start a plan](https://newly.app/?ref=li1t) |
| Apex 3,200 | $800/month | 3,200 | [ Start a plan](https://newly.app/?ref=li1t) |
| Apex 6,400 | $1,600/month | 6,400 | [ Start a plan](https://newly.app/?ref=li1t) |

The math behind the table:

- **Every plan works out to 4 credits per $1** — 25 cents a credit on monthly billing.
- **Annual billing costs less.** The entry tier is $240 a year on annual billing, about 20% off; Newly's billing docs describe the same discount applying to the higher tiers. If annual matters to you, confirm the number on the checkout screen before you pay.
- **Plan credits don't roll over.** Whatever you don't use expires at the end of each month. If your build schedule is lumpy, one-time top-ups run from $5.80 (for $5 of credit) up to $2,900 (for $2,500), last 12 months, and cost roughly 16% more per credit than plan credits.
- **Apple and Google charge separately.** Publishing to the App Store or TestFlight requires an Apple Developer Program membership at $99 a year, paid to Apple. Google Play needs its own developer account. Neither fee goes through Newly.

For most first-time builders, the $25 tier is the right entry point — start there, and [👉 set up your Newly account here](https://newly.app/?ref=li1t) when you're ready.

## How building actually works

You describe the app in plain language — the way you'd explain it to a developer friend. The agent plans it, builds it, and gives you a working preview in your browser. You keep iterating in chat until the app does what you want.

Publishing to iOS is a chat command, not a DevOps project. Ask the agent to ship to TestFlight, and a card opens in the chat. Sign in with your Apple account once, and Newly handles the parts that normally eat a weekend: creating the app record in App Store Connect, registering the bundle ID, enabling the capabilities your app uses, then building on a cloud Mac, signing, and uploading. That build-and-upload step usually takes 10 to 25 minutes. Apple then processes the build — typically 5 to 30 minutes — before it shows up in TestFlight, where you can install it on your own iPhone and invite testers. Build numbers increment automatically between uploads; the version your users see comes from your project's `app.json`, and you can just ask the agent to bump it.

One honest caveat: the TestFlight upload doesn't use your credits, but getting to a submittable app does. A quick question to the agent can cost a fraction of a credit, while a first build of a new app can eat a meaningful chunk of your monthly allowance. Newly's billing docs describe spending as per-message with no fixed rate, so treat the first month as a calibration exercise.

A few requirements worth knowing before you buy, because any one of them will block a publish:

- An Apple Developer Program membership ($99/year, paid to Apple).
- The organization owner or admin role in Newly — only owners and admins can connect Apple and start uploads, and only the organization owner can buy credits or change plans.
- A saved Newly cloud project (publishing doesn't work from throwaway chats).
- An `app.json` file, which new Newly projects already use.
- If your app uses the optional Newly Backend, that backend has to be deployed to production first. The ship card offers a one-click deploy if it isn't.

## What's included at no extra credit cost

This matters more than it sounds, because some AI builders charge you for every build and test cycle. On Newly, the following don't touch your credit balance: browser previews, native builds, TestFlight uploads, and hosting on the Newly Backend. Your credits go to the agent conversation — the building and changing — not to the machinery around it. If you're the type who ships twenty builds a day while tuning a screen, that's the difference between a plan that lasts a month and one that's gone by Tuesday.

## The honest downsides

- **You can't try before you pay.** Borel gives free daily credits, Adalo has a free tier, Rork lets you design for free. Newly starts everyone at zero. If touching the product matters to you, that's friction.
- **Credits expire monthly** and the per-message pricing means your costs vary with how much you lean on the agent.
- **A few of Newly's own secondary pages have shown older, inconsistent pricing** (50 credits for $25 instead of 100) and the credit-usage docs have had discrepancies between pages. The main pricing page is the one to trust; if any number here disagrees with what you see at checkout, believe the checkout.
- **React Native, not native Swift.** More on why that can be a feature below — but if your app leans hard on health data, widgets, AR, or deep hardware integration, read the alternatives section first.

## How Newly compares to the other iOS AI builders

Prices and capabilities below come from each vendor's own site as of October–November 2026, and every App Store route also requires Apple's $99/year Developer Program.

| Builder | What it writes | Getting to the App Store | Paid plans from |
| --- | --- | --- | --- |
| **Newly** | React Native (Expo) | Built, signed, uploaded from a cloud Mac | $25/mo (100 credits) |
| Borel | Native Swift/SwiftUI | Built and uploaded for you; free simulator in browser | $25/mo |
| Rork | Native Swift/SwiftUI | Builds and uploads to App Store Connect; cloud simulator | $20/mo (100 credits) |
| FlutterFlow | Flutter | One-click publishing on paid plans | $39/mo |
| Replit | React Native (Expo) | Guided, through TestFlight | $20/mo |
| Bolt | React Native (Expo) | You build, sign, and submit from your own terminal | $25/mo |
| Lovable | Web apps only | No built-in App Store flow | $25/mo |

When Newly is the better pick:

- **You want iOS and Android from one project at the entry price.** Borel and Rork write beautiful native Swift, but they're iPhone-first tools. Newly's same chat and same codebase produce an Android app and a Google Play publish path. If "both stores" is the goal, that's Newly's clearest advantage.
- **You want code you can hand to any developer.** React Native and Expo are among the most widely used mobile stacks in the world. Newly lets you download the full source as a ZIP or keep it synced with your own GitHub repository, and you own it outright. Borel gives you standard SwiftUI you can open in Xcode — also legitimate, but iOS-locked.
- **You want the publishing pipeline done for you end to end.** Bolt generates Expo code too, but you're on your own for building, signing, and submission. Newly does those steps on its own machines.

When a rival is genuinely the better answer:

- **Your app is deeply Apple-native.** HealthKit, HomeKit, widgets, AR with LiDAR, in-app purchases through Apple's own paywall — Borel writes real Swift and SwiftUI, compiles with Xcode, and its apps reach Face ID, the camera, sensors, and Apple Health directly. For a straight iPhone-only product in that territory, Borel at $25/month is the stronger tool.
- **You want to test native Swift for free before committing.** Rork starts at $20/month and lets you design and preview screens without paying; its top tier covers iPad, Apple Watch, and Vision Pro.
- **You'd rather not prompt at all.** Adalo is the opposite philosophy: a visual no-code editor where you build every screen by hand, with a built-in PostgreSQL database, true native IPA and AAB builds, and no code to maintain. It's free to try (5 AI prompts a month) and its Builder plan at $65/month unlocks store publishing. Slower to a first version, but nothing about it depends on how well you phrase a prompt.
- **You want to build entirely from your iPhone.** Vibecode is an iOS app you install from the App Store that builds SwiftUI or React Native apps on your phone, with its first real app free and subscriptions from $9.99/week. AppMare, also iPhone-based, builds compiled .NET MAUI apps from 235 templates with Firebase, in-app purchases, and PayPal built in — a good fit if you're comfortable with C#.

The web-only tools — Lovable, v0, Base44 — are fast and cheap, but they produce web apps, and getting those into the App Store means wrapping them yourself. That's a different product category, and worth knowing before you click buy on any of them.

## Quick answers

**Do I need a Mac?** No. Newly builds on its own cloud Mac; your computer only runs the browser.

**Can I publish from Windows?** Yes — that's the core of the product. The whole flow, from first prompt to TestFlight upload, runs in the browser.

**Will Apple approve an AI-built app?** Apple reviews every submission on its own merits regardless of which tool made it, and nobody can promise approval. Keep your app polished, functional, and honest about what it does.

**Do I own the code?** Yes. Download it as a ZIP any time, or sync it with your own GitHub repo. You publish under your own Apple Developer account, so the App Store listing is yours too.

**What about Google Play?** Included in every Newly plan. You need a separate Google Play developer account, and Newly builds the Android version from the same project.

## The bottom line

Newly is the most complete chat-to-App-Store pipeline at the $25 entry tier: agent builds, cloud Mac builds and signs, TestFlight upload handled for you, Android included, and source code you fully own. Its two real tradeoffs are the absence of any free tier and React Native instead of native Swift. If you're building a typical product or business app and want it on both stores without owning a Mac, that trade is easy to accept. If you're building something that lives and dies on deep iPhone hardware features, Borel's native Swift will serve you better — and it's fine to say so.

If that trade works for you, [👉 pick a Newly plan and start building here](https://newly.app/?ref=li1t). Start at $25/month, spend your first month learning where the credits actually go, and you'll know by the second month whether to top up, size up, or ship.

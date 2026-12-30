# AWS Security Study Path: Hands-On Build Order

I created this build order for anyone who wants to pass the AWS Certified Security - Specialty exam, or who wants hands-on experience launching AWS services and configuring resources. It gives you a structured learning path to follow, one step at a time.

This is just one example of what you can do. I use it to guide my own study strategy, and you can use it as well.

## What's included

- **[Build order spreadsheet](build-order.xlsx):** 27 steps (0 to 26) in the order to build them. Each step covers what you're learning, what to build, why it matters for security, an exam cue and the expected cost. There are also tabs for security tools, study sessions and teardown.
- **[Architecture diagram](diagrams/target-architecture.png):** a study guide that shows how the components work together.

## How the components fit together

Use this diagram as a study guide. It shows what the architecture looks like once steps 0 to 23 and the security tools are in place. Black circles match the step numbers in the spreadsheet, and red "T" badges match the security tools tab.

![Study guide diagram of the completed AWS security architecture](diagrams/target-architecture.png)

The [SVG version](diagrams/target-architecture.svg) is easier to zoom in on.

## How to use it

1. Download `build-order.xlsx` and read the "How to use" tab.
2. Work through the steps in order. Each one lists the steps it depends on.
3. Before you build, read the step's purpose and exam cue. Afterwards, check yourself against "You've got it when".
4. Fill in the yellow cells (Status, Date done and Notes) to track your progress.
5. Run the teardown checklist at the end of every session.

You don't have to build everything. Some steps are marked optional, and you can study the expensive ones on paper.

## Before you start

- **Cost:** some services bill by the hour. The prices are for `us-east-2` and were checked in December 2026, so check current AWS pricing before you build.
- **Safety:** the example app, OWASP Juice Shop, is vulnerable on purpose. Limit access to your own IP address and never open it to the whole internet.

## Credits

The example app is [OWASP Juice Shop](https://github.com/juice-shop/juice-shop), available under the MIT license. Its code isn't included here.

This is an independent study resource. It isn't affiliated with or endorsed by AWS or OWASP.

# App Artery

**A factory you can send a brief to.**

App Artery is a studio for building and operating digital products. AI-native
delivery teams turn scoped work into tested changes while a person directs
priorities and handles the gates that affect product, risk, and release. This
organization is home to our studio's public front door and our East Africa arm.

The operating direction is **one pilot, many hangars**: coordinate delivery and
maintenance across independent projects without blurring each project's scope
or policy. For the organization-level horizon, read the
[V5 vision note](https://github.com/kelvinmwega/app-artery-agents/blob/main/docs/design/V5-VISION.md).
It is a vision document, not a statement of completed capability.

> Repository links below require App Artery organization access when the
> project is private.

## Projects

### [App Artery Studio](https://github.com/App-Artery/studio-site)

The public face of App Artery: a deliberately small, one-page experience that
shows how the studio works as a team-with-oversight rather than describing it
in a long sales narrative.

[Visit the site](https://app-artery.com) ·
[Read the project guide](https://github.com/App-Artery/studio-site#readme) ·
[Explore the documentation](https://github.com/App-Artery/studio-site/tree/main/docs)

### [Thrivy Technologies](https://github.com/App-Artery/thrivy-technologies)

App Artery's East Africa arm, registered in Kenya in 2019. Thrivy builds
AI-native digital products for Kenyan businesses and includes Kiana Creatives,
its in-house visual studio.

[Visit the site](https://thrivy.app-artery.com) ·
[Read the project guide](https://github.com/App-Artery/thrivy-technologies#readme)
· [Open the developer guide](https://github.com/App-Artery/thrivy-technologies/blob/main/docs/DEVELOPER-GUIDE.md)

### [NewsPulse](https://github.com/kelvinmwega/newspulse)

A daily AI-summarised news feed. Stories from newsrooms around the world, with a
daily AI briefing and a shareable page for every story, rebuilt every six hours
as a fully static site.

[Visit the site](https://newspulse.app-artery.com) ·
[Read the project guide](https://github.com/kelvinmwega/newspulse#readme) ·
[Open the developer guide](https://github.com/kelvinmwega/newspulse/blob/main/docs/DEVELOPER-GUIDE.md)

### [Fleet Log](https://github.com/kelvinmwega/fleet-management)

Workshop management for independent garages: the cars on the floor, what each
one is waiting for, who has it, and what it comes to, without the price tag of a
dealer management system.

[Visit the site](https://fleet-log.app-artery.com) ·
[Read the project guide](https://github.com/kelvinmwega/fleet-management#readme) ·
[Open the developer guide](https://github.com/kelvinmwega/fleet-management/blob/main/docs/DEVELOPMENT.md)

### [asset-mgt](https://github.com/kelvinmwega/asset-mgt)

A small, self-hosted IT asset register. It tracks laptops, phones and other kit
from purchase through assignment, repair and retirement, and answers one
question: who has which laptop, and since when?

[Visit the site](https://asset-mgt-ten.vercel.app) ·
[Read the project guide](https://github.com/kelvinmwega/asset-mgt#readme)

### Morsel

A feature-complete, invite-oriented food social experiment for discovering
dishes through personalized taste similarity. The project is not actively
maintained; the public demo remains available as a record of the completed
experience.

[Visit the live demo](https://app.morsel.app-artery.com) ·
**Status: feature-complete, unmaintained**

## Getting oriented

- Start with each repository's `README.md` for purpose, local commands, and
  deployment notes.
- Use `PRODUCT.md` to understand users, positioning, scope, and product
  constraints.
- Follow `docs/` for architecture, design decisions, feature specifications,
  and operational guidance.
- Treat `src/` and committed configuration as the source of truth; the
  documentation explains how to navigate and change them safely.

In their current implementations, these sites use Next.js, React, TypeScript,
Tailwind CSS, and Node.js 24 with pnpm. They ship static exports through
Terraform-managed AWS infrastructure and GitHub OIDC. This is current project
practice, not a required stack for every App Artery project.

## How we ship

Work moves through small, reviewable pull requests. Each project keeps its own
documentation, policy, checks, and delivery gates; repeatable work can run in
parallel while operators focus on plans, exceptions, and consequential
decisions.

Automation is a force multiplier, not a dark-factory promise. Sensitive work
still receives explicit review, and domain, infrastructure, and deployment
responsibilities remain easy to trace.

## Looking around

- [Browse the organization](https://github.com/App-Artery)
- [View all visible repositories](https://github.com/orgs/App-Artery/repositories)
- [Read about the studio](https://app-artery.com)
- [Explore Thrivy](https://thrivy.app-artery.com)

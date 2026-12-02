---
title: "My Journey with Hedera and Hiero (So Far)"
description: "From my first open source pull request to becoming a committer on the Hiero JavaScript SDK. The hackathons, the people, the events, and what I'm focused on next."
date: "2026-12-02"
tags: ["hedera", "hiero", "open-source", "web3", "community"]
---

## So... How Did I End Up Here?

People ask me this a lot.

"How did a developer from Kampala end up reviewing and merging code on a global ledger project?"

Honestly? One small step at a time. A lot of curiosity. And a lot of not quitting.

This post is the story so far: what I've built, what I've learned, and where my focus is now. If you've ever wondered what I actually do all day, this is it.

---

## First, What Are Hedera and Hiero?

Before the story, a quick explanation, because these two names confuse a lot of people.

- **Hiero** is the open-source codebase. It lives under Linux Foundation Decentralized Trust, and anyone can use it to run their own distributed ledger.
- **Hedera** is the public network built from that code, governed by a council of organizations from around the world.

Think of it like this:

> Hiero is the engine. Hedera is the car that millions of people actually ride in.

I work on the engine. I also build things that drive the car. That's the short version.

---

## Chapter 1: Falling Into Open Source

![A developer at a laptop, starting the journey](/images/posts/hedera-journey-start.svg)

My open source story didn't start with blockchain. It started with healthcare.

In 2023, I was selected for Google Summer of Code with OpenMRS, an open-source medical records platform used in clinics around the world. In 2024, I got selected again.

That experience taught me something that changed how I see my career:

**The code you write in Kampala can run anywhere in the world.**

You don't need permission. You don't need to relocate. You just need to show up, read the code, and contribute something useful.

Once I understood that, I wanted more of it.

---

## Chapter 2: Meeting Hedera Through Hackathons

![A rocket launching, like a hackathon project going live](/images/posts/hedera-hackathons.svg)

I found Hedera the way many developers do: through a hackathon.

There's something special about hackathons. You get a deadline, a problem, and way too much coffee. And somehow, you come out the other side having learned more in a weekend than in a month of tutorials.

In 2024, I won two Hedera hackathons. One of them was a track win at Hello Future Hackathon 2.0 with Noobisoft, a mini-game that rewarded players with NFTs to show how digital ownership can work on-chain.

Winning was great. But what really hooked me was how much I enjoyed building on Hedera. Fast, predictable, and friendly to developers. I wanted to go deeper.

So I did. I became a **Certified Hedera Developer**, and I kept building. Since then I've worked on projects like Dtrust, a document verification platform on Hedera, and Dino, a retro game built for the Hedera Africa Hackathon.

---

## Chapter 3: From User to Contributor

![A code window, where contribution happens](/images/posts/hedera-contributor.svg)

In September 2024, I joined Open Elements as a software engineer, and that's when things really changed.

I went from *using* the Hiero SDKs to *working on* them.

Today, I'm a **committer on the Hiero JavaScript SDK**, the most widely used SDK in the project.

If you're wondering what "committer" means: it means the community trusts you to review other people's code and merge changes into the project. Every pull request I review is public, every decision is visible, and everything happens under open governance.

That trust isn't handed out. You earn it slowly, one useful contribution at a time.

---

## Chapter 4: Building Tools for Other Builders

At some point I noticed something. Every time I started a new Hedera project, I wrote the same setup code. Again. And again. And again.

So I built a library to fix that.

**Hiero Enterprise JS** removes the boilerplate between the Hiero SDK and a real application, so developers can focus on their product instead of the plumbing. It works wherever your app lives: on a Node.js server, in the browser, or on a phone with React Native. I created it and I maintain it, and other teams now build on top of it.

It's also tested against the **Hiero SDK TCK**, the same compatibility test suite used to check the official SDKs. In other words, it's held to the same standard as the tools it's built on.

Here's how simple it makes things:

```javascript
const topics = new TopicService(new HieroContext());

const { topicId } = await topics.createTopic({ topicMemo: "order events" });
await topics.submitMessage({ topicId, message: "order 42 shipped" });
```

No client setup. No glue code. Just the thing you actually wanted to do.

In 2026, Hiero Enterprise JS won a **Hiero bounty at the Ascension 2.0 hackathon**. That one meant a lot, because it wasn't a weekend project. It was a tool built to make life easier for every developer who comes after me.

---

## Chapter 5: Getting Out of the Terminal

![A community of people connected together](/images/posts/hedera-events.svg)

Open source happens on GitHub. But community happens when people actually meet.

In 2025, I attended two events that stayed with me:

- **Hiero Day in Berlin**, where I met contributors and maintainers from across the ecosystem in person
- **The Open Source Community Africa (OSCA) Festival in Lagos**, which brought together builders and community leaders from across the continent

There's something powerful about finally putting faces to the GitHub usernames you've been reviewing code with for months.

Between events, I stay close to what's happening through the **Hiero and CLPR community calls**. It's the easiest way to stay updated on where the network and the wider ecosystem are heading, and I'd recommend it to anyone who wants to get involved.

---

## Chapter 6: Bringing It Back Home

![A workshop with an audience](/images/posts/hedera-kampala-event.svg)

All of this would mean less if it stayed with me.

In April 2026, I helped organize and lead the **Hiero Kampala community event**, with workshops at Bugema University and Makerere University. We talked about Hiero and distributed ledgers, but more importantly, we talked about what open source can mean for a young developer's life.

How to find a good first issue. How to make contributions that maintainers actually want. How mentorship programs can open doors you didn't know existed.

The best part? Watching students realize this path isn't something that only happens "somewhere else." It can happen right here, in Kampala.

I co-wrote the [official Hiero blog post about the event](https://hiero.org/blog/kampala-hiero-event) if you want the full story.

---

## What I'm Focused On Now

![A network of connected nodes](/images/posts/hedera-whats-next.svg)

If you want to know where my head is at these days, it's mostly three things:

- **Blockchain systems and applied cryptography**, including zero-knowledge proofs
- **Developer tooling** that makes building on Hedera and Hiero simpler for everyone
- **Growing the developer community in East Africa**, starting with universities, because that's where the next generation of builders is

The technical work and the community work aren't separate to me. Better tools make it easier for newcomers to start. More newcomers means more people building better tools. It's a loop, and I want to keep feeding it.

---

## Lessons I've Picked Up Along the Way

- **Start small.** My first contributions were tiny. That's how everyone starts.
- **Read before you write.** Understand the project before opening a pull request. Maintainers notice.
- **Show up consistently.** Trust in open source is built over months, not days.
- **Hackathons are classrooms.** Win or lose, you leave knowing more than when you arrived.
- **Bring people with you.** Your journey gets more meaningful when it opens doors for others.

---

## Final Thoughts

When I started, I didn't have a roadmap that ended with "committer on a global ledger project."

I just had a laptop, an internet connection that worked most of the time, and a lot of curiosity.

If you're a developer in East Africa reading this and wondering if this path is for you: it is. The communities are open. The maintainers are reachable. The door is wide open.

You just have to walk through it.

---

## Helpful Resources

- [Hiero](https://hiero.org) — The open-source project behind Hedera
- [Hedera Documentation](https://docs.hedera.com) — Everything you need to start building
- [Hiero on GitHub](https://github.com/hiero-ledger) — Find a good first issue and make your first contribution
- [Hiero Enterprise JS](https://github.com/hiero-hackers/hiero-enterprise-js) — My library for building Node.js, browser and React Native apps on Hiero
- [Hiero Community Calendar](https://zoom-lfx.platform.linuxfoundation.org/meetings/hiero) — Join the community calls

---

The story isn't finished. Honestly, it feels like it's just getting started.

See you in the next chapter.

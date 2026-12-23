---
title: "My 2027 Resolution: Make AI Work for Me"
date: 2026-12-28T08:00:00-06:00
draft: false
description: "I spend my days helping clients put AI to work. In 2027, I want to bring that same approach to my personal life. Seven principles for building and managing an ecosystem of personal agents."
tags: [GenAI, LLM, Agents, Productivity, Evals]
---

*I spend most of my day around AI: using it to be more productive, helping clients build AI systems, and teaching clients how to get a return on their AI investment. In 2027, I want to take what I do at work and apply it to my personal life.*

My nerdy New Year's resolution this year is to build more personal agents and get better at managing them. Weird, I know.

At work, AI is woven into almost everything I do. I've spent a lot of time building skills, creating reusable prompts, connecting AI to various systems, and helping clients design agentic systems that run on their own: on a schedule, with evals, guardrails, cost controls, and monitoring. Between the ChatGPT and Claude desktop applications, Claude Code, Cursor, and the growing ecosystem of AI tooling, I've become significantly more productive. And it works.

But there is a gap that I've been thinking about more lately.

**At work, I build systems where AI does the work. In my personal life, I'm mostly still just chatting with it. I want AI to be productive for me in my personal life too.**

Outside of work, almost everything still starts with me. I have to remember to open the chat, give it the context, ask the question, and then act on the answer. AI makes each of those steps faster, but the remembering and the initiating are still my job. Checking injury news before fantasy football lineups lock, scanning headlines for the companies I follow or invest in, logging what I ate: AI can help with every one of those, but only if I remember to ask.

I want to apply the same thinking I bring to client work to my own life. I want fewer things that I need to remember to ask about. I don't just want to complete tasks faster. I want fewer tasks that require my attention in the first place. That means handing off the whole loop: something that runs on a schedule, already has the context, does the work, and only comes to me when there is something worth knowing or a decision for me to make. That is the difference between an assistant I use and something I've actually delegated to, and it's the same difference I talk to clients about every week.

For a while, one of my biggest hesitations was cost. At work, there's a business case and a budget behind every system. At home, it's my own wallet, and I already pay for three or four different $20/month AI subscriptions. Why would I start spending additional money on infrastructure and Bedrock model inference when I'm already paying for access to these models and tools?

But I've started to look at that differently. If someone built an application that solved a specific problem in my life exactly the way I wanted it solved, I would probably be willing to pay a monthly subscription for it. Why should I think differently about an application or agentic system that I build myself? Especially when I can build it specifically for how I want to use it, rather than how someone else thinks I should use it.

There is also a difference between the cost of building something and the cost of operating it. Building, experimenting, and iterating with AI can get expensive, but that doesn't necessarily mean the resulting application is expensive to operate. I do the building in Claude Code, which keeps the build cost inside a subscription I'm already paying for, and then run the result in AWS.

Over the last couple of months I've built a handful of these: agents for things like fantasy football, market news, nutrition, and recipes, plus several other smaller tools. None of the principles I've followed are new to me. They're the same things I'd tell a client, scaled down to fit a side project. Here are the ones that I think make it easiest to build, operate, and maintain an ecosystem of personal agents, in case you're also thinking about nerding out in 2027.

## 1. Build for Outcomes, Not Capabilities

One of the challenges with AI-assisted development is that the barrier to building something has gotten incredibly low. That is a great thing, but it also means it's incredibly easy to build something just because you can. Instead of starting with what an agent can do, start with what would make your life better.

- What am I repeatedly doing that I could delegate?
- What information am I repeatedly seeking out?
- What information, if it were pushed to me (instead of me going out to get it), would make my life easier?
- What decisions could I make better if I had more information readily available?
- What things am I not doing today because I simply don't have the time?

I particularly like the last two questions because they aren't necessarily about automating something you're already doing. They're about creating value that didn't previously exist. There are plenty of things I would love to stay informed about, but individually they aren't worth the time it takes to continuously research them. What if that information was just delivered to me when it was relevant?

A news-monitoring agent is a good example. It watches a list of companies and topics, pulls news and filings on a schedule, uses a model to triage what matters, and posts a digest. Anything urgent gets pushed immediately. I was never going to do that research by hand every day, so this is information I simply didn't have before. It lets me keep an eye on investments and topics of interest without a raw feed that I have to parse myself.

There are also things that I periodically ask ChatGPT or Claude to research. If I'm repeatedly asking the same questions, why am I still responsible for initiating that conversation?

Fantasy football is the obvious one for me. Every week I was asking some version of "who should I start?" and "who's worth picking up?" Now a scheduled job syncs league data, watches injury news, and alerts me when something in my lineup needs attention, before I think to ask. And because it's backed by an agentic system, I can still have a multi-turn conversation with it when I disagree or want to dig deeper.

Focus on the outcome and let that dictate what you build.

## 2. Decide on Your Interaction Plane

If you're going to build a collection of personal agents, how are you going to interact with them?

For me, it's Slack. I live in Slack. I work in Slack, my friend group is in Slack, and if my wife needs me during the day, she'll Slack me. So I've created a separate Slack workspace for my personal agents. Most of the agents I interact with have a Slack bot that lets me talk to them in natural language, and also lets them proactively push information to me. I can organize different agents and topics into channels, have conversations in threads, and receive notifications without having to remember to open another application.

One pattern I've come to like is treating channels as intent. In my nutrition agent, posting a photo of a meal in one channel logs it, while posting the same photo in another channel just analyzes it. Summaries and reminders land in their own channel. The agent doesn't have to guess what I want, and I don't have to explain myself every time.

Not everything belongs in Slack. Some of the things I've built have websites because they are more data-driven, require a richer user experience, or are things that I only need to visit periodically. My recipe agent takes recipes in through Slack, but browsing them is a lot nicer on a web page.

The important thing is to be intentional about it and to avoid creating a sprawling landscape of interaction planes. If I build 15 personal agents and each of them has its own application that I need to remember to visit, I've probably created more work for myself. I've also made it considerably less likely that I'll keep using them.

Your interaction plane might be Slack, Discord, email, Telegram, or something completely different. Pick something that fits into how you already operate. And remember that the interaction plane is bidirectional: it's not just where you go to ask your agents questions, it's where your agents come to you.

## 3. Build Things That Are Easy to Tear Down

With building becoming incredibly easy, sometimes it's faster to build something to see if it adds value than to debate it for too long. The way you build something today as a prototype might be very different from how you would build it three months from now, once you've ironed out the features. And sometimes you're going to rebuild something simply because you learned a lot building it the first time, and starting over is easier than changing what you already built. I've accepted that this is going to happen.

So build your personal agents and applications in a way that allows them to be independently deployed, maintained, replaced, and deleted. I don't want to be hesitant to experiment with a new approach because changing one application might break five others. I also don't want to keep paying for infrastructure associated with an application that I stopped using six months ago.

This is the same advice I'd give any team building on AI today, and it applies just as much at home. For me, it means leaning into isolated infrastructure and infrastructure as code. Most of my apps get their own AWS account, their own repository, their own pipeline, and a CloudFormation stack that owns everything the app uses. If I want to get rid of one, I delete the stack, and if I want to be thorough, I close the account. Nothing else notices.

These are personal projects. Give yourself permission to experiment, rebuild, and abandon them. The easier it is to get rid of something, the more comfortable you'll be building it in the first place.

## 4. Establish Patterns and Reuse Them

At work, this is what platform teams and reference architectures are for. At home, the idea is the same: once you find a pattern that works for you, make sure every subsequent build and agent knows about it. This doesn't mean you need to build a sophisticated framework or a collection of shared libraries before you start. For me, it's as simple as a reference file that documents my preferred architecture, technology stack, and implementation patterns.

A lot of the time, I just point my coding agent at another project and essentially say, "Be like that project." That is pretty much how most of my agents got built. The fantasy football agent came first and worked out how to do Slack, scheduling, budgets, and evals. The nutrition agent copied that shape. The recipe agent's developer guide literally says it's the same stack as the nutrition agent. Each one started further ahead than the last.

How do I integrate with Slack? How do I deploy infrastructure? How do I structure my application? How do I handle configuration? How do I track model usage? How do I implement evals? These are things I don't want to reinvent every time I have an idea for a new application.

There is also a longer-term maintenance benefit. If most of my applications are built using Python and React, I have a relatively consistent understanding of what I'm maintaining. When dependencies become outdated or new versions of libraries become available, I can establish a pattern for upgrading them and apply it across my projects. The goal isn't to make every application identical. It's to avoid introducing unnecessary variability into an ecosystem that you're ultimately responsible for maintaining.

## 5. Build for Low Maintenance

These are side projects. I don't want to spend my evenings babysitting my personal agents the same way an engineering team might operate a production application at a software company. The entire point of building these things is to make my life easier.

As part of your reusable patterns, think about how your applications can maintain themselves or, at a minimum, alert you when maintenance is needed. If a scheduled process stops running, I want to know. If an API integration starts failing, I want to know. If a model is being deprecated, a dependency has a security vulnerability, or an application starts consuming significantly more resources than expected, I want to know. What I don't want to do is periodically log into a dozen different applications to make sure everything is still working.

So every agent I build gets an ops channel in Slack or an SNS alert to my email. Failed syncs, errors, alarms, and spend all land there. If I don't hear anything, it's working.

Where possible, build in automated recovery, retries, dependency monitoring, and other mechanisms that reduce the amount of manual intervention required. For things that can't safely be automated, make sure they can notify you and provide enough context to make resolving the issue straightforward.

There is a bit of irony here, but some of the most valuable personal agents you build might be the ones that help you maintain your other personal agents. More on that in the bonus section below.

**Don't automate yourself into having another job.**

## 6. Make Evals Part of Your Foundation

Not everything needs a flagship Anthropic or OpenAI model. Some things do. One of the easiest ways to unnecessarily increase the operating cost of your personal agents is to default to the most capable model available for every task.

But how do you know when you actually need that horsepower? Evals.

If an agent is extracting information, classifying content, summarizing data, or performing some other well-defined task, establish a set of representative examples and determine what good looks like. Then test different models against those expectations. You might find that a considerably less expensive model is perfectly capable of accomplishing the task. You might also find that spending more on a capable model is absolutely worth it for a particular use case.

I've seen both. In my nutrition agent, logging a meal with Sonnet cost about 25 cents. Haiku did it for under 4 cents, which is very tempting. But when I ran the evals, Haiku was less consistent on the thing that actually matters: the same input came back with noticeably different numbers across runs, and it failed one of the cases I'd marked as critical. So that task stays on the bigger model for now. Haiku still does plenty of other work in that app, like matching a scanned barcode to the right product for about a penny.

In my fantasy agent, the orchestrator that figures out what I'm asking and routes it passed every check on Sonnet and about 78% on Haiku. Meanwhile, triaging the firehose of player news is exactly the kind of high-volume, well-defined task where a much cheaper model is fine. The important thing is that you're making those decisions based on something other than your perception of which model is better. I wouldn't let a client choose a model on gut feel, and I don't see why my personal projects should be any different.

The other benefit of establishing evals early is that it makes adopting new models considerably easier. New models are being released at an incredible pace, and I don't want to manually test every application every time one comes out. I want to run my existing evals, compare quality, cost, and performance, and make an informed decision about whether to switch. I can kick off a full model comparison for the nutrition agent from a Slack command, and the scorecard shows up in its ops channel when it's done.

As a side note, this is another great use case for a personal agent: build something that monitors new model releases and notifies you when there is something worth evaluating.

Make evals part of your reusable application patterns, not something you go back and add when you decide your model is too expensive.

## 7. Understand Your Cost and Your Value

One of the benefits of a $20/month subscription is that you generally know what you're going to spend. When you start building your own applications and agentic systems, that isn't necessarily the case. You're paying for infrastructure, model inference, storage, third-party APIs, and potentially a number of other things. As the number of applications grows, understanding where your money is going becomes increasingly important.

I wouldn't put a client's AI system into production without cost controls, budgets, and reporting, so I don't do it with my own. Establish them early. My pattern is three layers. Every model call is metered and turned into dollars by app, task, and model. Each app has a daily spend limit in the app itself, so a bad loop at 2 a.m. can't run up a bill. And each AWS account has a monthly budget, somewhere in the $10 to $40 range, that alerts me well before I hit it. Every morning, yesterday's spend and a projection for the month show up in Slack.

I want to understand what each application costs to operate. I want to know when costs deviate significantly from what I expect. And I want to be able to distinguish between the cost of building and experimenting with an application and the ongoing cost of running it.

But I also don't want to optimize exclusively for cost. If I build an application that costs me $8/month to operate, but I would happily pay $15/month for a commercial application that does the same thing, why am I worried about the $8? Conversely, if I have an application that only costs me $2/month but I haven't used it in six months, why am I still paying for it?

As you build out your ecosystem, periodically ask yourself:

- What does this application cost me?
- Am I actually using it?
- How much time is it giving me back?
- Would I pay for an application that did this?
- Is it providing value that I couldn't otherwise get?

The goal isn't to build the cheapest possible ecosystem of personal agents. It's to build an ecosystem where the value I'm getting significantly outweighs what I'm spending, both in money and in time.

## BONUS: Build a Personal Control Plane

As you start building more of these applications, you're inevitably going to end up with some sprawl: different models, different versions of packages, different infrastructure, different costs, and different applications that need to be maintained. While I want my applications to be independently operated and easy to tear down, there are things that I want centralized visibility into.

- What applications do I have deployed?
- What models am I using across those applications?
- What versions of packages and frameworks am I running?
- Where is my money going?
- Which applications are healthy?
- Which applications need maintenance?
- Which applications am I actually using?

This is where the idea of a personal control plane comes in. It's a scaled-down version of the centralized platform I'd recommend to any company running more than a handful of AI applications. Rather than having to independently inspect every application, establish a common pattern that allows your applications to report information back to a centralized hub.

I've started building mine. It keeps a registry of every app, and every day it looks across all of them: cost by app and by model, which models and agent frameworks each one uses, recent deploys, alarms, and who is actually using them. When I create a new AWS account for a new app, it notices and asks whether I want to register it.

It also has a maintenance view. Every morning it checks each app for runtimes approaching end of life, models that are being retired, dependencies with known security advisories, and code that was committed but never deployed. Anything serious gets turned into a notification. And when I find a bug in an app, I can log it from that app or from Slack, and the next time I open that project with my coding agent, it knows where to find the list.

Over time, that hub could become more than just a dashboard. It could help identify opportunities to reduce costs, recommend model upgrades, identify outdated dependencies, or even coordinate maintenance across your applications.

I wouldn't recommend building this before you build your first personal agent. You probably don't even need it after your fifth. But as your ecosystem grows, having a centralized place to understand and manage it becomes increasingly valuable.

And if you've established consistent patterns from the beginning, building that control plane becomes considerably easier. Mine works because every app reports model usage the same way, deploys the same way, and lives in its own account under the same organization. I didn't have to teach it about fifteen different snowflakes.

## Bringing It Home

I don't expect to stop using ChatGPT, Claude, or any of the other AI tools that have become part of my everyday life. There will always be value in sitting down and working through a problem with AI. But at home, I want to spend less time asking AI to help me do things and more time building systems that do them for me, the same way I would at work.

I want information to find me rather than me having to find it. I want recurring tasks to happen without me having to remember them. I want to be able to experiment with new ideas without creating an ever-growing maintenance burden. And I want to build an ecosystem of personal agents that continues to deliver value long after I've closed my laptop.

I spend my days helping clients put AI to work. In 2027, I want to put it to work for me.

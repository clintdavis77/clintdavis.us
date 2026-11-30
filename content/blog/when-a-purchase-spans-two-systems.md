---
title: When a purchase spans two systems
description: "What the Georgia Tech meal-plan platform taught me about queues, partial failures, and designing for the people who recover them."
date: 2026-11-29
draft: false
tags: [.NET, Azure, Integration]
---

A student buys a meal plan. We record the charge in Banner and update the student’s card account in Transact. Pretty simple, as long as both systems are up and both updates go through.

Now say Banner records the charge, but Transact is down. The student has paid for a meal plan they can’t use. What do you do if Transact is still down ten minutes from now?

## A queue changes what the web request has to do

We recorded the request and published a message to Azure Service Bus. A background service handled the financial transaction and the card-account update. That let the web request finish without waiting for both external systems. It didn’t make the purchase atomic. It gave us somewhere to handle the work after the student left the page.

That distinction matters in the interface, too. Before submitting, students saw the price and acknowledged the terms. Once work was queued, “we received your request” and “your purchase is complete” were different claims. The system needed to know which claim it could support.

## Retrying and recovering aren’t the same thing

If neither system has changed, a retry can be straightforward. If one has already accepted the operation, the question changes: should you finish the remaining work, undo the first change, or stop and let someone investigate? The queue by itself can’t tell you which is right. You need a record of what happened and a recovery path that reflects the rules of the purchase.

The platform kept a transaction history, used compensating operations for partial failures, and let staff requeue individual requests through the processing pipeline. That last piece mattered: an alert can tell you something broke, but it doesn’t tell you which student’s request needs attention or what’s safe to do next.

## Give support a way to act

After launch, I connected logs to Sumo Logic and added alerts in Microsoft Teams. The administrative tools gave Dining Services a way to review exceptions and reprocess individual transactions. The queue kept the student experience responsive; the history and recovery tools made the system something staff could actually operate.

Before putting a multi-system operation behind a queue, I’d ask three questions: **What do we tell the user when we accept the request? How do we find out which steps happened? What can support safely do when only some of them did?** The answers belong in the design, not in a runbook written after the first failure.

The [meal-plan platform case study]({{< relref "/work/meal-plan-platform" >}}) has more on the architecture and the operations tools. If you’ve built a workflow with similar failure modes, I’d like to hear how you handled recovery. [Email me](mailto:clint@clintdavis.us).

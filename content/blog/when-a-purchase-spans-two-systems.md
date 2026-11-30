---
title: When a purchase spans two systems
description: "How we queued meal-plan purchases at Georgia Tech, and what we did when only half a purchase went through."
date: 2026-11-29
draft: false
tags: [.NET, Azure, Integration]
---

A student buys a meal plan. We record the charge in Banner and update the student’s card account in Transact. Pretty simple, as long as both systems are up and both updates go through.

Now say Banner records the charge, but Transact is down. The student has paid for a meal plan they can’t use. What do you do if Transact is still down ten minutes from now?

## Don’t make the student wait on Banner

On the Georgia Tech meal-plan platform, we saved the request and put a message on Azure Service Bus. A background service picked it up and did the work in Banner and Transact. The student’s browser didn’t have to sit there waiting for either system.

The student still saw the price and agreed to the terms before submitting. After that, there’s a difference between “we got your request” and “your meal plan is ready to use.” Putting the request on a queue gets you to the first one. It doesn’t get you to the second.

## What are you retrying, exactly?

Go back to the student whose charge went through. Retrying the Transact update is one thing. Running the whole purchase again could mean charging the student twice. And if you can’t tell whether Banner recorded the charge, a retry isn’t going to answer that for you.

We kept a history of each transaction so we could see how far it got. Sometimes the right thing to do after a failure is to undo a step that already went through. That’s what I mean by a compensating operation. Other times you need someone to look at the record before deciding what to do. We gave staff a way to put an individual request back on the queue when it made sense to try again.

## What does Dining Services do with the alert?

After launch, I connected our logs to Sumo Logic and set up alerts in Microsoft Teams. That told us when errors were piling up. The admin tools let Dining Services look up the purchase, review what happened, and requeue it if needed. It’s one thing to know Transact is having a bad morning. It’s another to know what to tell the student who’s asking where their meal plan is.

If I were building this again, I’d walk through that case before writing the queue worker. Say Banner got the charge and Transact didn’t get the update. What does the student see, and how does the person helping them figure out what’s safe to do next? If the answer is “call whoever wrote it,” there’s still some work to do.

The [meal-plan platform case study]({{< relref "/work/meal-plan-platform" >}}) has more on how we built the platform and what Dining Services could do with it. If you’ve had to clean up a purchase that went through in one system and not the other, [I’d like to hear how you handled it](mailto:clint@clintdavis.us).

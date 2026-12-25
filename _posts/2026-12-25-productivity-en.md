---
layout: post
title: "A Few Thoughts on Productivity"
lang: en
translation_key: productivity
topic: Productivity
description: "A year of building internal tools got me thinking about what an hour of a colleague’s time is worth."
---

I was wondering what to write for my first post. I figured I’d start with something that’s been on my mind lately.

I’ve spent about a year now helping other people at work be more productive. For the first little while, I was considerably more worried about my career than I was about anyone else’s productivity.

Before I became a developer, I was in awe of the people who built things like MySQL. I’d fire off a query and sit there waiting for the result, and I’d imagine they knew exactly what was going on in there. I wanted to build something like that someday.

When I joined an e-commerce company, I was secretly hoping I’d get to worry about traffic spikes. I ended up spending most of my time building internal tools.

Honestly, I was a little underwhelmed. I’d go ask people on other teams what they needed, come back to my desk and build it. In the early days it was mostly CRUD. I filed it under miscellaneous chores that come with running a consumer service. Was I going to spend the next few years doing CRUD?

I couldn’t very well spend the next few years worrying about it, either. So I decided to find out where I could make the biggest dent if I took the time to fix one thing properly.

## That’s just part of the job

I asked around and got people on a few other teams to spare me some time. When I asked what had been getting in their way lately, I’d usually hear about something that had happened in the past week, or a minor irritation they’d been putting up with for a while. I’d find myself estimating the work in my head as they talked. I know where to fix that. That one should be quick. And so on.

Sometimes we’d talk for quite a while and I’d still have no idea what took up most of their day.

Take the way we collected prices and discounts for a promotion. Sometimes our merchandisers would get the numbers from sellers over KakaoTalk or email and enter them into our admin tool. Other times, sellers would propose a price when they signed up for the promotion, and all the merchandiser had to do was approve it. We did a bit of both.

If I were a merchandiser sitting down with the developer who worked on the admin tool, I’d probably ask for a way to enter prices in bulk. Would it even occur to me to ask for help chasing down prices from individual sellers? That’s my job. This person’s here to fix the admin tool.

And as the developer, I’d have been quite thorough about asking how many prices we’d need to handle in one go. We’d both have done our jobs rather diligently.

The part that gets unwieldy as you add more sellers is everything that happens *before* you enter the prices. There are more people to get in touch with, and more conversations where only one merchandiser knows how far they got with a particular seller. If that person takes a day or two off, it’s hard for a colleague to pick up where they left off.

I thought we’d be better off collecting at least the prices and discounts in one place, on the promotion signup form. Conveniently, we already had that feature. So why on earth were we still asking for prices over chat and email? That was the first thing I needed to find out.

I rarely got to the bottom of things like this in a single interview. I’d go back and ask what had happened with something we’d talked about last time. A few trips back and forth and the pieces would start to fit. There’s still plenty I don’t understand.

The funny thing is, the more I learn about my colleagues’ jobs, the more things I want to build. I’m a little short on excuses for why I found internal tools so dull when I first joined. I barely knew enough about the work to have any ideas of my own.

## What’s an hour worth?

My usual back-of-the-envelope calculation goes something like this. How many people do this, how often, and how many minutes could I save them each time? Get rid of a daily task that takes ten people an hour each and that’s ten hours a day. Even if it takes me a few days to build, we’ll break even pretty quickly.

By that reckoning, an hour of my time is worth exactly as much as an hour of a merchandiser’s. Now suppose the job for that hour is to figure out what to feature in our next promotion.

A merchandiser might find a promising new seller, or come up with a better way to sell a product that didn’t sell as well as expected last time. Give me an hour to pick out products that’ll sell well and I’ll probably be about as far along as I was when I started. Spending an hour of my time to free up just one hour of theirs can be a pretty good deal.

Reading this back, you’d think I routinely factor all of that into my estimates. Most days I get as far as the break-even calculation. I can more or less verify that we saved an hour. Did that hour lead to a great new seller? How much more money did we make as a result? I have no idea. I’ve only recently started thinking along those lines.

I used to have a vague idea that automation meant less manual work. These days I’d love to automate just about everything we can and see what happens when the people I work with get to spend more time on what they do best.

The person sitting next to me can sometimes do in an hour what I’d spend all day puzzling over. I like to think there are a few things I can do for them, too. I reckon we could get surprisingly far that way, buying each other an hour here and there.

* * *

I’ll probably write a fair bit about productivity and automation here. I’ve also been thinking about AI transformation (AX) lately, and what using AI might actually change about the way we work.

What if we had AI read those KakaoTalk messages and fill in the prices for us? Which brings me back to wondering why we need to get prices over KakaoTalk in the first place.

That sort of thing.

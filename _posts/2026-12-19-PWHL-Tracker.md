# PWHL Tracker

I've played hockey since I was a kid, and it's still one of my favourite things in the world. It taught me about passion, grit, and showing up when things get hard, and those are skills I still use every day. But for girls, there was never a sustainable professional career waiting at the end of it.

I've been a supporter since the PWHL started nearly three years ago, and watching it take off still brings a wave of emotions, thinking about what could have been possible for us and seeing what is finally possible for the younger girls coming up now. I wanted to be part of this growing movement in whatever small way I could, even if it's just helping spread the game and make it a little easier to follow.

Because honestly, PWHL games are still pretty easy to miss. More than once, I'd be working on my laptop all evening, finally remember to check the schedule, and realize the game I wanted to watch was already halfway through the third period. I didn't want to keep a scoreboard tab open all night just to know when puck drop was.

That's how [PWHL Tracker](https://chromewebstore.google.com/detail/omffanedmfbajaoaajkmhlicpmgangcl) started. I just wanted a small Chrome extension that would show me this week's games, ping me when one went live, and let me glance at the score without pulling me out of whatever else I was doing.

![PWHL Tracker schedule popup showing live and upcoming games]({{ "/images/pwhl-schedule.png" | relative_url }})

*The schedule popup, with live games at the top and the rest of the week underneath.*

## Building It (With a Lot of Help from an LLM)

I'll be honest right away: I used an LLM to write the code for this. It's not a super technical project, and I wasn't trying to build anything fancy or over-engineered. It's just plain HTML, CSS, and JavaScript, with no React, no backend, and no big setup.

Usually when I build something for this blog, I'm trying to learn a new language or dig into how something works under the hood. This time, I just cared about the end result. I wanted the thing to exist, and having an LLM help me through the Chrome extension pieces meant I could actually finish it and put it on the Chrome Web Store instead of letting it sit as a half-finished idea.

## How It Came Together

Under the hood, it's pretty simple. A small background script checks the PWHL's public scoreboard feed every few minutes when nothing is on, and switches to checking much more often once a game starts. The moment a game goes live, Chrome sends a quick desktop notification so you don't miss puck drop.

![How PWHL Tracker works]({{ "/images/pwhl-flow.png" | relative_url }})

*The timer wakes the background script, which checks each game. A game that just went live triggers one notification and saves its latest score for the card.*

The part I ended up liking the most is the floating score card. Whenever a game is on, a small card sits in the top-right corner of whatever page you're already reading and follows you as you switch tabs. It shows the score, the period, the clock, who scored, and the latest plays. You can drag it out of the way, or leave it slightly faded until you hover over it so it doesn't get annoying while you're working.

![PWHL Tracker floating live score overlay card]({{ "/images/pwhl-overlay-live.png" | relative_url }})

*The live score card sitting in the corner while you browse.*

## Looking for Feedback

This definitely isn't the most complex thing I've ever built, and that's kind of the point. Sometimes it's just nice to make a small tool for something you care about.

I'd love to keep improving it, so if you try it out and have ideas, spot bugs, or think of something that would make it more useful, I'd really appreciate the feedback. If you're already a PWHL fan, or if you've been meaning to start watching, you can grab it on the [Chrome Web Store](https://chromewebstore.google.com/detail/omffanedmfbajaoaajkmhlicpmgangcl).

This page details the broad aims and goals for the Calvera fork. The intention is to make it clear what the fork intends to go towards and the rationale behind it.

## Introduction
Calvera is a fork of the Polaris codebase, created with the intention to allow experimentation with code, concepts, ideas, etc, that wouldn't be feasible on Polaris proper, for reasons ranging from unpopularity, to being large disruptive changes, or perhaps the ideas are just 'out there'. It's essentially a playground for code. The goal is to be able to create a contrast between Polaris and Calvera, in order to inspire discussions on the merit of features that might ordinarily not be possible to implement on Polaris initially.

It should be noted that at this time, Calvera is a tiny hobby fork that's maintained by one person. It has no server, and no playerbase. It is not expected for those things to change any time soon, if at all ever. Those apparent weaknesses actually enable absolute freedom in development direction, and there are no plans right now to give up that freedom.

Thus, **downstream forks are not supported**, as big disruptive changes tend to be even more disruptive to downstream codebases, and one dev can't adequately provide support to other codebases.

At this time, Calvera is also not looking for direct contributions, in order to maintain sovereignty and be able to make sweeping changes that might be unpopular.

Here's a list of high concepts that Calvera intends to be.

## Remove, Don't Improve
SS13 in general tends to accumulate cruft, both in terms of code, and features. It is generally difficult to remove a feature after it makes it into the game, both due to players not wanting to lose the feature ("Improve, Don't Remove" is a cliche by now), and from other devs, particular those who made the features in the first place.

Unfortunately, Polaris seems to have collected a large number of features that are poorly supported, such as being buggy, untested, undocumented, or just incoherent to the whole. As Calvera is a Polaris fork, those features will undergo evaluations, then be fixed or removed. 

The project is fully willing to slash and burn a third of the codebase or even more, while such a move on a codebase with an established server would not be possible.

## Linux Support
BYOND is a Windows only program, however a very small minority of players, including the maintainer for this project, actually use BYOND on a different operating system, generally Linux (and rarely, MacOS), with a program called WINE. How playable the game is generally is codebase-dependant, with some codebases being able to be played on WINE better than others. Generally, whether or not any given SS13 codebase will run okay in WINE is if they support IE8 or not, which is the highest version of Internet Explorer that can feasible be ran in WINE. IE is required to play BYOND, since that's just how BYOND was made.

The issue is that IE8 is fairly old at this point (and it's Internet Explorer, too), meaning that the latest and greatest features in later versions of IE are unavailable to those stuck on IE8.

Circa roughly 2019, Linux support was fairly good. Major servers like /TG/station worked really well and the game was playable. A small number of very specific features but non-critical features didn't work. At the time, TG explicitly supported IE8, generally by providing alternative configurations for older browser versions. Non-TG derived servers such as Baystation, and Polaris, also ran well.

Unfortunately, Linux support seems to be seen as not worth it for an increasing number of servers, as of 2021. At some point, TG appears to have dropped their IE8 support, and thus the game isn't really playable anymore.

Polaris has also began to bleed away its support of Linux over time. VChat, a JavaScript-based chat system that was developed on Polaris's downstream, Virgo, does not work on Linux due to the VueJS library being unable to support IE8. Instead, Linux users (and anyone else who wants to) can disable VChat in their preferences. Polaris's version of TGUI, a UI system, and also provided by Virgo, seems to also run worse under WINE, compared to NanoUI, the UI system that TGUI replaced. At the time of writing, Polaris is in a limbo-state of having both NanoUI and TGUI, with plans to transition to full TGUI, which is a downgrade for some UIs (airlock wires), and nonfunctional for others (security cameras).

There is a threat of Polaris updating to a newer version of TGUI, that will not function in WINE at all, making Polaris another server to no longer be viable to play on Linux. One motivation for Calvera to exist, is to explicitly support Linux, by denying or removing features that would make the game worse for people playing on Linux.

With that goal in mind, VChat and TGUI is slated to be removed.

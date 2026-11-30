title: "The Growing Community of Mixxx-based Projects"
authors: Owen Williams
tags: forks, ai, llm, community, ecosystem
comments: no
date: 2026-11-30 11:19:37

Since 2001, Mixxx has stood as an outstanding digital DJ application that staunchly defends user freedom. From the very beginning, a core part of that freedom has been the ability for anyone to build, modify, and customize Mixxx themselves. This gives everyone complete freedom for personal creativity, unrestricted by corporate roadmaps and completely independent of the upstream project. All this is the very essence of our FOSS project.

In the past year, the widespread availability of LLM-based coding tools has resulted in an explosion of activity and interest around Mixxx DJ Software. With satisfaction in the existing DJ ecosystem at an all-time low, developers are leveraging LLM tools to turn Mixxx into the DJ platform they’ve always wanted. With all this new activity, we wanted to clarify our position on these projects, including the process by which some of their new features could be upstreamed into Mixxx. We also need to address a recurring issue around how these projects market themselves, often by reusing the Mixxx name without permission.

<figure>
<img class="responsive drop-shadow" src="{static}/images/news/mixxx_forks_all.svg" alt="Mixxx forks over time -- A steady increase from the beginning and then a sharp increase in velocity starting in 2025."/><figcaption style="font-size: small; margin-top: -10px; font-weight: normal;">Mixxx fork velocity sharply increased starting in 2025, according to an analysis of data sourced from the Github API.</figcaption>
</figure>

Improvements to Mixxx have traditionally come from developers submitting specific changes to us directly, but this has started changing. Big AI models frequently default to suggesting forking an open source project when a developer wants a specific custom feature, rather than guiding them to contribute upstream. LLMs are trained to get things done in a single user session. They lack social and community awareness and a fork is the quickest path to the goal of fulfilling the user’s prompt.

### Don't Stop The Party

<figure>
<img class="responsive drop-shadow" src="{static}/images/news/party_stop.jpg" alt="An illustration of a wolf DJ recoiling in horror as their laptop bluescreens in a the middle of a set.  The audience is shocked into stillness.  The party is stopped, tragically."/>
</figure>

With so many people newly empowered to make Mixxx their own, a growing number of DJ software projects based on Mixxx have appeared recently implementing many of Mixxx’s long-standing feature requests and using the advantages of free and open source software to innovate without limits. The Mixxx Core Team is excited by this activity and is eager to invite new contributors into our community. But we will not take short cuts; we must maintain a unified and rock-solid ecosystem. For many years our top user priority has been **“Don’t Stop the Party”**. There is nothing worse than a DJ system failing mid-set, and we take threats to the stability of Mixxx extremely seriously.

To support this priority, the process of adopting a change into Mixxx is slow and careful by design:

1. Changes are proposed and discussed by a developer and the Core Team, honing the design and approach.
1. Changes are authored by a developer and submitted to the Mixxx Github.
1. The change is reviewed by one or more developers and at least one Core Team member.
1. The developer makes changes and fixes in response to reviews.
1. The change is often tested by users of our three target operating systems, Windows, macOS, and Linux.
1. After everyone is confident in the change, it is merged to our `main` branch, which is used and tested by our bleeding edge developers and users.
1. We release multiple beta versions of the new version Mixxx, gathering more input and feedback.
1. Any regressions are found, analyzed, and addressed.
1. We publish a "Release Candidate", which we believe to be a version ready for release.
1. We do extensive testing on the Release Candidate, fixing any last issues.
1. We release the new version.

This process might help explain why we often go two years between releases, but it is also the reason why Mixxx is so stable.

### Where We Stand

Our position on these forks is nuanced. We are excited by the new features being developed but we want to make sure they are written well before including them in Mixxx. We have reached out to developers of many of these forks to see if they are interested in going through the standard contribution process. We hope that with thorough review and collaboration, we can extend Mixxx’s capabilities in ways that we are comfortable putting our name on. We are committed only to including code into Mixxx that is thoroughly reviewed and understood by its human developers and proven correct by its testers.

Generating code with AI consumes real power and has a significant environmental footprint. Building in isolation dilutes the very open-source ecosystem that makes Mixxx possible. Instead of spending tokens to maintain a solitary island with close to no user base, we strongly encourage developers to channel that energy back home. Bring those changes upstream. Be part of the Mixxx community and build features that reach real DJs.

### On Names

We have also noticed that many of these projects use the word Mixxx in their name. Most of the projects do explain that they are forks of Mixxx unrelated to the parent project, but others do not. The GPL is very clear on the right of anyone to create derivative works of GPL software. While acknowledging the original authors and Mixxx lineage is required, the GPL does not grant trademark rights for public releases. To ensure users aren't misled about official support or endorsement, publicly distributed derivative projects [must not use 'Mixxx' in their project names](/trademark), or look similar or be pronounced in a similar way. For developers making personal experimental forks that are not redistributed widely, there is no need to rename the project.

We understand that it is inconvenient to change documentation and domain names, and apologize that we have not been more clear on this point sooner. We have a responsibility to ensure that the Mixxx name can always be trusted to refer to projects approved and associated with the Mixxx Core Team. Internally, we are discussing the possibility of licensing our name to projects we believe in. Part of such a branding project would include publishing a full report on what our standards are and our process for working with other organizations.

Mixxx has survived for 25 years on its reputation for openness and stability, and this choice of priority has meant that our releases can be far apart and progress to implement new features can be slow by commercial industry standards. But we are not beholden to any investors who might insist that we ship more quickly. We plan to be around for another 25 years, so we will seek out ways of continuing to develop Mixxx without compromising our values or jeopardizing the quality of the codebase. We would like nothing more than for Mixxx to be an antidote to the woes of the current DJ climate, even if we have to take the long route to get there.

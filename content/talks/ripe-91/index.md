---
title: "What Happens When You Overshare? A Look Into the BGP Maximum-Prefix Feature"
short_title: "RIPE 91"
date: 2025-10-22
event: "RIPE 91 Meeting, Routing Working Group"
location: "Bucharest, Romania"
link: "https://ripe91.ripe.net/programme/meeting-plan/sessions/30/JDHZFZ/"
---

## Talk Overview

A 10-minute lightning talk in the Routing session, on work done at Cisco ThousandEyes with Antonis Chariton. When a BGP peer sends more prefixes than its Maximum-Prefix Limit allows, the router either keeps accepting them or tears the session down. We looked at 6.5 months of RIPE RIS routing data (January to July 2025) together with the limits networks advertise in PeeringDB. On average, exceeding the limit does not significantly raise the risk of an outage, but in some cases a network loses more than 80% of its peers.

I attended RIPE 91 as a RIPE Academic Cooperation Initiative (RACI) fellow. The full study is on the [BGP Maximum-Prefix Limits project page](/projects/bgp-max-prefix/).

{{< img class="teaser-image photo-portrait" src="img/ripe91-talk.jpg" alt="Presenting the BGP Maximum-Prefix lightning talk in the Routing session at RIPE 91, Bucharest" >}}

*Presenting in the Routing session*

{{< img class="teaser-image" src="img/ripe91-fellows.jpg" alt="Group of RIPE 91 attendees holding #RIPEMeeting, I love RIPE and #RIPEFellow signs in front of the meeting backdrop" >}}

*At the RIPE 91 photo wall*

## Resources

- **Event:** [RIPE 91 Meeting Programme](https://ripe91.ripe.net/programme/meeting-plan/sessions/30/JDHZFZ/)
- **Slides:** [PDF](https://pretalx.ripe.net/media/ripe91/submissions/JDHZFZ/resources/slides_UDSaivF.pdf)
- **Video:** [Watch on RIPE NCC](https://ripe91.ripe.net/media/videos/orlando-eduardo-martinez-durive_what-happens-when-you-overshare-a-look-into-the-bgp-maximum-prefix-feature_main_20251022-115547.mp4)
- **Related Research:** [BGP Maximum-Prefix Limits: The Circuit Breaker That Cried Wolf](/projects/bgp-max-prefix/)

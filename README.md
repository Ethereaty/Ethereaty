I’m Qi Zhong, a life sciences undergraduate at Shenzhen University. I’m curious about how cells acquire their identities during development and regeneration. You can [explore both projects in your browser](https://ethereaty.github.io/).

### [Nutus](https://github.com/Ethereaty/Nutus) · What does a position trace miss?

I cultured and filmed freshwater flatworms. A worm could curl and straighten while its center barely moved, so I built Nutus to track its outline and midline alongside its position.

<a href="https://github.com/Ethereaty/Nutus"><img src="assets/bending.gif" width="720" alt="In this synthetic video the blue dot marks the centroid. The curve dips as the body bends."></a>

In this **synthetic example**, the curve drops as the body bends. [Compare frames 84 and 103](https://ethereaty.github.io/#nutus) to see how the posture changes while the two center positions stay less than 0.04 mm apart.

[How the measurement works](https://github.com/Ethereaty/Nutus#what-a-speed-trace-can-miss) · [Animal study and limitations](https://github.com/Ethereaty/Nutus/blob/main/CAPABILITIES.md)

### [Arkhe](https://github.com/Ethereaty/Arkhe) · Why did the tree change?

In marine flatworm taxonomy, I needed to know which DNA sequences went into each tip of a tree. I built Arkhe to keep the source records and analysis settings together.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/contrast-en-dark.svg">
  <img src="assets/contrast-en-light.svg" width="720" alt="Trees from 3,516 and 3,517 sites. Orange branches mark the difference in topology.">
</picture>

[Switch between two trees](https://ethereaty.github.io/#arkhe) built from the same **20 public records**. One version of ClipKIT kept a column of the 28S alignment that another removed. The placement of *Echinoplana* changed, with weak support in both trees.

[Compare the two runs](https://github.com/Ethereaty/Arkhe/blob/main/docs/readme-example/README.md#compare-the-two-runs) · [Trace one tip to four records](https://github.com/Ethereaty/Arkhe/blob/main/docs/readme-example/README.md#trace-the-highlighted-tip)

I developed both tools with AI coding assistance.

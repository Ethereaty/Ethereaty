## Qi Zhong · Shenzhen University

I’m a life sciences undergraduate interested in how cells acquire their identities during development and regeneration. Two questions from my work with flatworms led me to build the tools below. [中文](README.zh-CN.md)

### [Nutus](https://github.com/Ethereaty/Nutus) · What does a position trace miss?

I cultured and filmed freshwater flatworms. A worm could curl and straighten while its center barely moved, so I built Nutus to track its outline and midline alongside its position.

<a href="https://github.com/Ethereaty/Nutus"><img src="assets/bending.gif" width="720" alt="In this synthetic video the blue dot marks the centroid. The curve dips as the body bends."></a>

In this **synthetic example**, watch the curve drop as the body bends. It compares the distance between the ends of the midline with the length along it.

[How the measurement works](https://github.com/Ethereaty/Nutus#what-a-speed-trace-can-miss) · [Animal study and limitations](https://github.com/Ethereaty/Nutus/blob/main/CAPABILITIES.md)

### [Arkhe](https://github.com/Ethereaty/Arkhe) · Why did the tree change?

While working on marine flatworm taxonomy, I built Arkhe to trace each tip of a tree back to the DNA records behind it. Keeping track of software versions also helped explain a difference between two trees.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/contrast-en-dark.svg">
  <img src="assets/contrast-en-light.svg" width="720" alt="Trees from 3,516 and 3,517 sites. Orange branches mark the difference in topology.">
</picture>

With the same **20 public sequences**, one version of ClipKIT kept a column in the 28S alignment that another version removed. One branch changed, with weak support in both trees. The comparison leaves the placement of *Echinoplana* unresolved.

[Compare the two runs](https://github.com/Ethereaty/Arkhe/blob/main/docs/readme-example/README.md#compare-the-two-runs) · [Trace one tip to four records](https://github.com/Ethereaty/Arkhe/blob/main/docs/readme-example/README.md#trace-the-highlighted-tip)

I developed both tools with AI coding assistance.

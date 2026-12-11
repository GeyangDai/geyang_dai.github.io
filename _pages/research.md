---
layout: page
permalink: /research/
title: Research
description: Index theory, loop-space geometry, and mathematical physics
nav: false
nav_order: 1
---

<div class="gd-research">
  <section class="gd-research-hero" aria-label="Research overview">
    <p class="gd-research-label">Index theory · Geometry · Quantum field theory</p>
    <p class="gd-research-lead">I study how index-theoretic invariants arise from the geometry of loop spaces and from quantization in field theory.</p>
    <div class="gd-research-path" role="group" aria-label="Geometric settings: a manifold, its free loop space, and its double loop space">
      <span><strong>X</strong><small>Manifold</small></span>
      <span class="gd-research-arrow" aria-hidden="true">→</span>
      <span><strong>LX</strong><small>Free loop space</small></span>
      <span class="gd-research-arrow" aria-hidden="true">→</span>
      <span><strong>L<sup>2</sup>X</strong><small>Double loop space</small></span>
    </div>
  </section>

  <nav class="gd-research-jumps" aria-label="Research topics">
    <a href="#elliptic-index">Elliptic index theory</a>
    <a href="#chern-simons">Chern–Simons quantization</a>
    <a href="#chiral-spinors">Chiral geometry</a>
  </nav>

  <section class="gd-research-topic" id="elliptic-index">
    <p class="gd-research-label">01 / Preprint</p>
    <h2>Elliptic index theory on loop spaces</h2>
    <p>With Fei Han, I construct an elliptic Chern character on the free loop space and an elliptic Bismut–Chern refinement on the double loop space. The construction starts from a connection on a principal bundle and a positive-energy representation of its loop group.</p>
    <p>Our elliptic Atiyah–Witten formula relates double-loop holonomy to Pfaffian sections. For <i>G</i> = Spin(2<i>n</i>), holonomies associated with four virtual level-one representations match, on the gauged polystable locus, the Pfaffian sections for the four spin structures on an elliptic curve.</p>
    <a href="https://arxiv.org/abs/2601.18126">Elliptic Chern Characters and Elliptic Atiyah–Witten Formula <span aria-hidden="true">↗</span></a>
  </section>

  <section class="gd-research-topic" id="chern-simons">
    <p class="gd-research-label">02 / Preprint</p>
    <h2>Geometric quantization of Chern–Simons theory</h2>
    <p>With Ruiming Liang and Yang Zhang, I prove a genus-one quantization-commutes-with-reduction theorem for Chern–Simons gauge theory. For the groups covered by the theorem, restriction identifies gauge-invariant holomorphic sections of the Chern–Simons line with genus-one conformal blocks.</p>
    <a href="https://arxiv.org/abs/2601.09666">Quantization Commutes with Reduction of Chern–Simons Gauge Theory <span aria-hidden="true">↗</span></a>
  </section>

  <aside class="gd-research-bridge" aria-label="Connection between the preprints">
    <p class="gd-research-label">What connects the two papers</p>
    <strong>The Chern–Simons prequantum line</strong>
    <div class="gd-research-branches">
      <span><b>Quantization</b><br>Gauge reduction and genus-one conformal blocks</span>
      <span><b>Index theory</b><br>Comparison of Pfaffian sections and elliptic holonomy</span>
    </div>
  </aside>

  <section class="gd-research-topic" id="chiral-spinors">
    <p class="gd-research-label">03 / Work in progress</p>
    <h2>Chiral differential operators and loop-space spinors</h2>
    <p>I am comparing Gelfand–Kazhdan descent with explicit coordinate constructions of chiral differential operators. A concrete question is how the closed two-form data in descent appears in the local transition maps.</p>
    <p>I am also investigating chiral models for spinors on loop space. The next step is to identify a candidate Dirac–Ramond operator and determine what its square measures. The Witten genus and the Stolz conjecture motivate this direction.</p>
    <a href="https://www.bimsa.cn/zh-CN/talk/61228.html">Related talk: Index Theory and the Witten Genus <span aria-hidden="true">↗</span></a>
  </section>

  <section class="gd-research-topic gd-research-formulas" aria-labelledby="localization-motif">
    <h2 id="localization-motif">A localization motif</h2>
    <p>The sine and theta products capture a feature of the loop-space analogy: trigonometric mode factors are replaced by elliptic ones. The second identity uses \(q=e^{2\pi i\tau}\) and the theta convention of <a href="https://arxiv.org/html/2601.18126v1#S1.E22">equation (1.22)</a> in the preprint with Fei Han.</p>
    <div class="gd-research-equation">
      \[
      \frac{\sin(\pi z)}{\pi z}
      = \prod_{n=1}^{\infty}\left(1-\frac{z^2}{n^2}\right).
      \]
    </div>
    <div class="gd-research-equation">
      \[
      q^{-1/12}\frac{\theta_{11}(z,\tau)}{\eta(\tau)}
      = \left(e^{\pi iz}-e^{-\pi iz}\right)\prod_{m=1}^{\infty}
      \left(1-q^m e^{2\pi iz}\right)\left(1-q^m e^{-2\pi iz}\right).
      \]
    </div>
    <a href="{{ '/talks/' | relative_url }}">See related talks →</a>
  </section>
</div>

<style>
.gd-research {
  --gd-accent: #16786e;
  --gd-rule: color-mix(in srgb, currentColor 20%, transparent);
  --gd-soft: color-mix(in srgb, #1a927f 9%, transparent);
  margin-bottom: 2rem;
}
html[data-theme="dark"] .gd-research { --gd-accent: #86d3c1; }
.gd-research-hero {
  padding: clamp(1.1rem, 4vw, 2rem);
  border: 1px solid var(--gd-rule);
  border-radius: .8rem;
  background: var(--gd-soft);
}
.gd-research .gd-research-label {
  margin: 0 0 .45rem;
  color: var(--gd-accent);
  font-size: .77rem;
  font-weight: 700;
  letter-spacing: .075em;
  text-transform: uppercase;
}
.gd-research .gd-research-lead {
  max-width: 52ch;
  margin: 0 0 1.1rem;
  font-size: clamp(1.22rem, 3vw, 1.7rem);
  font-weight: 600;
  line-height: 1.32;
}
.gd-research-path {
  display: grid;
  grid-template-columns: minmax(0,1fr) auto minmax(0,1fr) auto minmax(0,1fr);
  gap: clamp(.18rem, 1.75vw, 1rem);
  align-items: center;
  max-width: 34rem;
}
.gd-research-path > span:not(.gd-research-arrow) {
  min-width: 0;
  min-height: 4rem;
  padding: .45rem .2rem;
  border: 1px solid var(--gd-rule);
  border-radius: .45rem;
  text-align: center;
}
.gd-research-path strong { display: block; font-family: Georgia, serif; font-size: 1.45rem; line-height: 1.4; }
.gd-research-path small { display: block; line-height: 1.3; }
.gd-research-arrow { color: var(--gd-accent); }
.gd-research-jumps { display: flex; flex-wrap: wrap; gap: .42rem .65rem; margin: 1rem 0 1.4rem; }
.gd-research-jumps a {
  border: 1px solid var(--gd-rule);
  border-radius: 999px;
  padding: .28rem .78rem;
  font-size: .88rem;
}
.gd-research a { color: inherit; text-decoration: underline; text-underline-offset: .22em; }
.gd-research a:focus-visible { outline: 2px solid var(--gd-accent); outline-offset: .2rem; }
.gd-research-topic {
  border-top: 1px solid var(--gd-rule);
  padding: 1.15rem 0;
  scroll-margin-top: 5rem;
}
.gd-research-topic h2 { margin: .1rem 0 .55rem; font-size: clamp(1.25rem, 3.4vw, 1.7rem); }
.gd-research-topic p { margin: 0 0 .62rem; max-width: 76ch; }
.gd-research-bridge { margin: .2rem 0 1.25rem; padding: 1rem; border: 1px solid var(--gd-rule); border-radius: .65rem; background: var(--gd-soft); }
.gd-research-branches { display: grid; grid-template-columns: repeat(2, minmax(0,1fr)); gap: .55rem; margin-top: .55rem; }
.gd-research-branches span { padding-left: .65rem; border-left: 2px solid var(--gd-accent); line-height: 1.45; }
.gd-research-equation { max-width: 100%; overflow-x: auto; }
@media (max-width: 420px) {
  .gd-research-path small { font-size: .72rem; }
  .gd-research-jumps { gap: .45rem; }
}
</style>

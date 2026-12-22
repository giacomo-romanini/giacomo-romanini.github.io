---
layout: archive
permalink: /
title: ""
excerpt: "About me"
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

<style>
@import url("https://fonts.googleapis.com/css2?family=Source+Sans+3:wght@400;500;600;700&family=Source+Serif+4:opsz,wght@8..60,500;8..60,600;8..60,700&display=swap");

:root{
  --teal:#0f766e;
  --teal-dark:#0b5f59;
  --ink:#1f2937;
  --muted:#6b7280;
  --light-muted:#8b95a5;
  --border:#e5e7eb;
  --soft-border:#f0f1f3;
  --card-bg:#ffffff;

  --font-sans:"Source Sans 3", -apple-system, BlinkMacSystemFont,
              "Segoe UI", Arial, sans-serif;

  --font-serif:"Source Serif 4", Georgia, "Times New Roman", serif;
}

/* Main page typography */
.page__content{
  color:var(--ink);
  font-family:var(--font-sans);
  font-size:1.02rem;
  line-height:1.65;
}

/* Introductory text */
.page-intro{
  max-width:780px;
  margin:0 0 .75rem;
  color:var(--ink);
  font-size:1.08rem;
  line-height:1.65;
}

.page-intro:first-of-type{
  font-size:1.18rem;
  font-weight:500;
}

.page-intro:last-of-type{
  margin-top:1rem;
  margin-bottom:0;
}

/* Section layout */
.content-section{
  margin:0;
}

hr.section{
  margin:2.7rem 0 2.2rem;
  border:0;
  border-top:1px solid var(--border);
}

.section-title{
  margin:0 0 1.5rem;
  color:var(--ink);
  font-family:var(--font-serif);
  font-size:1.55rem;
  font-weight:600;
  line-height:1.25;
  letter-spacing:-.015em;
  text-align:center;
}

/* Lists */
.list-papers{
  margin:0;
  padding-left:1.3rem;
}

.list-papers > li{
  margin:0;
  padding:0 0 1.55rem .25rem;
  line-height:1.55;
}

.list-papers > li:not(:last-child){
  margin-bottom:1.55rem;
  border-bottom:1px solid var(--soft-border);
}

.list-papers > li:last-child{
  padding-bottom:0;
}

/* Paper titles */
.paper-title{
  color:var(--ink);
  font-family:var(--font-serif);
  font-size:1.08rem;
  font-style:normal;
  font-weight:600;
  line-height:1.4;
}

/* Paper status */
.paper-status{
  margin-left:.25rem;
  color:var(--muted);
  font-family:var(--font-sans);
  font-size:.94rem;
  font-style:italic;
  font-weight:400;
}

/* Authors, journals, conferences and other metadata */
.paper-meta{
  color:var(--muted);
  font-family:var(--font-sans);
  font-size:.96rem;
  line-height:1.55;
}

.paper-meta strong{
  color:#4b5563;
  font-weight:600;
}

/* Links */
a.paper-link{
  color:var(--teal);
  text-decoration-line:underline;
  text-decoration-thickness:1px;
  text-decoration-color:rgba(15,118,110,.45);
  text-underline-offset:3px;
  transition:
    color .15s ease,
    text-decoration-color .15s ease;
}

a.paper-link:hover{
  color:var(--teal-dark);
  text-decoration-color:var(--teal-dark);
}


/* Paper recognition, news and media coverage */
.paper-highlights{
  margin-top:.5rem;
  color:var(--ink);
  font-family:var(--font-sans);
  font-size:.94rem;
  line-height:1.55;
}

.paper-highlights > div + div{
  margin-top:.2rem;
}

.paper-highlights strong{
  color:#4b5563;
  font-weight:600;
}

/* Collapsible abstracts and figures (native HTML; no JavaScript needed) */
.paper-disclosure{
  margin:.55rem 0 0;
  font-family:var(--font-sans);
  font-size:.94rem;
}

.page__content .paper-disclosure > summary{
  display:inline-flex;
  align-items:center;
  gap:.45rem;
  padding:.2rem .65rem;
  border:1px solid var(--border);
  border-radius:5px;
  background:var(--card-bg);
  color:var(--teal);
  font-weight:600;
  line-height:1.5;
  cursor:pointer;
  list-style:none;
  transition:background .15s ease, border-color .15s ease;
}

/* Hide the browser's default triangle; use a + / − indicator instead. */
.paper-disclosure > summary::-webkit-details-marker{
  display:none;
}

.paper-disclosure > summary::marker{
  content:"";
}

.paper-disclosure > summary::after{
  content:"+";
  font-size:1.1em;
  font-weight:600;
  line-height:1;
}

.paper-disclosure[open] > summary::after{
  content:"−";
}

.page__content .paper-disclosure > summary:hover{
  background:#f0fdfa;
  border-color:var(--teal);
}

.paper-disclosure > summary:focus-visible{
  outline:2px solid var(--teal);
  outline-offset:3px;
}

.paper-disclosure-content{
  margin-top:.65rem;
  padding:.75rem 1rem;
  border-left:2px solid var(--teal);
  background:#f8fafc;
  color:var(--ink);
  font-size:.94rem;
  line-height:1.65;
}

.page__content .paper-disclosure-content p{
  margin:0;
  font-size:inherit;
}

.page__content .paper-disclosure-content p + p{
  margin-top:.6rem;
}

.paper-figure{
  display:block;
  margin:0;
}

.paper-figure img{
  display:block;
  width:100%;
  max-width:700px;
  height:auto;
  margin:0 auto;
  border-radius:4px;
}

.paper-figure figcaption{
  display:block;
  margin:.55rem 0 0;
  color:var(--muted);
  font-size:.85rem;
  line-height:1.45;
  text-align:left;
}

/* Presentation history */
.presented{
  display:block;
  margin-top:.5rem;
  color:var(--light-muted);
  font-family:var(--font-sans);
  font-size:.84rem;
  font-weight:400;
  line-height:1.5;
}

/* Optional badge style */
small.badge{
  display:inline-block;
  padding:.15rem .55rem;
  border:1px solid #a5f3fc;
  border-radius:999px;
  background:#ecfeff;
  color:#0e7490;
  font-family:var(--font-sans);
  font-size:.76rem;
  font-weight:600;
}

/* Optional grid and cards */
.grid{
  display:grid;
  grid-template-columns:repeat(auto-fit, minmax(320px, 1fr));
  gap:1.25rem;
}

.card{
  padding:1.25rem 1.4rem;
  border:1px solid var(--border);
  border-radius:14px;
  background:var(--card-bg);
}

/* Mobile */
@media (max-width:600px){
  .page__content{
    font-size:1rem;
  }

  .page-intro{
    font-size:1.03rem;
  }

  .page-intro:first-of-type{
    font-size:1.1rem;
  }

  hr.section{
    margin:2.2rem 0 1.8rem;
  }

  .section-title{
    margin-bottom:1.25rem;
    font-size:1.4rem;
  }

  .list-papers{
    padding-left:1.1rem;
  }

  .list-papers > li{
    padding-bottom:1.25rem;
  }

  .list-papers > li:not(:last-child){
    margin-bottom:1.25rem;
  }

  .paper-title{
    font-size:1.04rem;
  }
}
</style>

<div class="page-intro">
  I am a Senior Economist at Banca d'Italia.
</div>

<div class="page-intro">
  My research interests are in International Finance, International Trade, and Networks.
</div>

<p class="page-intro">
  Here's my
  <a
    class="paper-link"
    href="https://giacomo-romanini.github.io/files/CV_Romanini.pdf"
    target="_blank"
    rel="noopener"
  >Curriculum Vitae</a>.
</p>

<hr class="section">



<section class="content-section">
  <h2 class="section-title">Working Papers</h2>

  <ul class="list-papers">

    <li>
      <span class="paper-title">
        <a
          class="paper-link"
          href="https://carolemarullaz.github.io/research/"
          target="_blank"
          rel="noopener"
        >Make or Buy? Allocative Energy Efficiency in Production Networks</a>
      </span>

      <span class="paper-status">(Carole's Job Market Paper)</span>

      <br>

      <span class="paper-meta">with Carole Marullaz</span>

      <div class="paper-highlights">
        <div>
          <strong>Awards &amp; news:</strong>
          Special Mention —
          <a
            class="paper-link"
            href="https://www.unicreditfoundation.org/en/news-and-media/13th-ed-2026-economic-job-market-best-paper-award-the-winners"
            target="_blank"
            rel="noopener"
          >2026 Economics Job Market Best Paper Award</a>,
          EEA and UniCredit Foundation (awarded to Carole).
        </div>
        <div>
          <strong>Media coverage:</strong>
          <a
            class="paper-link"
            href="https://e-axes.org/research/make-or-buy-carbon-pricing-and-producer-selection-in-production-networks/"
            target="_blank"
            rel="noopener"
          >E-axes Forum</a>
        </div>
      </div>

      <!-- Replace this paraphrased abstract with your preferred manuscript version if desired. -->
      <details class="paper-disclosure">
        <summary>Abstract</summary>
        <div class="paper-disclosure-content">
          <p>
     Firms differ vastly in the energy they need to produce the same input, so the aggregate energy used in a supply chain depends on which producer is selected at each step. We show that, when energy prices do not reflect the social cost of emissions, they distort this selection, generating a new extensive margin of energy-use misallocation across producers. Quantifying this margin requires accounting for in-house production, since the actual producer of an input may be the buyer itself and a firm’s observed energy intensity reflects both its energy efficiency and the energy requirements of the inputs it makes itself. We embed a model of make-or-buy decisions in a sequential production network calibrated to Italian firm-to-firm transaction data and develop a method to infer each firm’s unobserved in-house input set from observed transactions. 
          </p>
          <p>
Comparing actual to potential producers, we document widespread energy efficiency gaps: for most inputs, a more energy-efficient producer is available. Many of these gaps are justified by differences in relationship-specific gains from outsourcing, but correcting those that are not cuts the energy needed per unit of output by 12%, a fifth of the reduction achieved by optimal carbon pricing, and accounts for around a tenth of its welfare gains. Switching between making and buying inputs delivers more than half of these savings. 
          </p>
        </div>
      </details>

      <!--
        OPTIONAL FIGURE: copy this block to any paper and remove the surrounding
        comment once the figure has been uploaded to your website's files folder.
        Replace the filename, alternative text and caption.

      <details class="paper-disclosure">
        <summary>Figure</summary>
        <div class="paper-disclosure-content">
          <figure class="paper-figure">
            <img src="{{ '/files/your-figure.png' | relative_url }}"
                 alt="Describe what the figure shows"
                 loading="lazy"
                 decoding="async">
            <figcaption>Figure caption.</figcaption>
          </figure>
        </div>
      </details>
      -->

      <span class="presented">
        Presented by Carole at the University of Zurich, Yale University,
        Sciences Po, the SAEE Student Workshop, the Swiss Macro Workshop,
        the UZH Environmental Policy for the Green Transition Workshop,
        the 2025 CEPR Paris Symposium, the 2026 STEG Annual Conference,
        the PSE-CEPR Policy Forum, the FNRS Namur Summer School,
        the 2026 Workshop on International Economic Networks (WIEN),
        the CEPR Climate Change and the Environment Symposium,
        the Banca d'Italia/CEPR/EIEF/World Bank Conference on Firm Dynamics,
        Investment and Aggregate Growth and the Applied Young Economists' Webinar
      </span>
    </li>


    <li>
      <span class="paper-title">
        <a
          class="paper-link"
          href="https://fabrizioleone.github.io/files/CELPR.pdf"
          target="_blank"
          rel="noopener"
        >The Impact of Trade Wars on Firms in Third Countries</a>
      </span>

      <span class="paper-status">(submitted)</span>

      <br>

      <span class="paper-meta">
        with Francesco Paolo Conteduca, Marco Errico, Fabrizio Leone,
        Ludovic Panon
      </span>

      <div class="paper-highlights">
        <div>
          <strong>Media coverage:</strong>
          <a
            class="paper-link"
            href="https://cepr.org/voxeu/columns/impact-trade-wars-firms-third-countries"
            target="_blank"
            rel="noopener"
          >VoxEU</a>
        </div>
      </div>


            <details class="paper-disclosure">
        <summary>Abstract</summary>
        <div class="paper-disclosure-content">
          <p>
Bilateral trade shocks affect firms in third countries by redirecting demand and
reallocating competition across markets, creating winners and losers. We propose
a tractable trade model with heterogeneous firms to decompose firm–level export
responses as a function of destination–specific changes in demand, own–price and
cross–price elasticities, and external economies of scale. Using the 2018–2019 US–China
trade war as a source of exogenous variation and data on the universe of Italian firms,
we show how bilateral trade shocks occurring elsewhere identify these primitives for
third countries. On average, the US–China trade war created a 2.5% export gain, albeit
with substantial heterogeneity across firms. The external economies of scale channel
accounts for two–thirds of changes in export performance.
          </p>
        </div>
      </details>

      
    </li>

    <li>
      <span class="paper-title">
        <a
        class="paper-link"
        href="https://www.bancaditalia.it/pubblicazioni/temi-discussione/2026/2026-1549/en_tema_1549.pdf"
        target="_blank"
        rel="noopener"
        >Beyond Firm Size: Network Position and Shock Transmission in
        Firm-to-Firm Production Networks across Five Economies</a>
      </span>

      <br>

      <span class="paper-meta">
        with G. Magerman, A. Palazzolo, E. Dhyne, A. Borsos, D. Kulikov,
        A. Linarello, A. Paulus, and M. Saldias
      </span>
    </li>


   <li>
      <span class="paper-title">Global Financial Chains</span>
      <span class="paper-status">(new draft coming soon)</span>

      <br>

      <span class="paper-meta">
        with Raoul Minetti and Oren Ziv
      </span>

      <span class="presented">
        Presented at the 2024 Bank of Italy–EIEF Financial Intermediation
        Workshop; NBER Summer Institute 2024; Luiss Business School; the 2024
        ECB–Federal Reserve Board–Federal Reserve Bank of New York Global
        Research Forum on International Macroeconomics and Finance; the EEA
        2025 Congress; and CEPR–IMF 2025.
      </span>
    </li>

  </ul>
</section>

<hr class="section">


<section class="content-section">
  <h2 class="section-title">Publications</h2>

  <ul class="list-papers">
    <li>
      <span class="paper-title">
        <a
          class="paper-link"
          href="https://onlinelibrary.wiley.com/doi/10.1111/twec.70131"
          target="_blank"
          rel="noopener"
        >Fragmentation and the Future of GVCs</a>
      </span>

      <span class="paper-meta">
        (2026) <strong>The World Economy</strong>
      </span>

      <br>

      <span class="paper-meta">
        Also published as a chapter in the CEPR book
      </span>

      <a
        class="paper-link"
        href="https://cepr.org/publications/books-and-reports/state-globalisation"
        target="_blank"
        rel="noopener"
      >The State of Globalisation</a>

      <span class="paper-meta">(2025).</span>

      <br>

      <span class="paper-meta">
        with Francesco Paolo Conteduca, Michele Mancini, Simona Giglioli,
        Alessandro Borin, Maria Grazia Attinasi, Lukas Boeckelmann, and
        Baptiste Meunier
      </span>
    </li>

    <li>
      <span class="paper-title">
        <a
          class="paper-link"
          href="https://www.sciencedirect.com/science/article/abs/pii/S002219962500011X"
          target="_blank"
          rel="noopener"
        >Banking Complexity in the Global Economy</a>
      </span>

      <span class="paper-meta">
        (2025) <strong>Journal of International Economics</strong>
      </span>

      <br>

      <span class="paper-meta">
        Also circulated as
      </span>

      <a
        class="paper-link"
        href="https://www.bancaditalia.it/pubblicazioni/temi-discussione/2025/2025-1485/index.html?com.dotmarketing.htmlpage.language=1"
        target="_blank"
        rel="noopener"
      >The Network Gravity of Global Banking</a>.

      <br>

      <span class="paper-meta">
        with Raoul Minetti and Oren Ziv
      </span>
    </li>

    <li>
      <span class="paper-title">
        <a
          class="paper-link"
          href="https://www.sciencedirect.com/science/article/abs/pii/S0304393220300015"
          target="_blank"
          rel="noopener"
        >Recessions and Recoveries: Multinational Banks in the Business Cycle</a>
      </span>

      <span class="paper-meta">
        (2021) <strong>Journal of Monetary Economics</strong>
      </span>

      <br>

      <span class="paper-meta">
        with Qingqing Cao, Raoul Minetti, and Maria Pia Olivero
      </span>
    </li>
  </ul>
</section>

<hr class="section">

<section class="content-section">
  <h2 class="section-title">Work in Progress</h2>

  <ul class="list-papers">

    <li>
      <span class="paper-title">
        Bank Portfolios and Trade Exposure
      </span>

      <br>

      <span class="paper-meta">
        with Fabio Massimo Piersanti
      </span>
    </li>

    <li>
      <span class="paper-title">
  How firms finance dominant-currency trade
      </span>

      <br>

      <span class="paper-meta">
        with Valerio Della Corte and Stefano Federico
      </span>
    </li>
    
        <li>
      <span class="paper-title">
        Energy efficiency within firm boundaries
      </span>

      <br>

      <span class="paper-meta">
        with Carole Marullaz 
      </span>
    </li>

    
  </ul>
</section>

<hr class="section">

<section class="content-section">
  <h2 class="section-title">Discussions</h2>

  <ul class="list-papers">
    <li>
      <span class="paper-title">
        Trade, Multinationals and Corporate Taxation
      </span>

      <span class="paper-meta">
        by Dubus, Ferrari, and Parenti.
      </span>

      <div class="paper-meta">
        2025 Bank of Italy, ECB, and World Bank workshop on “Trade, Value
        Chains and Financial Linkages in the Global Economy.”
      </div>
    </li>

    <li>
      <span class="paper-title">
        Beyond Bilateral Flows: Indirect Connections and Exchange Rates
      </span>

      <span class="paper-meta">
        by Bahaj, Della Corte, Massacci, and Seyde.
      </span>

      <div class="paper-meta">
        2025 BIS, Bank of England, ECB, and IMF Spillover Conference.
      </div>
    </li>

    <li>
      <span class="paper-title">
        Trade Intermediation and Resilience in Global Sourcing
      </span>

      <span class="paper-meta">
        by Perelló.
      </span>

      <div class="paper-meta">
        2024 Bank of Italy, ECB, and World Bank workshop on “Trade, Value
        Chains and Financial Linkages in the Global Economy.”
      </div>
    </li>

    <li>
      <span class="paper-title">
        The Ripple Effect: Supply Chain Reconfigurations and Cross-Border
        Credit Dynamics
      </span>

      <span class="paper-meta">
        by Correa, Fabiani, Ossandon, and Sarmiento.
      </span>

      <div class="paper-meta">
        2024 10th Annual Banking Research Network Workshop.
      </div>
    </li>

    <li>
      <span class="paper-title">
        A Sufficient Statistics Approach for Endogenous Production Networks:
        Theory and Evidence from Ukraine’s War
      </span>

      <span class="paper-meta">
        by Korovkin, Makarin, and Miyauchi.
      </span>

      <div class="paper-meta">
        2023 Bank of Italy, ECB, and World Bank workshop on “Trade, Value
        Chains and Financial Linkages in the Global Economy.”
      </div>
    </li>
  </ul>
</section>

<hr class="section">

<section class="content-section">
  <h2 class="section-title">Policy Work</h2>

  <ul class="list-papers">
    <li>
      <span class="paper-title">
        The Effects of US Tariffs on Italian Firms: An Ex-Ante Micro-Level
        Perspective (2025)
      </span>

      <a
        class="paper-link"
        href="https://www.bancaditalia.it/pubblicazioni/qef/2025-0994/index.html?com.dotmarketing.htmlpage.language=1"
        target="_blank"
        rel="noopener"
      >[paper]</a>

      <br>

      <span class="paper-meta">
        with Stefano Federico and Fadi Hassan.
      </span>
    </li>
  </ul>
</section>


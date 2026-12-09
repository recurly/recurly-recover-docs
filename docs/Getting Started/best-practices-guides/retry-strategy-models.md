---
title: Retry strategy models
excerpt: >-
  Compare Recurly Recover's default and aggressive retry strategies, including
  the recovery, risk, and account-health trade-offs of each.
deprecated: false
hidden: false
link:
  new_tab: false
metadata:
  robots: index
---
<div class="rp-page">
  <div class="rp-overview">Recurly Recover offers four retry strategies: a default, network-informed model built for sustainable recovery, and three other opt-in models: fast standard model, cost-effective model and a maximum recovery model, that trades long-term account health for short-term revenue. Here's how each one works and when to use it.</div>
  <div class="rp-plan"><i class="fa-solid fa-key" aria-hidden="true"></i> Available on all Recurly plans</div>
  <div class="rp-toc">
    <a class="rp-toc-pill" href="#overview"><span class="rp-toc-num">1</span>Overview</a>
    <a class="rp-toc-pill" href="#default-retry-strategy-recommended"><span class="rp-toc-num">2</span>Default retry strategy</a>
    <a class="rp-toc-pill" href="#aggressive-retry-strategy-opt-in"><span class="rp-toc-num">3</span>Fast standard strategy</a>
<a class="rp-toc-pill" href="#aggressive-retry-strategy-opt-in"><span class="rp-toc-num">4</span>Cost-effective strategy</a>
<a class="rp-toc-pill" href="#aggressive-retry-strategy-opt-in"><span class="rp-toc-num">5</span>Maximum recovery strategy</a>
  </div>
</div>

# Overview

By default, Recurly's retry logic takes its cues from the card networks themselves. We distinguish hard declines (never retried) from soft declines (retry-eligible) to decide whether and when a retry is likely to succeed. This protects your account health with card networks and acquirers, lowering the risk of retry-limit penalties or fraud-pattern flags.

The default strategy is built for sustainable, long-term recovery. The more aggressive strategy is for merchants who prioritize recovery over long-term account health. It can recover more revenue in the short term, but it shifts risk to you, including potential network penalties and degraded approval rates over time.

<div class="rp-callout rp-callout-note">
  <div><strong><i class="fa-solid fa-circle-info" aria-hidden="true"></i> Note</strong>Both the default and maximum recovery strategies produce identical results on short dunning windows of under 20 days. Whichever you choose, we recommend a dunning window of 27 days or longer to give each invoice the best chance of recovery.</div>
</div>

# Default retry strategy (recommended)

Recurly's default retry strategy is gateway- and network-informed, and it uses Recurly's Intelligent Retries machine learning algorithm to time each attempt.

### Pros

<ul class="rp-list">
  <li>Recovers around 98% of the invoices the aggressive model could collect</li>
  <li>Lowers the risk of retry-limit violations and network penalties — Visa and Mastercard both run excessive-retry programs that can trigger fines or account review</li>
  <li>Targets retries using network signals (merchant advice codes, network codes, and decline codes) alongside hard and soft decline classifications, so attempts concentrate where they're likely to succeed</li>
  <li>Preserves a healthier decline-to-approval ratio with acquirers over time</li>
  <li>Reduces the appearance of testing or fraud-like behavior to card issuers</li>
</ul>

### Cons

<ul class="rp-list">
  <li>May delay recovery to standard timelines for merchants who value speed over long-term success</li>
  <li>Slightly lower overall recovery rate</li>
</ul>

# Fast standard strategy (opt-in)

For merchants who want to recover faster without changing your risk profile. Fast standard applies the same intelligent, network-informed retries as the default, concentrated into the first days of the dunning window, so it tends to recover the same total, sooner.

### How it works

Same recovery engine as the default strategy: Intelligent Retries timing and network-informed targeting are unchanged.<br />Front loading for the first 5 days: at least 5 attempts are concentrated in the first 5 days of the dunning window instead of being spread across the window. Retries are intelligently timed  during and after the front-load window. The dunning window, retry ceiling, and all network-limit safeguards are identical to the default.

### Pros

<ul class="rp-list">
  <li>Recovers the same total revenue as the default, sooner: attempts are concentrated early in the window, where recovery likelihood is highest
</li>
  <li>Keeps every account-health protection of the default strategy: no additional network-limit exposure and no change to decline-code targeting
</li>
  <li>Well suited to merchants who need recoveries sooner, such as those with high costs for subscribers in dunning, like streaming providers still paying bandwidth for customers who haven't paid
</li>
  
</ul>

### Cons

<ul class="rp-list">
  <li>Front-loading incurs slightly more gateway and transaction fees since stacking attempts earlier in the window may lead to more overall attempts on average</li>
  <li>Attempts clustered into the first days mean more declines in a shorter span, which can mean more issuer alerts to customers in that period. (flag: inferred, confirm before shipping)</li>
</ul>

# Cost-effective strategy (opt-in)

For merchants focused on lowering retry costs. Cost-effective applies the default strategy and adds two cost-saving thresholds that skip the retries least likely to succeed.

### How it works

Standard strategy with low-success BIN cap on retries and the invoice-size threshold cap.<br />Low-success BIN cap: on card BINs where historical retry success is low, retries are capped. BIN performance is tracked dynamically by Recurly’s intelligence and signals across our network.

Invoice-size threshold: retry attempts are capped by invoice amount. Invoices under $10 receive a maximum of 3 retries; invoices of $10 up to $15 receive a maximum of 5 retries; invoices above $15 receive standard retry limit. These thresholds and caps are currently fixed; there is no merchant configuration right now but this may be available in the future. The $10 and $15 thresholds apply to your invoice's USD-equivalent value; invoices in other currencies are converted to USD at the exchange rate provided by Recurly before the threshold is applied.

Retry counts are not otherwise reduced. Everything the default would retry, cost-effective still retries; it only skips or caps the attempts least likely to succeed.

### Pros

<ul class="rp-list">
  <li>RReduces gateway and transaction fees by eliminating retries that are statistically unlikely to succeed, directly lowering the cost of recovery
</li>
  <li>Keeps the default strategy’s recovery behavior for invoices and BINs where retries perform well
</li>
  <li>Concentrates retry spend where the probability of recovery is highest, improving the cost per recovered invoice and supporting healthier approval ratios with acquirers over time
</li>
</ul>

### Cons

<ul class="rp-list">
  <li>Overall recovery rates will be slightly lower than with the default strategy</li>
</ul>

# Maximum recovery strategy (opt-in)

The aggressive strategy casts a wider net, retrying transactions the default model would skip. It's opt-in and enabled by Recurly on request.

### Pros

<ul class="rp-list">
  <li>Retries against a broader set of decline codes, attempting transactions the default model won't</li>
  <li>Recovers up to an additional 2% of invoices the default strategy can't reach — worth it when maximizing churn reduction outweighs the risks below</li>
</ul>

### Cons

<ul class="rp-list">
  <li>Risks breaching card-network retry-limit mandates, which can bring per-transaction fines or land you on an acquirer monitoring or remediation plan</li>
  <li>Higher risk of transaction patterns being flagged as adversarial or fraud-like</li>
  <li>Risks a poor customer experience if retries feel excessive — many issuers alert customers to each declined attempt through their card apps, and it's worse if you also notify them yourself</li>
</ul>
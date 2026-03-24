# Westats

> **Actionable insights for YouTube creators**
> Understand your content performance through structured, contextual reasoning.

---

## What is Westats?

Westats is not a traditional analytics dashboard.

It is a system designed to **help creators interpret their data**, using:

* general community knowledge (what tends to work)
* patterns derived from their own content
* contextual comparison (recent vs historical performance)

The goal is not to say *“this is wrong”*, but to provide:

> **clear, actionable insights that help creators reason about their content**

---

## Core Concept

```text id="6r42v6"
YouTube Data
   ↓
Signals (metrics + context)
   ↓
Reasoning (rules + patterns)
   ↓
Insight (actionable, explainable)
```

Each video produces a small set of **high-value insights**, designed to be:

* understandable
* contextualized
* actionable

---

## What Westats Provides

Westats focuses on helping creators answer:

* How is this video performing relative to my channel?
* What patterns are emerging in my content?
* Where are there opportunities to improve?
* What seems to be working well?

---

## Areas of Analysis

### 1. Performance (Stats)

* CTR (click-through rate)
* Retention (viewer behavior)
* Velocity (growth over time)
* Impressions funnel

---

### 2. Packaging

* Thumbnails (visual impact)
* Titles (structure and clarity)

---

### 3. Context

* Sliding window baselines (recent vs historical)
* Relative performance within the channel
* Trend direction over time

---

## Insight Types (V1)

* **Opportunity** → Content performs well, packaging could improve
* **Clickbait Risk** → Strong initial interest, weaker retention
* **Retention Drop** → Early loss of viewers
* **Underperformance** → Below recent or historical baseline
* **Top Performer** → Strong results relative to context

---

## Example Insight

```json id="6n4is7"
{
  "type": "opportunity",
  "insight": "This video retains viewers well compared to your recent uploads, but receives fewer clicks",
  "action": "Consider revisiting the thumbnail and title",
  "impact": "high",
  "confidence": 0.82
}
```

---

## Key Principles

* **Actionable insights over raw data**
* **Context over absolute metrics**
* **Patterns over isolated signals**
* **Explainability over black-box decisions**

---

## How to Use Westats

* Review insights per video
* Understand the reasoning behind them
* Decide what actions to take
* Observe how performance evolves

---

## Roadmap

### V1

* Core insight system
* Stats + packaging analysis
* Sliding window baselines

### V1.1

* Pattern detection (titles, thumbnails)
* Improved explanations
* Insight lifecycle tracking

### V2

* Multimodal thumbnail analysis
* Competitor benchmarking
* Content-level analysis

---

## Documentation

* [[Feature Map](https://chatgpt.com/g/g-p-69c06b1a21f08191ad95e77ce22e229d-westats/c/Feature-Map)](./Feature-Map)
* [[Expanded Feature Map](https://chatgpt.com/g/g-p-69c06b1a21f08191ad95e77ce22e229d-westats/c/Expanded-Feature-Map)](./Expanded-Feature-Map)
* [[Architecture](https://chatgpt.com/g/g-p-69c06b1a21f08191ad95e77ce22e229d-westats/c/Architecture)](./Architecture)
* [[Data Model](https://chatgpt.com/g/g-p-69c06b1a21f08191ad95e77ce22e229d-westats/c/Data-Model)](./Data-Model)

---

## Philosophy

> Creators don’t just need metrics.
> They need a way to **understand and act on them**.
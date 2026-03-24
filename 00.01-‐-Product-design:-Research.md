## Objective

> Westats V1 should treat creator growth as a measurable funnel driven by what YouTube itself exposes in Analytics: reach (impressions) click (CTR) → satisfaction (retention/watch time) → monetization (RPM/revenue). YouTube’s own definitions and “tips” pages explicitly anchor creator decision-making around impressions, impressions CTR, and watch time/retention—especially key moments like the “intro after 30 seconds,” where YouTube highlights that ≥50% still watching after 30 seconds can be “above typical intros.” 

A pragmatic V1 schema should therefore prioritize:
* (a) collecting the native metrics that map tightly to this funnel and 
* (b) extracting a small, stable set of thumbnail/title features that help explain why the funnel behaves the way it does. This matches how major creator tools emphasize value (CTR, retention drop-offs, traffic sources, A/B testing of packaging) and how creators discuss improvement levers in community threads. 

Thumbnails and titles are worth modeling explicitly because:
* YouTube’s API surfaces thumbnail impressions and thumbnail impressions click rate as first-class reach metrics. 
* YouTube now provides native A/B testing for titles and thumbnails (up to three variants), selecting the winner by watch time, indicating platform-level endorsement of “packaging” as a controllable lever. 
* Academic/industry research repeatedly finds that thumbnail visual attributes (sentiment, brightness/colorfulness, image quality) and title linguistic features can be predictive of engagement/popularity. 

## Research

### Reach & packaging

* “Are we getting shown?” → impressions.
* “Are we getting clicked?” → impressions CTR, and platform guidance shows CTR varies by context but gives a widely cited 2–10% range for half of channels/videos. 
* “Are we promising the right thing?” → YouTube’s retention guidance ties early retention to expectations set by title/thumbnail. 

### Satisfaction & retention

YouTube highlights “Key moments for audience retention” (intro, top moments, spikes, dips) as actionable editing/structure feedback; it also notes retention data can take 1–2 days to process. 

The Analytics API exposes a retention curve as 100 evenly spaced points via elapsedVideoTimeRatio and audienceWatchRatio, enabling V1-level automation of “where viewers drop” without needing video processing. 

### Traffic sources & discoverability

YouTube’s official dimensions enumerate traffic sources (insightTrafficSourceType) and playback locations (insightPlaybackLocationType), which creators repeatedly use to diagnose whether a video is pulled by Browse/Suggested/Search/External. 

YouTube also warns that some detailed referrer/search-term reports are limited (items driving very small volumes may not appear). 

### Monetization

YouTube defines RPM as earnings per 1,000 views and lists the revenue sources it aggregates (ads, memberships, Premium, etc.), making RPM (and revenue) a direct creator decision metric. 
The platform also documents ad performance / revenue metrics in its Reporting API, including estimated_cpm, ad_impressions, and playback-based CPM-like measures, which can be used when available. 

### Why thumbnail/title features are worth a V1 schema (even if extraction is coarse)

* YouTube treats thumbnail impressions and CTR as explicit first-class metrics (reach metrics). 
* YouTube’s native A/B testing for titles and thumbnails underscores that packaging variants can produce meaningful differences in outcomes (winner chosen by watch time). 
* Large-scale and academic work finds relationships between thumbnail sentiment/attributes and views, and between title linguistic structure and engagement/popularity. 

---

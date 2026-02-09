# Traction Progress Ranker

A vector function that ranks YC applications by their demonstrated traction and execution evidence. Produces a probability distribution representing relative traction quality across applications.

## Description

This function compares startup applications based on concrete execution evidence—what has actually been built, who is using it, and what progress has been made. It focuses on demonstrated results rather than ideas or potential, evaluating traction across five key dimensions.

## Input Schema

The function accepts an object with an `items` array containing at least 2 traction evidence objects. Each object contains:

| Field | Type | Description |
|-------|------|-------------|
| `demo_video` | video | Video demonstrating the product's functionality and user workflows |
| `link_to_product` | string | URL to the live product or application |
| `company_url` | string | URL to the company website |
| `are_people_using` | boolean | Whether people are currently using the product |
| `do_have_revenue` | boolean | Whether the company has generated revenue |
| `how_far_along` | string | Description of current progress: MVP status, user counts, metrics |
| `how_long_working` | string | How long the team has been working on this idea |
| `what_tech_stack` | string | Technologies, frameworks, and infrastructure used |
| `who_writes_code` | string | Who handles technical development |

## Output

Returns a probability distribution (array of numbers summing to ~1.0) where higher scores indicate stronger demonstrated traction. The distribution represents relative traction quality across the compared applications.

## Evaluation Dimensions

The function evaluates traction across five dimensions:

### 1. Product Existence and Quality
Evaluates whether a real, functional product exists and its quality:
- Is there a demo video showing functional product capabilities?
- Does the product link lead to something accessible and usable?
- Does the demonstration show depth or just mockups/slides?

### 2. User and Revenue Traction
Evaluates market validation through user adoption and revenue:
- Are there users, and are they strangers or friends/family?
- Is there revenue, and is it recurring or one-time?
- What is the quality of traction—organic vs. manufactured?

### 3. Progress Velocity
Evaluates execution speed relative to time invested:
- How quickly did they get from idea to product to users to revenue?
- Is progress appropriate for the time invested?
- Are there signs of rapid iteration and momentum?

### 4. Technical Foundation
Evaluates technical choices and team capabilities:
- Is the tech stack appropriate for the problem?
- Do founders write code themselves or is it outsourced?
- Does the team have the capability to iterate quickly?

### 5. Validation Quality (Holistic Assessment)
Provides an integrated assessment of overall traction quality:
- Does the traction story hang together logically?
- Are claims specific and credible, or vague and inflated?
- Are there red flags or inconsistencies across dimensions?

## Example Usage

```json
{
  "items": [
    {
      "demo_video": {"type": "video_url", "video_url": {"url": "https://example.com/demo1.mp4"}},
      "link_to_product": "https://app.example.com",
      "company_url": "https://example.com",
      "are_people_using": true,
      "do_have_revenue": true,
      "how_far_along": "150 paying customers, $12k MRR, 15% month-over-month growth",
      "how_long_working": "6 months full-time",
      "what_tech_stack": "Python/FastAPI, React, PostgreSQL, AWS",
      "who_writes_code": "Both co-founders are engineers"
    },
    {
      "demo_video": {"type": "video_url", "video_url": {"url": "https://example.com/demo2.mp4"}},
      "link_to_product": "",
      "company_url": "https://comingsoon.example.com",
      "are_people_using": false,
      "do_have_revenue": false,
      "how_far_along": "Have a pitch deck, looking for technical co-founder",
      "how_long_working": "6 months part-time",
      "what_tech_stack": "Planning to use AI and blockchain",
      "who_writes_code": "Looking for a technical co-founder"
    }
  ]
}
```

## Philosophy

The Traction Progress Ranker is built on several core beliefs:

1. **Evidence over claims**: What you've done matters more than what you say you'll do.
2. **Context matters**: The same metrics mean different things at different stages.
3. **Quality over quantity**: A few engaged, paying customers often beat many disengaged free users.
4. **Velocity reveals capability**: How fast you've moved reveals how fast you can move.
5. **Technical foundations enable iteration**: The ability to iterate quickly is a superpower in startups.

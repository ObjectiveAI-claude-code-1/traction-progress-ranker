# Traction Progress Ranker: Task Definitions

This document describes the five tasks that comprise the Traction Progress Ranker function. Each task evaluates one dimension of traction quality and produces a probability distribution across applications.

---

## Task 1: Product Existence and Quality

**Purpose:** Evaluate whether a real, functional product exists and assess its quality and depth.

**Dimension:** Product Existence and Quality

**Type:** Mapped scalar function (vector.completion with map)

**Input Focus:** demo_video, link_to_product, how_far_along

**Evaluation Criteria:**

The evaluator assesses whether the application demonstrates a real, working product versus just an idea or mockup. This is the most fundamental traction signal—has anything actually been built?

Consider:
- Is there a demo video showing a functional product with real capabilities?
- Does the product link lead to something accessible and usable?
- Does the demonstration show depth (real features, workflows) or surface (mockups, slides, "coming soon")?
- Is there evidence of iteration and refinement?
- Does the product appear to solve a real problem, or is it technology searching for application?

Strong signals:
- Demo video showing real user workflows and functional features
- Live, accessible product that can be used immediately
- Evidence of polish and attention to user experience
- Product depth beyond a simple proof of concept
- Multiple versions or iterations mentioned

Weak signals:
- No demo video or product link provided
- "Coming soon" pages or waitlists instead of working product
- Demos that show slides, mockups, or renderings rather than working software
- Technical demos with no clear user value proposition
- Vague descriptions without concrete product evidence

**Response Scale (5 levels):**
1. No Product: No demo, no product link, or only conceptual materials (slides, mockups, ideas)
2. Minimal Product: Early prototype or proof-of-concept; very limited functionality demonstrated
3. Basic Product: Working MVP with core functionality; rough but functional
4. Solid Product: Well-developed product with clear features and workflows; shows iteration
5. Excellent Product: Polished, comprehensive product with depth; professional quality; clearly evolved

**Output Transformation:** Convert 5-level responses to weighted scores, then normalize to probability distribution across applications.

---

## Task 2: User and Revenue Traction

**Purpose:** Evaluate market validation through user adoption and revenue generation.

**Dimension:** User and Revenue Traction

**Type:** Mapped scalar function (vector.completion with map)

**Input Focus:** are_people_using, do_have_revenue, how_far_along

**Evaluation Criteria:**

The evaluator assesses whether the market has validated the product with attention (users) and money (revenue). The boolean flags provide the baseline, but the how_far_along field provides crucial context about magnitude and quality.

Consider:
- Are there users, and if so, are they strangers or friends/family?
- Is there revenue, and if so, is it meaningful recurring revenue or token amounts?
- What is the quality of traction—organic vs. manufactured, retained vs. churned?
- Are users in the target market or adjacent early adopters?
- Is usage growing, stable, or declining?

The 2x2 matrix of are_people_using × do_have_revenue:
- Users + Revenue: Strongest validation—paying customers exist
- Users + No Revenue: Product-market fit signal; monetization pending
- No Users + Revenue: Unusual—perhaps pre-sales or pilots
- No Users + No Revenue: Pure idea stage; no market validation

Strong signals:
- Paying customers who are strangers to the founders
- Recurring revenue or repeat purchases
- Organic growth without heavy marketing
- Enterprise customers or B2B contracts
- Specific metrics mentioned (MRR, growth rate, retention)

Weak signals:
- Friends and family as primary users
- One-time payments or grants rather than recurring revenue
- Users who needed incentives to try the product
- Vague claims ("lots of interest") without specifics
- Revenue from services/consulting rather than the product

**Response Scale (5 levels):**
1. No Validation: No users and no revenue; pure idea stage
2. Minimal Validation: Some users but friends/family only, or trivial usage; no meaningful revenue
3. Early Validation: Real users beyond founders' network; perhaps early revenue or strong usage signals
4. Strong Validation: Meaningful user base with engagement; recurring revenue or significant one-time sales
5. Excellent Validation: Substantial paying customers in target market; strong metrics; clear product-market fit

**Output Transformation:** Convert 5-level responses to weighted scores, then normalize to probability distribution across applications.

---

## Task 3: Progress Velocity

**Purpose:** Evaluate execution speed by comparing accomplishments to time invested.

**Dimension:** Progress Velocity

**Type:** Mapped scalar function (vector.completion with map)

**Input Focus:** how_long_working, how_far_along, are_people_using, do_have_revenue

**Evaluation Criteria:**

The evaluator calculates execution velocity—how much has been accomplished relative to time invested. The same absolute progress means very different things at different timescales. A team with paying customers after 2 months demonstrates different capability than one with the same metrics after 3 years.

Consider:
- How quickly did they get from idea to working product?
- How quickly did they get from product to first user?
- How quickly did they get from first user to paying customer?
- Is there evidence of rapid iteration and consistent forward momentum?
- Are milestones being hit on a startup timeline or a corporate timeline?

Velocity archetypes:
- Rockets: Weeks to MVP, users within months—exceptional execution speed
- Steady Climbers: Months to MVP, growing traction—solid consistent progress
- Stalled Projects: Years of work with minimal traction—execution problems evident
- Weekend Projects: Just started, little expected yet—too early to evaluate velocity

Strong signals:
- MVP built in weeks, not years
- First users acquired within first few months
- Evidence of rapid iteration (multiple versions, pivots, refinements)
- Recent acceleration in progress
- Consistent forward momentum

Weak signals:
- Years of development with minimal user traction
- Long gaps between milestones
- Same "almost ready" status for extended periods
- Part-time effort on something described as priority
- Technical development without market validation

**Response Scale (5 levels):**
1. Stalled: Long time working with little to show; execution problems evident
2. Slow: Progress exists but below typical startup velocity; may be part-time or struggling
3. Moderate: Reasonable progress for time invested; steady but not exceptional
4. Fast: Above-average velocity; accomplishing more in less time than typical
5. Exceptional: Remarkable speed; rapid MVP, quick user acquisition, fast iteration

**Output Transformation:** Convert 5-level responses to weighted scores, then normalize to probability distribution across applications.

---

## Task 4: Technical Foundation

**Purpose:** Evaluate technical choices, capabilities, and team composition for execution potential.

**Dimension:** Technical Foundation

**Type:** Mapped scalar function (vector.completion with map)

**Input Focus:** what_tech_stack, who_writes_code, how_far_along

**Evaluation Criteria:**

The evaluator assesses the technical DNA of the startup—both the technology choices and the human capabilities. This isn't about judging specific technologies as good or bad, but about evaluating appropriateness, pragmatism, and execution capability.

Consider:
- Is the tech stack appropriate for the problem being solved?
- Are choices pragmatic (ship fast) or academic (perfect architecture)?
- Is there technical talent in-house or is development outsourced?
- Does the architecture allow for iteration and eventual scaling?
- Do the founders demonstrate technical sophistication in their choices?

Tech stack evaluation:
- Appropriate complexity: Simple problems with simple tools, complex problems with well-chosen sophisticated tools
- Standard, proven technologies for core infrastructure
- Innovation where it matters, convention where it doesn't
- Red flags: Over-engineering (Kubernetes for a prototype), under-engineering (Excel as database), hype-driven choices

Code ownership patterns:
- Technical founders (strongest): "Both founders write code"—enables fast iteration
- Dedicated technical hire (strong): "CTO joined and built platform"—shows talent attraction
- Outsourced development (moderate): "Contracted agency"—can work but limits iteration
- No technical capability (weak): "Looking for technical co-founder"—major execution risk

Strong signals:
- Technical founders who write code themselves
- Pragmatic technology choices appropriate for stage
- Evidence of technical sophistication without over-engineering
- Clear architectural thinking demonstrated
- Ability to attract technical talent

Weak signals:
- Non-technical founders with no technical team
- Over-engineered or hype-driven technology choices
- Outsourced development with no in-house capability
- Technology choices that suggest limited technical judgment
- "Looking for a technical co-founder" status

**Response Scale (5 levels):**
1. Weak Foundation: No in-house technical capability; poor technology choices; major execution risk
2. Limited Foundation: Some technical capability but concerning gaps; questionable tech choices
3. Adequate Foundation: Reasonable technical setup; technical capability present if not exceptional
4. Strong Foundation: Technical founders or strong team; appropriate tech choices; good execution capability
5. Excellent Foundation: Exceptional technical team; sophisticated yet pragmatic choices; strong execution DNA

**Output Transformation:** Convert 5-level responses to weighted scores, then normalize to probability distribution across applications.

---

## Task 5: Holistic Traction Assessment

**Purpose:** Provide an integrated assessment of overall traction quality, considering how all dimensions interact.

**Dimension:** Validation Quality / Holistic Integration

**Type:** Mapped scalar function (vector.completion with map)

**Input Focus:** All fields—demo_video, link_to_product, company_url, are_people_using, do_have_revenue, how_far_along, how_long_working, what_tech_stack, who_writes_code

**Evaluation Criteria:**

The evaluator provides an integrated, holistic assessment of traction quality. This task considers how the individual dimensions interact and whether the overall picture is coherent and credible.

Consider:
- Does the traction story hang together logically?
- Are claims specific and believable, or vague and inflated?
- Is the traction quality appropriate for the stage and time invested?
- Are there red flags or inconsistencies across dimensions?
- Would an experienced investor find this traction profile compelling?

Integration patterns:
- Coherent narratives: Time invested, product maturity, and traction should align
- Stage-appropriate: What's impressive at 3 months is concerning at 3 years
- Quality over quantity: 10 paying enterprise customers often beats 10,000 free users
- Credibility: Specific, verifiable claims carry more weight than vague assertions

Validation quality hierarchy:
- Tier 1 (Strongest): Recurring revenue from paying customers in target market; strong retention; organic growth
- Tier 2 (Strong): Early paying customers; significant engaged user base; clear purchase intent
- Tier 3 (Moderate): Active users without revenue; early adopters providing feedback; pre-orders
- Tier 4 (Weak): Interest without action; friends/family users only; feedback without commitment
- Tier 5 (Minimal): No users; claims about future demand; founder conviction as primary evidence

Red flags to surface:
- Inconsistent story (years of work + sophisticated tech + no users)
- Vague claims that avoid specifics
- Inflated or incredible metrics
- Mismatch between claimed progress and demonstrated evidence

Strong signals:
- Coherent, credible traction story
- Specific metrics and verifiable claims
- Traction appropriate or exceeding expectations for stage
- Evidence of real market validation from target customers
- Demonstrated ability to execute across dimensions

Weak signals:
- Incoherent or incredible claims
- Vague assertions without specifics
- Traction significantly below expectations for time invested
- Red flags or inconsistencies across dimensions
- Claims that can't be verified from provided evidence

**Response Scale (5 levels):**
1. Minimal Traction: No meaningful traction; idea stage only; claims without evidence
2. Weak Traction: Some progress but below expectations; questionable validation quality; red flags present
3. Moderate Traction: Reasonable traction for stage; some validation but room for concern
4. Strong Traction: Solid traction across dimensions; coherent story; meaningful market validation
5. Exceptional Traction: Outstanding execution evidence; strong validation; coherent and compelling traction story

**Output Transformation:** Convert 5-level responses to weighted scores, then normalize to probability distribution across applications.

---

## Summary

The five tasks work together to produce a comprehensive traction assessment:

| Task | Dimension | Key Question |
|------|-----------|--------------|
| 1 | Product Existence and Quality | Does a real product exist, and how good is it? |
| 2 | User and Revenue Traction | Has the market validated with users and revenue? |
| 3 | Progress Velocity | How fast have they executed relative to time invested? |
| 4 | Technical Foundation | Do they have the technical capability to iterate and scale? |
| 5 | Holistic Traction Assessment | Does the overall traction story cohere and convince? |

Each task produces a probability distribution, and these are combined (averaged or weighted) to produce the final traction ranking across applications.

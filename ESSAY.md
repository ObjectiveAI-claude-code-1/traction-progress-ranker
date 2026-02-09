# Traction Progress Ranker: Philosophy and Design

## Introduction

The Traction Progress Ranker is a vector function designed to compare and rank YC applications based on their demonstrated traction and execution evidence. Unlike functions that evaluate ideas, visions, or potential, this function focuses on the concrete: What has actually been built? Who is using it? What progress has been made? In the world of startups, traction is the great equalizer—the evidence that separates dreamers from doers, hypotheticals from realities.

Y Combinator has long understood that traction is one of the most reliable predictors of startup success. Not because revenue or user counts themselves guarantee success, but because the presence of traction reveals something deeper about the founders: their ability to execute, to iterate, to make something people want. This function aims to surface that signal from the noise of application data.

## The Core Philosophy: Evidence Over Claims

At the heart of this function lies a fundamental philosophy: **demonstrated execution trumps articulated intention**. A founder who claims they will build a revolutionary product is making a prediction. A founder who has already built that product and gotten users is providing evidence. This function weighs evidence.

However, evaluating traction is not as simple as comparing raw numbers. A B2B SaaS with $10k MRR after 6 months tells a different story than a consumer app with 10,000 users but no revenue. A solo technical founder who built an MVP in 3 weeks demonstrates different capabilities than a three-person team that took 18 months. Context matters enormously, and this function must be sophisticated enough to understand it.

## Input Structure and Interpretation

The function accepts an array of traction objects, each containing rich, multi-modal data:

### demo_video (video)
The demo video is perhaps the most revealing artifact. It shows not just what was built, but how the founders think about their product. A polished demo suggests attention to user experience. A rough but functional demo suggests pragmatic execution. No demo at all suggests either very early stage or potential execution gaps.

### link_to_product (string)
A live product link represents a commitment to public accountability. It says "judge us by what we've actually built." The accessibility and functionality of this link matters—a broken link, a "coming soon" page, or a login wall all carry different signals.

### company_url (string)
The company website provides context about positioning, professionalism, and market awareness. While secondary to the product itself, it reveals how founders present themselves to the world.

### are_people_using (boolean)
This binary flag is deceptively simple. "Yes" means the founders have overcome the cold-start problem—they've convinced at least some people to try their solution. "No" means the product remains theoretical, regardless of how impressive the technical implementation.

### do_have_revenue (boolean)
Revenue is the ultimate validation. Someone valued the product enough to exchange money for it. This flag distinguishes between "people like it" and "people will pay for it"—a crucial distinction that separates viable businesses from interesting projects.

### how_far_along (string)
This free-text field captures the founders' own assessment of their progress. It might mention MVP status, beta users, production deployment, or specific milestones. The language used here reveals self-awareness and technical sophistication.

### how_long_working (string)
Time invested provides crucial context for interpreting all other metrics. A team with users after 1 month demonstrates remarkable velocity. The same metrics after 3 years might suggest stagnation. This field enables velocity calculations.

### what_tech_stack (string)
The technology stack reveals technical judgment and capabilities. Appropriate technology choices suggest founders who understand tradeoffs. Over-engineered stacks suggest potential technical self-indulgence. Under-engineered choices might signal scaling problems ahead.

### who_writes_code (string)
This field identifies the technical DNA of the team. Founders who code themselves have different dynamics than those who outsource or hire. The distribution of technical capability matters for execution velocity and iteration speed.

## The Five Dimensions of Traction Quality

### 1. Product Existence and Quality

The first dimension asks the most fundamental question: **Does this product actually exist?**

A demo video that shows a working product carries weight. It demonstrates that the founders have moved beyond ideation into execution. But mere existence is just the starting point—quality matters too.

**What to evaluate:**
- Is there a demo video showing functional product capabilities?
- Does the product link lead to something real and accessible?
- Does the demonstration show depth (real features, real workflows) or surface (mockups, slides)?
- Is there evidence of iteration (multiple versions mentioned, refinements visible)?
- Does the product appear to solve the stated problem, or is it a technology searching for application?

**Strong signals:**
- Live, accessible product that can be used immediately
- Demo video showing real user workflows, not just feature lists
- Evidence of polish and attention to user experience
- Product depth beyond a simple proof of concept

**Weak signals:**
- No demo video or product link
- "Coming soon" pages or waitlists
- Demos that show slides or mockups rather than working software
- Technical demos with no clear user value proposition

### 2. User and Revenue Traction

The second dimension measures **market validation**—has the market voted with its attention and wallets?

The combination of `are_people_using` and `do_have_revenue` creates a 2x2 matrix:

| Revenue | Users | Interpretation |
|---------|-------|----------------|
| Yes | Yes | Strongest validation—paying customers |
| No | Yes | Product-market fit signal; monetization pending |
| Yes | No | Unusual—perhaps pre-sales or enterprise pilot |
| No | No | Pure idea stage; no market validation yet |

But these booleans only tell part of the story. The `how_far_along` field provides crucial context about the magnitude and quality of traction.

**What to evaluate:**
- Are there users, and if so, how many and of what quality?
- Is there revenue, and if so, is it meaningful or token?
- Is usage growing, stable, or declining?
- Are users retained, or is there churn?
- Is usage organic or manufactured (friends and family vs. strangers)?
- Is revenue one-time or recurring?
- Are paying customers in the target market or early adopter outliers?

**Strong signals:**
- Paying customers who are strangers to the founders
- Recurring revenue or repeat purchases
- Usage growth without proportional marketing spend
- Users who came organically (word of mouth, search)
- Enterprise customers or B2B contracts
- Retention and engagement metrics mentioned

**Weak signals:**
- Friends and family as primary users
- One-time payments or grants rather than recurring revenue
- Users who were incentivized (paid, discounted, begged)
- Usage that requires constant founder involvement to maintain
- Revenue from consulting/services rather than the product

### 3. Progress Velocity

The third dimension calculates **execution speed**—how much has been accomplished relative to time invested?

This dimension creates the most nuanced evaluations because the same absolute progress means different things at different timescales. The `how_long_working` and `how_far_along` fields must be interpreted together.

**Velocity archetypes:**

**Rockets** (Weeks to MVP, Users within months)
- Built and launched fast
- Already iterating with real users
- Suggests technical capability and market intuition
- Examples: "3 weeks to MVP, 500 users in first month"

**Steady Climbers** (Months to MVP, Growing traction)
- Methodical execution with consistent progress
- Building something substantial
- Examples: "6 months working, $2k MRR, 15% month-over-month growth"

**Stalled Projects** (Long time, little progress)
- Working for years with minimal traction
- Suggests execution problems or market rejection
- Examples: "2 years full-time, still in beta, 50 users"

**Weekend Projects** (Early stage, recent start)
- Just beginning, little expected yet
- Evaluate potential rather than traction
- Examples: "Started 2 weeks ago, have working prototype"

**What to evaluate:**
- How quickly did they get from idea to first user?
- How quickly did they get from first user to paying customer?
- What's the rate of feature development and iteration?
- Are milestones being hit on a startup timeline or a corporate timeline?
- Is there acceleration (doing more in recent months) or deceleration?

**Strong signals:**
- MVP in weeks, not years
- First users within first few months
- Rapid iteration evident (multiple versions mentioned)
- Consistent forward momentum
- Recent acceleration in progress

**Weak signals:**
- Years of development with minimal user traction
- Long gaps between milestones
- Same "almost ready" status for extended periods
- Technical development without market validation
- Part-time effort on something described as a priority

### 4. Technical Foundation

The fourth dimension evaluates **technical choices and capabilities**—is the team building on solid ground?

The `what_tech_stack` and `who_writes_code` fields reveal the technical DNA of the startup. This isn't about judging specific technologies as good or bad, but about evaluating appropriateness and capability.

**What to evaluate:**
- Is the tech stack appropriate for the problem being solved?
- Are technology choices pragmatic (ship fast) or academic (perfect architecture)?
- Does the technical architecture allow for iteration and scaling?
- Is there technical talent in-house or is development outsourced?
- Do the founders understand their own technical choices deeply?

**Tech Stack Evaluation Framework:**

**Appropriate complexity:**
- Simple problems solved with simple tools
- Complex problems with well-chosen sophisticated tools
- Standard, proven technologies for core infrastructure
- Innovation where it matters, convention where it doesn't

**Red flags in tech choices:**
- Over-engineering (Kubernetes for a prototype, microservices before product-market fit)
- Under-engineering (Excel database for scale aspirations)
- Hype-driven (every new framework, regardless of fit)
- Obscure choices that limit hiring and iteration

**Code ownership patterns:**

**Technical founders (strongest signal):**
- "Both founders write code"
- "I'm the technical co-founder"
- Demonstrates iteration speed and technical judgment

**Dedicated technical hire (strong signal):**
- "CTO joined 6 months ago, built the platform"
- "Engineering team of 3"
- Shows ability to attract talent

**Outsourced development (moderate signal):**
- "Contracted development agency in [country]"
- "Freelancers built initial version"
- Can work but limits iteration speed

**Non-technical founders waiting for technical co-founder (weak signal):**
- "Looking for a technical co-founder"
- "Planning to hire developers after funding"
- Major execution risk

### 5. Validation Quality

The fifth dimension assesses **the quality and believability of claimed traction**—not all traction is created equal.

This dimension is about interpreting the other dimensions skeptically. It asks: How credible is this traction? How meaningful? How predictive of future success?

**Hierarchy of validation quality:**

**Tier 1: Strongest validation**
- Recurring revenue from paying customers in target market
- Strong retention and engagement metrics
- Organic growth with minimal marketing spend
- Enterprise contracts or B2B commitments
- Third-party verification (covered by press, won competitions, VC interest)

**Tier 2: Strong validation**
- One-time revenue or early paying customers
- Significant user base with engagement
- Waitlist with high conversion when launched
- LOIs or expressed purchase intent
- Alpha/beta users providing active feedback

**Tier 3: Moderate validation**
- Active users but no revenue signals
- Friends and family as early users (but moving beyond)
- Positive feedback without commitment
- Industry expert endorsement
- Pre-orders or crowdfunding success

**Tier 4: Weak validation**
- Users who needed incentives to try
- Feedback without usage
- Interest without action
- Analogous success ("similar product succeeded therefore...")
- Expert opinions without market evidence

**Tier 5: Minimal validation**
- No users at all
- Claims about future demand
- Survey results as substitute for usage
- Founder conviction as primary evidence

**What to evaluate:**
- Are traction claims specific and verifiable, or vague and general?
- Is the described traction in the target market or adjacent?
- Are users strangers who found the product organically?
- Does the traction story hang together logically?
- Are founders appropriately humble about limitations of their traction?

## Integration: Holistic Traction Assessment

The five dimensions above are not independent—they interact and inform each other. The holistic assessment must consider these interactions:

**Coherent narratives vs. red flags:**
A coherent traction story has internal consistency. A team that's been working for 2 years, has a sophisticated tech stack, but no users or revenue presents a red flag. A team working for 2 months with an MVP and first users tells a coherent early-stage story.

**Stage-appropriate evaluation:**
What's impressive at 3 months is concerning at 3 years. The function must calibrate expectations based on time invested and evaluate whether progress is appropriate for the stage.

**Quality over quantity:**
10 paying enterprise customers often beats 10,000 free users. $1k MRR from strangers often beats $10k from friends' companies. The function must assess quality, not just magnitude.

**Technical capability as enabler:**
Strong technical foundations enable future velocity. A well-architected MVP with few users might be preferable to a hacked-together product with more users, if the technical foundation enables faster future iteration.

## The Comparative Nature of Vector Functions

This is a ranking function, not an absolute scoring function. It produces a probability distribution across applications, representing relative traction quality.

This comparative nature is crucial. An application might have weak traction in absolute terms but strong traction relative to the comparison set. The function must:

1. Evaluate each application on its own terms
2. Compare across the set to produce relative rankings
3. Produce a distribution that reflects the magnitude of differences

**The probability distribution output:**
The sum of all outputs equals 1.0. An application with score 0.4 in a set of 5 has demonstrated meaningfully stronger traction than average. Scores should reflect confidence in relative ranking, with larger gaps between clearly differentiated applications.

## Edge Cases and Challenges

**Pre-product applications:**
Some applications might have no product yet—just an idea and a team. These should rank lower on traction (they have none) but the function must recognize this is stage-appropriate and not indicative of execution failure.

**Hardware vs. software timelines:**
Hardware startups legitimately take longer to show traction. A hardware company with a working prototype after 18 months might demonstrate equal velocity to a software company with 1,000 users after 3 months.

**B2B vs. consumer metrics:**
B2B traction often looks "smaller" (3 enterprise customers vs. 10,000 consumer users) but may be equally or more impressive. The function must understand these different contexts.

**Pre-launch hype:**
Some applications might have impressive pre-launch metrics (waitlists, pre-orders, press coverage) without actual usage. These should be valued but appropriately discounted relative to actual product usage.

**Technical achievements without market traction:**
Some applications demonstrate impressive technical work without user traction. This suggests execution capability but not market fit—a mixed signal the function must weigh carefully.

## Conclusion: The Philosophy Restated

The Traction Progress Ranker is built on several core beliefs:

1. **Evidence over claims:** What you've done matters more than what you say you'll do.

2. **Context matters:** The same metrics mean different things at different stages, for different products, in different markets.

3. **Quality over quantity:** A few engaged, paying customers often beat many disengaged free users.

4. **Velocity reveals capability:** How fast you've moved reveals how fast you can move.

5. **Technical foundations enable iteration:** The ability to iterate quickly is a superpower in startups.

6. **Traction is a symptom:** Strong traction is the symptom of founders who can execute. We evaluate traction because it reveals execution capability.

This function will serve as an objective lens for comparing YC applications on one of the most important dimensions of startup evaluation: what has actually been built, and who actually wants it.

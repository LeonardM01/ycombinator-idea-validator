# IdeaValidator PRD

## Product Summary
IdeaValidator is a simple, polished web application that helps solo startup founders evaluate an early startup idea using Jared Friedman's YC Startup School framework from "How to Get and Evaluate Startup Ideas." The product guides founders through an interactive diagnostic, scores their idea, flags common failure patterns, and generates a concise validation report they can save or share.

## Research Basis
Primary source: Y Combinator Startup Library page and transcript for Jared Friedman's "How to get startup ideas" / YouTube video `Th8JoIan4dg`, captured locally in `source-transcript.txt`.

Key framework points used in the product:

### Four Common Mistakes
1. Believing you need an amazing idea before starting. Great companies often began with good-enough ideas plus excellent execution; Google and Facebook were not first in their categories.
2. Jumping into the first idea without critical thinking. Founders should spend real time choosing a starting point because they may work on it for years.
3. Starting with a solution instead of a problem. YC calls this a Solution In Search of a Problem, or SISP.
4. Believing startup ideas are hard to find. There are many real problems left; founders need to learn how to notice them.

### Idea Quality Formula
Jared presents an idea quality score based on four criteria:
1. Market size: How big could the idea be? Existing large companies or a small market likely to become huge are positive evidence.
2. Founder-market fit: Are the founders experts or unusually well positioned in this market?
3. Problem certainty: How sure are you that this is a big, real problem? Personal experience is especially strong evidence.
4. New insight: Do you know something important that others are missing?

### Additional Positive Signals
- You are making something you personally want.
- The idea recently became possible or necessary because of technology, platforms, regulation, or new behavior.
- Successful companies already do something similar in other markets, geographies, or customer segments.
- Competition is not disqualifying; no competitors can mean nobody wants the product. The ideal case is competitors exist but miss an important insight.

### Bad Filters to Disable
- Rejecting ideas that seem hard to get started.
- Rejecting boring spaces.
- Rejecting ideas that seem too ambitious.
- Rejecting markets with existing competitors.

### Seven Recipes for Startup Ideas
1. Start with what your team is especially good at and where you have an unfair advantage.
2. Think of things you wish someone else would build for you.
3. Ask what you would be excited to work on for 10 years, even if it did not succeed.
4. Look for recent changes that make new ideas possible.
5. Study recently successful companies and create thoughtful variants, while avoiding shallow "Uber for X" SISPs.
6. Ask knowledgeable people, especially founders, what problems they want solved.
7. Look for broken industries you understand.

## Target User
- Solo founder, aspiring founder, indie hacker, or tiny founding team.
- Has a rough startup idea and wants a quick but rigorous sanity check.
- Needs practical next steps, not investor-grade financial modeling.

## User Goals
- Clarify the problem, customer, and market behind an idea.
- Understand whether the idea is strong enough to pursue further.
- Detect whether the idea is likely a SISP or tar-pit idea.
- Identify weak areas and concrete ways to improve the idea.
- Export a useful validation report for reflection, collaborators, or advisors.

## Product Goals
- Make YC's framework actionable in under 10 minutes.
- Encourage problem-first thinking.
- Reward evidence, founder-market fit, acute pain, competition with insight, and recent market changes.
- Avoid false certainty: output should be a directional score, not a guarantee.
- Keep the experience clean, fast, and useful on desktop or mobile.

## Non-Goals
- Not a substitute for talking to customers.
- Not an AI idea generator.
- Not legal, financial, or investment advice.
- Not a fundraising memo generator.
- Not a market-research scraper.

## Core UX
IdeaValidator is a single-page multi-step wizard:
1. Overview: explain the framework and ask for idea basics.
2. Problem Fit: evaluate problem clarity, urgency, customer, and SISP risk.
3. Market & Timing: evaluate market size, competition, recent changes, and proxies.
4. Founder Fit: evaluate expertise, personal need, motivation, and unfair advantage.
5. Insight & Tar Pit Risk: evaluate differentiated insight, structural traps, and adoption friction.
6. Report: present grade, scores, flags, strengths, risks, recommendations, and export controls.

## Jared-Inspired 10 Key Evaluation Questions
The app operationalizes the known video framework into ten founder-facing questions:
1. What exact problem are you solving?
2. Who has this problem, and can you describe the first narrow customer segment?
3. How acute or frequent is the problem?
4. Are you starting from a real problem rather than a preferred solution?
5. How big could this become if it works?
6. Who already competes or substitutes, and what are they missing?
7. Why is now a good time — did something recently become possible or necessary?
8. Do you have founder-market fit or an unfair advantage?
9. Do you personally want this product or deeply understand people who do?
10. What new insight do you have that others are missing?

## Scoring Model
Each question maps to a 0-10 score. Scores roll up into five dimensions:
- Problem: clarity, customer specificity, acuteness, frequency, problem-first framing.
- Market: potential size, competition quality, proxy evidence.
- Timing: recent change, urgency, market pull.
- Founder Fit: expertise, personal experience, long-term motivation, unfair advantage.
- Insight: differentiated belief, competitor gap, structural-risk awareness.

Overall score is weighted:
- Problem: 30%
- Market: 20%
- Timing: 15%
- Founder Fit: 20%
- Insight: 15%

Grades:
- 85-100: Strong starting point
- 70-84: Promising, validate deeply
- 55-69: Needs sharper evidence
- 40-54: Risky starting point
- 0-39: Rework before pursuing

## Flag Logic
### SISP Flag
Flag likely SISP if:
- User says they began with a solution, technology, or trend rather than a problem.
- Problem clarity is low.
- Customer segment is vague.
- Acuteness is low.
- New insight is weak.

### Tar Pit Flag
Flag possible tar pit if:
- Problem is widespread and recognizable.
- Proposed solution seems plausible.
- Existing attempts or substitutes are weak despite many people knowing the problem.
- Adoption barriers, incentives, regulation, workflow complexity, or trust constraints are high.

### Good Idea Qualities
The report checks the three practical qualities emphasized by the framework:
- Big enough or capable of becoming big.
- Strong founder-market fit / unfair advantage.
- Real problem with a new insight and evidence.

## Recommendations Engine
The app generates targeted recommendations:
- Low problem score: narrow the customer, interview users, find a painful workflow.
- SISP risk: rewrite the idea as a problem statement before choosing a solution.
- Low market score: identify large incumbents, adjacent markets, or proxy companies.
- Low timing score: find a recent change that makes now different from five years ago.
- Low founder fit: choose a market you know better or recruit domain expertise.
- Low insight: articulate what competitors misunderstand.
- Tar-pit risk: investigate structural reasons previous solutions failed.

## Functional Requirements
- Multi-step wizard with progress indicator.
- Inputs for idea name, customer, problem, solution, competitors, recent change, expertise, insight, risks.
- Sliders/radio controls for scoring dimensions.
- Real-time score preview.
- Final report with grade, dimension bars, flags, strengths, risks, and recommendations.
- Copy report to clipboard.
- Download report as Markdown.
- Persist state locally in the browser.
- Reset flow.
- Fully self-contained HTML/CSS/JS with no build step.

## Design Requirements
- Modern, calm, focused visual language.
- Strong typography and readable form fields.
- Founder-friendly microcopy.
- Responsive layout for mobile and desktop.
- Accessible labels, buttons, focus states, and semantic structure.
- No unnecessary accounts, onboarding, or navigation.

## Acceptance Criteria
- A founder can complete all wizard steps and receive a scored report.
- The app flags SISP and tar-pit patterns based on answers.
- The app checks the good-idea qualities and explains weak areas.
- The app can copy and download the final report.
- The HTML file works by opening it directly in a browser.
- The PRD and app are saved in the project directory.

## Future Enhancements
- AI-assisted critique from pasted customer interviews.
- Shareable hosted reports.
- Team collaboration comments.
- Industry-specific benchmark templates.
- Customer interview script generator.
- Version history for idea pivots.

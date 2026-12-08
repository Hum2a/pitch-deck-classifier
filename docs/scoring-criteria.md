# Scoring criteria

The model is instructed to act as a venture-capital analyst and return JSON only. Implementation lives in `flask-server/app.py` (`get_overview`, `get_detailed_analysis`, `get_round_two_analysis`). This page is the readable copy of those rubrics. If the two drift, the strings in `app.py` are what the API sends.

Both rounds use `gpt-4-turbo` and a score from 1 to 10 with a short explanation. The prompts tell the model to be critical.

Pitch-deck text is included in the prompt. Treat that text as data you are allowed to send to OpenAI.

## Round 1 overview

`get_overview` asks for a single JSON object:

| Field | Meaning |
| --- | --- |
| `Geography` | Where the startup is based |
| `Industry` | Industry label |
| `Stage` | Funding stage, such as Pre-Seed |
| `OverallScore` | Integer out of 10 |

## Round 1 scorecard

`get_detailed_analysis` asks for a JSON array of `{ Category, Criteria, Score, Explanation }`.

**Team**

- Does the founding team look complete?
- Does the team look strong and right to compete in this space?
- Suitable for next step?

**Market**

- Is the top-down TAM above €1B?
- Does the team create a new market or unlock a shadow market?
- Is it a growing market? (market growth rate above 5%)
- Is the timing right for this kind of business?
- Suitable for next step?

**Product/Technology**

- Is the TRL above 3?
- Suitable for next step?

**Impact**

- Does the team aim to achieve climate impact through a scalable and innovative approach?
- Could there be a conflict with EU Taxonomy alignment?
- Suitable for next step?

**Investment opportunity**

- Could a minimum equity stake of 8% be achieved given the round size and company funding history?
- Could there be a conflict of interest with an existing portfolio company?
- Suitable for next step?

`parse_detailed_analysis` groups those rows under Team, Market, Product/Technology, Impact, and Investment Opportunity. The Firebase analysis route stores the model JSON more directly and does not always run that grouper. See [api.md](api.md).

## Round 2 scorecard

`get_round_two_analysis` asks for the same JSON array shape, limited to Team, Market, and Product/Technology, with a higher market bar.

**Team**

- Founder-market fit: relevant prior experience to build this company?
- Deep knowledge of the operating space
- Previous collaboration between founders
- VC mindset (a 10x mindset suitable for a venture-backed company)
- Entrepreneurial experience
- Completeness of the founding team
- Full-time commitment, or a plan to be full-time after investment
- Persuasiveness and conviction
- Self-critical: aware of strengths, weaknesses, and feedback
- Innovator mentality (first-principles thinking, efficiency)
- Engineering approach: iterating and testing before launch
- Founder appeal: whether a reviewer would want to work with the team

**Market**

- Top-down TAM above €10B
- Bottom-up TAM above €500m
- Market tailwinds or regulatory benefits
- Timing of market entry

**Product/Technology**

- Problem-solution fit
- Defensibility (IP, patents, or similar)
- Scalability (delivery complexity and capital intensity)
- Competitive advantage when the product is not novel
- TRL above 3

The prompt also contains an empty markdown table with the same rows. The model is told to ignore that formatting and return only the JSON array. `parse_analysis` strips leading or trailing prose and parses the outermost `[...]`.

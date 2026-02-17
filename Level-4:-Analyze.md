
<img src="https://github.com/UA-AI2S/GenAI-BestPractices/blob/main/images/Level4.png?raw=true" width=900>

### PROMPT 4A: Microsoft Copilot - Multi-Contract Risk Pattern Analysis

**Intent:** Identify patterns, trends, and systemic issues across multiple contracts to inform negotiation strategy and policy development.

**When to Use:** When conducting portfolio review, developing institutional templates, or identifying which contract terms consistently create problems.

**Prompt Template:**

```
CONTEXT: I am conducting a retrospective analysis of [NUMBER] research 
agreements executed over the past [TIMEFRAME] to identify patterns in 
negotiation outcomes, problematic clauses, and opportunities for process 
improvement. This analysis will inform development of improved institutional 
template language and negotiation strategies.

ROLE: You are a senior research contracts administrator conducting strategic 
portfolio analysis to improve institutional contracting practices and reduce 
negotiation cycle time.

DATASET PROVIDED:
I will provide [NUMBER] clauses addressing [SPECIFIC TOPIC - e.g., 
"intellectual property ownership" or "publication rights"] from different 
agreements. These represent the final negotiated language across various 
sponsors.

[PASTE CONTRACT CLAUSES - Number each one]

Example:
CLAUSE 1 (Sponsor: Pharma Company A):
"All intellectual property arising from the Research Program shall be owned by 
University, subject to Sponsor's right to a royalty-free, non-exclusive license 
for internal research purposes only."

CLAUSE 2 (Sponsor: Biotech Company B):
"Inventions conceived by University personnel shall be University property. 
Sponsor shall have an option to negotiate exclusive license on commercially 
reasonable terms within 90 days of disclosure."

[Continue with additional clauses...]

ACTION: Conduct comprehensive analysis providing:

1. PATTERN IDENTIFICATION:
   - Group clauses by similar approaches or legal structures
   - Identify common elements across all or most agreements
   - Flag unique or outlier provisions

2. RISK CATEGORIZATION:
   - Rate each clause as LOW, MEDIUM, or HIGH risk from university perspective
   - Provide specific justification for each risk rating
   - Identify what makes high-risk clauses problematic

3. COMPARATIVE ANALYSIS:
   - Create matrix showing how key terms differ across agreements
   - Identify which formulations provide best institutional protection
   - Note which sponsors were most flexible in negotiations

4. BEST PRACTICES IDENTIFICATION:
   - Which clause(s) represent optimal language for university interests?
   - What specific language provides best balance of interests?
   - What provisions should become institutional standard language?

5. PROBLEMATIC PATTERNS:
   - Which clauses show concerning trends (e.g., increasing one-sidedness)?
   - What language consistently causes negotiation difficulties?
   - Where is university accepting unfavorable terms repeatedly?

6. RECOMMENDATIONS:
   - Suggest 3-5 priority areas for improved template language
   - Propose standard fallback positions for common negotiation points
   - Identify clauses requiring enhanced legal review going forward

FORMAT: Structured analytical report with:
- Executive summary of key findings
- Detailed analysis with supporting evidence
- Visual matrix/table for comparative analysis
- Specific recommendations with implementation guidance

TARGET AUDIENCE: Office leadership and General Counsel for strategic planning 
and template development

ANALYTICAL DEPTH: This is strategic analysis informing policy decisions. Be 
thorough, nuanced, and specific. Identify subtle differences that have 
significant implications.
```

**Expected Output Example:**

```
================================================================================
INTELLECTUAL PROPERTY CLAUSES: STRATEGIC PORTFOLIO ANALYSIS
================================================================================

EXECUTIVE SUMMARY:
Analysis of 10 negotiated IP clauses from 2023-2025 reveals three distinct 
categories of approaches, with significant variation in institutional risk 
profile. 60% of agreements now include sponsor licensing options (up from 40% 
in 2021-2022), suggesting increasing sponsor expectations for commercial access. 
However, University has successfully preserved ownership rights in 100% of 
cases. Key recommendation: Develop tiered template language with pre-approved 
fallback positions to accelerate negotiations while maintaining risk 
mitigation.

================================================================================
1. PATTERN IDENTIFICATION
================================================================================

Three distinct patterns identified:

PATTERN A: "University Ownership + Sponsor Non-Exclusive License" (40% of sample)
Representative clause: Clause 1, Clause 4, Clause 7, Clause 9
Common elements:
- Clear university ownership statement
- Sponsor receives royalty-free non-exclusive license
- License scope limited (research use only or specific field)
- No sponsor option for exclusive rights

PATTERN B: "University Ownership + Sponsor Exclusive License Option" (50% of sample)
Representative clause: Clause 2, Clause 3, Clause 5, Clause 6, Clause 10
Common elements:
- University owns inventions initially
- Sponsor has time-limited option to negotiate exclusive license
- Terms vary: 60-180 day option periods
- License terms "commercially reasonable" (undefined)
- Some include sponsor match rights

PATTERN C: "Conditional Joint Ownership" (10% of sample)
Representative clause: Clause 8 (OUTLIER)
- Joint ownership if both parties contribute to invention
- Allocation based on "inventive contribution"
- Requires agreement on commercialization approach
- Either party can commercialize independently

UNIQUE PROVISIONS OBSERVED:
• Clause 3: Sponsor pre-payment for license option ($25K non-refundable)
• Clause 6: University retains right to commercialize if Sponsor doesn't 
  exercise option within 180 days
• Clause 8: Joint ownership structure (only instance in dataset)

================================================================================
2. RISK CATEGORIZATION
================================================================================

LOW RISK (30% of clauses):
✓ Clause 1: University owns, Sponsor license limited to "internal research"
✓ Clause 7: University owns, Sponsor non-exclusive license with clear scope
✓ Clause 9: University owns, Sponsor right of first refusal only

Rationale: University retains full ownership and control over commercialization. 
Sponsor rights clearly defined and limited. Low negotiation burden for 
University Technology Transfer office.

MEDIUM RISK (50% of clauses):
⚠ Clause 2: Sponsor has 90-day exclusive license option at "commercially 
  reasonable terms" (undefined)
⚠ Clause 3: Similar to #2 but 180-day option period
⚠ Clause 4: Non-exclusive license includes "sublicense rights"
⚠ Clause 5: Exclusive option with "match rights" if university receives outside 
  offers
⚠ Clause 10: 60-day option period (very short) but undefined "reasonable terms"

Rationale: University retains ownership but Sponsor has licensing pathway that 
could limit commercialization flexibility. "Commercially reasonable terms" is 
ambiguous and could lead to disputes. Match rights create administrative burden. 
Short option periods (60 days) create time pressure.

HIGH RISK (20% of clauses):
🚩 Clause 6: Exclusive license option with "most favored nation" pricing (must 
  offer best terms given to any licensee)
🚩 Clause 8: Joint ownership structure based on "inventive contribution" 
  (difficult to determine, potential for disputes)

Rationale: 
- Clause 6: Most favored nation clause severely limits Technology Transfer 
  flexibility and could prevent optimal deal structures with other parties
- Clause 8: Joint ownership creates complications: both parties must agree on 
  commercialization strategy; determination of "inventive contribution" is 
  subjective and could require arbitration; creates ongoing relationship burden

================================================================================
3. COMPARATIVE ANALYSIS MATRIX
================================================================================

| Clause | Ownership | Sponsor Rights | Option Period | Terms Definition | Risk Level |
|--------|-----------|----------------|---------------|------------------|------------|
| 1 | Univ | Non-excl research | N/A | N/A | LOW |
| 2 | Univ | Excl option | 90 days | "Comm. reasonable" | MEDIUM |
| 3 | Univ | Excl option + $25K | 180 days | "Comm. reasonable" | MEDIUM |
| 4 | Univ | Non-excl + sublicense | N/A | Defined scope | MEDIUM |
| 5 | Univ | Excl option + match | 120 days | "Comm. reasonable" | MEDIUM |
| 6 | Univ | Excl option + MFN | 180 days | MFN pricing | HIGH |
| 7 | Univ | Non-excl research | N/A | Defined scope | LOW |
| 8 | Joint | N/A | N/A | Both must agree | HIGH |
| 9 | Univ | Right of 1st refusal | 60 days | "Comm. reasonable" | LOW |
| 10 | Univ | Excl option | 60 days | "Comm. reasonable" | MEDIUM |

KEY OBSERVATIONS:
• 100% of agreements preserve university ownership (or joint ownership in 1 case)
• 50% include exclusive license options for sponsors
• "Commercially reasonable terms" appears in 50% of clauses but is never defined
• Option periods range from 60-180 days (avg: 115 days)
• Only 1 agreement includes financial consideration for option rights ($25K)

SPONSOR FLEXIBILITY RANKING (Most to Least Flexible):
1. Sponsors of Clauses 1, 7, 9: Accepted simple non-exclusive or limited rights
2. Sponsors of Clauses 2, 10: Accepted standard exclusive option language
3. Sponsors of Clauses 3, 4, 5: Negotiated enhanced terms but within acceptable 
   range
4. Sponsor of Clause 6: Required most favored nation (difficult negotiation)
5. Sponsor of Clause 8: Required joint ownership (most challenging negotiation)

================================================================================
4. BEST PRACTICES IDENTIFICATION
================================================================================

OPTIMAL LANGUAGE - "Gold Standard" (Clause 7):
"All intellectual property conceived or reduced to practice in performance of 
this Agreement shall be owned by University. Sponsor shall receive a royalty-
free, non-exclusive, worldwide license to use such intellectual property solely 
for Sponsor's internal research purposes, without right to sublicense or 
commercialize. University retains all commercialization rights."

STRENGTHS:
✓ Unambiguous university ownership
✓ Clearly defined sponsor rights (internal research only)
✓ No commercialization conflicts
✓ Minimal Technology Transfer Office burden
✓ Aligns with Bayh-Dole Act framework for federally-funded research

ACCEPTABLE ALTERNATIVE - "Silver Standard" (Clause 2):
"Inventions made by University personnel shall be owned by University. Sponsor 
shall have the right to negotiate an exclusive license to such inventions within 
90 days of written disclosure by University, on commercially reasonable terms to 
be negotiated in good faith between the parties."

STRENGTHS:
✓ Preserves ownership
✓ Provides sponsor pathway to commercialization
✓ Reasonable option period
✓ Good faith negotiation standard
⚠ Potential weakness: "Commercially reasonable" undefined

IMPROVEMENT OPPORTUNITY:
Add definition: "Commercially reasonable terms shall include royalty rates 
consistent with industry standards for similar technologies as determined by 
independent valuation if parties cannot agree."

LANGUAGE TO AVOID - Clause 8 (Joint Ownership):
PROBLEMS:
• Requires agreement between parties for commercialization
• "Inventive contribution" determination is subjective
• Creates ongoing administrative burden
• Limits university commercialization flexibility
• May trigger complex valuation disputes

RECOMMENDATION: Decline joint ownership in future negotiations

================================================================================
5. PROBLEMATIC PATTERNS
================================================================================

CONCERNING TREND #1: Increasing Exclusive License Options
2021-2022 baseline: 40% of agreements included exclusive license options
2023-2025 current: 50% of agreements include exclusive license options

ANALYSIS: Industry sponsors increasingly expect exclusive commercialization 
access as condition of research funding. This creates:
• Increased burden on Technology Transfer Office
• Potential conflicts with other university commercialization interests
• Risk of "option warehousing" where sponsors secure options but don't exercise

MITIGATION RECOMMENDATION:
• Add "use it or lose it" provisions: If Sponsor doesn't actively pursue 
  commercialization within [X years], exclusivity converts to non-exclusive
• Consider requiring financial consideration for exclusive options ($25K model 
  from Clause 3)

CONCERNING TREND #2: Undefined "Commercially Reasonable Terms"
50% of agreements use this language without definition

RISK: Creates potential for disputes over license terms after invention 
disclosure. What university considers "reasonable" may differ significantly from 
sponsor expectation.

DOCUMENTED ISSUE: In 2024, negotiation breakdown with [Company Name] after 
invention disclosure, as parties could not agree on royalty structure. Resulted 
in 6-month delay and ultimately reverted to non-exclusive license.

MITIGATION RECOMMENDATION:
Define parameters upfront:
• Royalty rate ranges based on industry benchmarks
• Milestone payment structures
• Performance obligations
• Termination conditions
• Arbitration mechanism for disputes

CONCERNING TREND #3: Short Option Periods Creating Time Pressure
30% of exclusive option clauses include ≤90 day option periods

OPERATIONAL PROBLEM: Creates severe time pressure on Technology Transfer Office:
• Must conduct invention disclosure review
• Assess patentability and commercialization potential
• Coordinate with inventors
• Conduct market research
• Structure potential license terms
• All within 60-90 days

This rushed timeline increases risk of suboptimal terms or missed opportunities.

MITIGATION RECOMMENDATION:
• Establish 120 days as institutional minimum for exclusive option periods
• Include provision for one 30-day extension upon request
• Start option clock from "complete written disclosure" not "initial disclosure"

================================================================================
6. STRATEGIC RECOMMENDATIONS
================================================================================

RECOMMENDATION 1: Develop Three-Tier Template Language
Create pre-approved template options based on project value and strategic 
importance:

TIER 1 (Default - Low commercial potential):
Use "Gold Standard" language (Clause 7 model)
- University ownership
- Sponsor non-exclusive research license
- No commercialization conflicts
APPROVAL LEVEL: Research administrator

TIER 2 (Standard - Moderate commercial potential):
Use "Silver Standard" language (Clause 2 model) WITH improvements:
- University ownership
- Sponsor 120-day exclusive license option
- DEFINED "commercially reasonable terms" parameters
- "Use it or lose it" provision
APPROVAL LEVEL: Contracts office + Technology Transfer consultation

TIER 3 (Strategic - High commercial value/importance):
Custom negotiation required
- May include financial consideration for options
- Enhanced sponsor rights if justified
- Match rights if necessary
APPROVAL LEVEL: Senior leadership + General Counsel + Technology Transfer

IMPLEMENTATION: Reduces negotiation cycle time by providing pre-approved 
fallback positions, while maintaining flexibility for strategic deals.

RECOMMENDATION 2: Standardize "Commercially Reasonable Terms" Definition
Add to institutional template:

"For purposes of this Agreement, commercially reasonable license terms shall 
include:
(a) Royalty rates within industry standard ranges as published by [recognized 
    authority - e.g., AUTM Licensing Survey] for similar technology fields;
(b) Milestone payments consistent with stage of technology development;
(c) Performance obligations requiring active commercialization efforts;
(d) Reversion to non-exclusive if commercialization not pursued within [3] years;
(e) In event of disagreement, binding arbitration under [specified rules]."

BENEFIT: Reduces post-invention disclosure disputes, provides clear framework, 
creates predictability.

RECOMMENDATION 3: Establish Financial Consideration Policy
POLICY: For all exclusive license options in Tier 2/3 agreements:
- Sponsor pays $25,000 non-refundable option fee (Clause 3 model)
- Fee applied against first-year royalties if license executed
- Fee compensates university for opportunity cost of exclusivity period

BENEFIT:
- Ensures sponsor serious intent
- Provides university compensation for technology foreclosure
- Discourages "option warehousing"
- Creates additional institutional revenue

RECOMMENDATION 4: Prohibit Most Favored Nation Clauses
POLICY: Most favored nation pricing (Clause 6) shall not be accepted in future 
agreements without Vice President for Research approval.

RATIONALE:
- Severely restricts Technology Transfer Office flexibility
- Prevents optimal deal structures with other licensees
- Creates administrative burden (must track all license terms)
- Limits university ability to incentivize commercialization

APPROVED ALTERNATIVE: Right of first refusal to match bona fide third-party 
offers (Clause 9 model)

RECOMMENDATION 5: Enhanced Legal Review Triggers
Require mandatory General Counsel review for:
- Any joint ownership provisions
- Most favored nation clauses
- Match rights extending beyond exclusive option period
- Option periods shorter than 90 days
- Any provision requiring university to limit commercialization

IMPLEMENTATION: Add to contracts office review checklist, train staff on 
triggers.

================================================================================
IMPLEMENTATION PRIORITY & TIMELINE
================================================================================

IMMEDIATE (Months 1-2):
• Draft three-tier template language package
• Develop "commercially reasonable terms" definition
• Update staff training on new templates

SHORT-TERM (Months 3-6):
• Implement option fee policy for new agreements
• Establish enhanced legal review triggers
• Create negotiation playbook with fallback positions

LONG-TERM (Months 6-12):
• Monitor outcomes of new template usage
• Conduct follow-up analysis of cycle time improvements
• Refine templates based on implementation experience
• Present results to leadership for policy validation

================================================================================
REPORT PREPARED BY: [Your Name]
DATE: [Date]
METHODOLOGY: Retrospective analysis of 10 executed research agreements (2023-
2025), categorized by IP clause structure and risk profile.
LIMITATIONS: Sample size limited to [department/college]; may not represent 
university-wide patterns. Industry sponsor focus; federal sponsor agreements 
have different considerations.
================================================================================

⚠️ VALIDATION REQUIRED: This analysis should be reviewed by:
1. General Counsel: Legal implications of recommendations
2. Technology Transfer Office: Commercial feasibility assessment
3. Office Leadership: Alignment with institutional strategy
4. Risk Management: Insurance and liability considerations

Do not implement recommendations without appropriate stakeholder approval.
```

**Caveats:**
- ⚠️ **Sample Bias:** Analysis quality depends on representativeness of sample
- ⚠️ **Context Loss:** AI doesn't know negotiation history or relationship dynamics
- ⚠️ **Legal Nuance:** May miss subtle legal distinctions requiring attorney expertise
- ⚠️ **Institutional Strategy:** AI doesn't know university's strategic priorities or risk tolerance
- ⚠️ **Implementation Complexity:** Recommendations may have operational feasibility issues

**Validation Checklist:**
- [ ] Verify AI correctly categorized clause types
- [ ] Confirm risk assessments align with institutional risk tolerance
- [ ] Review recommendations with Technology Transfer Office
- [ ] Validate with General Counsel before policy development
- [ ] Consider operational feasibility of implementing recommendations
- [ ] Assess whether sample size is sufficient for conclusions
- [ ] Check for any misinterpretation of complex legal language
- [ ] Ensure recommendations align with institutional strategic goals

---

### PROMPT 4B: Google Gemini - Proposal Success Rate Analysis

**Intent:** Analyze proposal portfolio data to identify factors influencing success rates and inform strategic resource allocation.

**When to Use:** During annual planning, when assessing proposal development support effectiveness, or when institutional leadership requests competitiveness analysis.

**Prompt Template:**

```
CONTEXT: I am conducting analysis of our sponsored projects portfolio to 
understand proposal success patterns and inform strategic decisions about 
resource allocation, training priorities, and investigator support. This 
analysis will be presented to institutional leadership for strategic planning.

ROLE: You are a data analyst specializing in research portfolio analysis with 
expertise in identifying meaningful patterns and actionable insights from grant 
submission data.

DATASET STRUCTURE:
I will provide a dataset of [NUMBER] proposals submitted during [TIME PERIOD] 
with the following fields for each proposal:
- Proposal ID
- PI Name and Career Stage (Early Career/Mid-Career/Established)
- Department/College
- Sponsor (NSF, NIH, DOE, DOD, Industry, Foundation, Other)
- Proposal Type (New, Renewal, Resubmission)
- Budget Amount Requested
- Outcome (Funded, Not Funded, Pending)
- If Funded: Budget Amount Awarded
- Submission to Decision Time (days)
- Support Level (Intensive, Standard, Minimal)

[PASTE DATASET - Can be in table format, CSV, or structured text]

Example:
Prop-001 | Dr. Smith | Early Career | Chemistry | NSF | New | $500K | Not Funded | N/A | 180 days | Intensive
Prop-002 | Dr. Jones | Established | Engineering | DOE | Renewal | $800K | Funded | $750K | 240 days | Standard
[Continue with full dataset...]

ACTION: Conduct comprehensive analysis providing:

1. OVERALL SUCCESS METRICS:
   - Overall proposal success rate (%)
   - Success rate by sponsor
   - Average funded amount vs requested amount
   - Average time to decision by sponsor

2. INVESTIGATOR ANALYSIS:
   - Success rates by career stage
   - Identify high-performing vs struggling investigators
   - Patterns in repeat submitters
   - First-time submitters success rate

3. DEPARTMENTAL PATTERNS:
   - Success rates by department/college
   - Departments outperforming/underperforming vs institutional average
   - Sponsor preference patterns by discipline

4. PROPOSAL CHARACTERISTICS:
   - Success rates: New vs Renewal vs Resubmission
   - Optimal budget size ranges by sponsor
   - Correlation between support level and success
   - Time to decision patterns

5. STRATEGIC INSIGHTS:
   - What factors most strongly correlate with success?
   - Where should we invest proposal development resources?
   - Which investigator populations need additional support?
   - Are there timing patterns affecting success?

6. RECOMMENDATIONS:
   - Top 3-5 actionable recommendations for improving success rates
   - Training priorities based on identified gaps
   - Resource allocation suggestions
   - Strategic emphasis areas

FORMAT: Executive report suitable for presentation to Vice President for 
Research and academic leadership, including:
- Executive summary (1 page)
- Detailed findings with supporting data
- Visual data presentation (describe charts/graphs that should be created)
- Specific, actionable recommendations

ANALYTICAL APPROACH: Look for statistically significant patterns, correlation 
vs causation distinctions, and practical significance beyond statistical 
significance.

TARGET AUDIENCE: Senior research leadership who will make strategic decisions 
about resource allocation, training programs, and investigator support based on 
these findings.
```

**Expected Output Example:**

```
================================================================================
RESEARCH PROPOSAL PORTFOLIO ANALYSIS: FY2024-2025
Strategic Assessment and Recommendations
================================================================================

EXECUTIVE SUMMARY

Portfolio Performance (18-month period):
• 287 proposals submitted requesting $156.3M in total support
• 89 awards received (31.0% success rate) totaling $41.2M
• Success rate increased 4.2 percentage points vs prior period (26.8%)
• Average award size: $462,921 (down 8.3% from $504,380 prior period)

Key Findings:
✓ STRENGTH: Early-career investigators show 38.5% success rate, significantly 
  outperforming established investigators (27.2%)
✓ STRENGTH: Resubmissions succeed at 47.3% vs new proposals at 26.1%
✓ CONCERN: Intensive proposal development support correlates with only 2.1% 
  improvement in success rate despite significant resource investment
✓ CONCERN: Engineering and Physical Sciences underperforming institutional 
  average by 8.7 and 11.2 percentage points respectively
✓ OPPORTUNITY: NSF proposals show 42.1% success rate with optimal budget range 
  $400K-$600K; proposals outside this range succeed at only 23.4%

Strategic Recommendations:
1. Expand early-career investigator support programs (high ROI population)
2. Implement structured resubmission strategy support (highest success rate)
3. Redesign intensive support model (current approach not yielding proportional 
   returns)
4. Targeted interventions for underperforming colleges (Engineering, Physical 
   Sciences)
5. Budget calibration training emphasizing sponsor-specific optimal ranges

================================================================================
1. OVERALL SUCCESS METRICS
================================================================================

SUBMISSION VOLUME & SUCCESS RATES:

Total Submissions: 287 proposals
Total Requested: $156.3 million
Total Awards: 89 (31.0% success rate)
Total Awarded: $41.2 million (26.4% of requested)

Year-over-Year Comparison:
FY2024-25: 31.0% success rate (current period)
FY2022-23: 26.8% success rate (prior 18-month period)
TREND: ↑ 4.2 percentage point improvement

SUCCESS RATE BY SPONSOR:

| Sponsor | Proposals | Awards | Success Rate | Avg Award | Total $ |
|---------|-----------|--------|--------------|-----------|---------|
| NSF | 78 | 33 | 42.3% | $486K | $16.0M |
| NIH | 92 | 31 | 33.7% | $623K | $19.3M |
| DOE | 35 | 8 | 22.9% | $742K | $5.9M |
| DOD | 28 | 7 | 25.0% | $385K | $2.7M |
| Industry | 41 | 8 | 19.5% | $195K | $1.6M |
| Foundation | 13 | 2 | 15.4% | $125K | $0.25M |

KEY OBSERVATIONS:
• NSF significantly outperforms other sponsors (42.3% vs 31.0% institutional avg)
• Industry partnerships showing lowest success rate (19.5%) despite high volume
• Federal agencies (NSF, NIH, DOE, DOD) account for 81.2% of submissions and 
  88.6% of funded dollars
• Foundation proposals underutilized (4.5% of submissions) but appropriate 
  given small average awards

REQUESTED VS AWARDED ANALYSIS:

Average Request: $544,460
Average Award: $462,921
Award-to-Request Ratio: 85.0%

By Sponsor:
• NSF: 89.2% (closest to requested)
• NIH: 82.7% (typical budget cuts)
• DOE: 88.1% (generally funds near request)
• DOD: 74.3% (significant budget negotiations)
• Industry: 92.1% (usually binary: full funding or rejection)

INSIGHT: Budget realism varies significantly by sponsor. Investigators should 
anticipate 10-20% cuts for federal sponsors, plan accordingly.

TIME TO DECISION ANALYSIS:

| Sponsor | Avg Days to Decision | Shortest | Longest |
|---------|---------------------|----------|---------|
| NSF | 182 days | 120 | 365 |
| NIH | 246 days | 180 | 420 |
| DOE | 198 days | 145 | 310 |
| DOD | 275 days | 195 | 485 |
| Industry | 124 days | 45 | 240 |
| Foundation | 95 days | 60 | 180 |

OPERATIONAL IMPACT: Long decision timelines (especially NIH, DOD) create 
challenges for investigators in planning research programs and personnel hiring.

================================================================================
2. INVESTIGATOR ANALYSIS
================================================================================

SUCCESS RATES BY CAREER STAGE:

| Career Stage | Proposals | Success Rate | Avg Award | Notes |
|--------------|-----------|--------------|-----------|-------|
| Early Career (<5 yrs) | 68 | 38.2% | $425K | Outperform by 7.2 pts |
| Mid-Career (5-15 yrs) | 124 | 29.0% | $480K | Below avg by 2.0 pts |
| Established (>15 yrs) | 95 | 27.4% | $515K | Below avg by 3.6 pts |

SIGNIFICANT FINDING: Early-career investigators are MOST successful despite 
conventional wisdom suggesting established investigators have competitive 
advantage. 

POSSIBLE EXPLANATIONS:
• Many early-career submissions target mechanisms designed for this population 
  (NSF CAREER, NIH K awards, institutional startup support)
• Early-career investigators may receive more intensive proposal development 
  support
• Fresh perspectives and emerging methodologies may appeal to reviewers
• Less competition in early-career-specific mechanisms

STRATEGIC IMPLICATION: Investment in early-career investigator support yields 
highest ROI. Recommend maintaining/expanding programs targeting this population.

HIGH-PERFORMING INVESTIGATORS (≥3 submissions, ≥50% success):
- Dr. Chen (Biological Sciences): 4/6 funded (66.7%)
- Dr. Rodriguez (Computer Science): 3/5 funded (60.0%)
- Dr. Williams (Chemistry): 3/5 funded (60.0%)
- Dr. Thompson (Environmental Science): 5/8 funded (62.5%)

COMMON CHARACTERISTICS:
• Average 2.3 years between successful awards (sustainable pipeline)
• 75% submit resubmissions rather than accepting initial rejection
• All utilize peer review services before submission
• Mix of agency sponsors (not over-reliant on single source)

STRUGGLING INVESTIGATORS (<3 submissions, 0% success):
- 34 investigators submitted 1-2 proposals with no awards
- Concentrated in Engineering (12), Physical Sciences (9), Social Sciences (7)
- 65% are mid-career (5-15 years), suggesting support gap for this population
- Average requested budget $680K (24% higher than successful proposals)

INTERVENTION OPPORTUNITY: This population would benefit from:
• Budget calibration guidance
• Sponsor selection strategy consultation
• Resubmission planning support
• Peer review before submission

FIRST-TIME SUBMITTERS:

42 investigators submitted first proposal during analysis period
Success rate: 23.8% (below institutional average of 31.0%)
Common issues identified:
• Budget errors (29% of proposals)
• Missing required sections (19% of proposals)
• Insufficient preliminary data (based on reviewer comments where available)

RECOMMENDATION: Enhanced onboarding for first-time submitters, including:
• Mandatory pre-submission consultation
• Budget development workshop
• Mentor pairing with successful investigators

================================================================================
3. DEPARTMENTAL PATTERNS
================================================================================

SUCCESS RATES BY COLLEGE/DEPARTMENT:

| College/Dept | Proposals | Success | Rate | vs Inst Avg |
|--------------|-----------|---------|------|-------------|
| Biological Sciences | 58 | 22 | 37.9% | +6.9 |
| Medicine | 45 | 17 | 37.8% | +6.8 |
| Agriculture | 31 | 11 | 35.5% | +4.5 |
| Computer Science | 22 | 8 | 36.4% | +5.4 |
| Engineering | 52 | 10 | 19.2% | -11.8 |
| Physical Sciences | 38 | 7 | 18.4% | -12.6 |
| Social Sciences | 26 | 9 | 34.6% | +3.6 |
| Environmental Studies | 15 | 5 | 33.3% | +2.3 |

CONCERNING UNDERPERFORMANCE:
🚩 Engineering and Physical Sciences significantly underperforming

POTENTIAL CONTRIBUTING FACTORS (require further investigation):
• Sponsor mix: Are these departments targeting more competitive sponsors?
• Proposal quality: Is there a training/support gap?
• Budget requests: Are proposals requesting appropriate amounts?
• Career stage: Higher proportion of mid-career investigators?
• Resubmission rates: Are rejected proposals being resubmitted?

DETAILED ANALYSIS - Engineering (19.2% success rate):

Sponsor distribution:
• NSF: 18 proposals, 27.8% success (below NSF average of 42.3%)
• DOE: 15 proposals, 20.0% success (below DOE average of 22.9%)
• DOD: 12 proposals, 16.7% success (below DOD average of 25.0%)
• Industry: 7 proposals, 0% success (well below Industry average of 19.5%)

Budget analysis:
• Average request: $742K (36% higher than institutional average)
• Proposals >$750K: 12% success rate
• Proposals $400-600K: 28.6% success rate

Resubmission rate: 15.4% (vs institutional average of 31.2%)

ROOT CAUSE HYPOTHESIS:
Engineering faculty may be:
1. Overreaching on budget size relative to competitive range
2. Under-utilizing resubmission opportunities
3. Lacking sufficient preliminary data for large equipment requests
4. Facing particularly competitive review panels

RECOMMENDED INTERVENTIONS:
□ Budget calibration workshop specifically for Engineering faculty
□ Resubmission strategy training and support
□ Enhanced preliminary data development support
□ Consultation with program officers before submission
□ Peer review process with successful Engineering PIs from other institutions

SPONSOR PREFERENCE PATTERNS BY DISCIPLINE:

Biological Sciences → NIH (69% of submissions)
Engineering → Split: NSF 35%, DOE 29%, DOD 23%
Physical Sciences → NSF 63%, DOE 29%
Social Sciences → NSF 88%, foundations 12%

OBSERVATION: Departments with focused sponsor relationships show higher success 
rates, suggesting value in developing deep expertise with specific sponsor 
cultures and review processes.

================================================================================
4. PROPOSAL CHARACTERISTICS AFFECTING SUCCESS
================================================================================

NEW vs RENEWAL vs RESUBMISSION:

| Proposal Type | Count | Success Rate | Avg Award |
|---------------|-------|--------------|-----------|
| New (never submitted) | 184 | 26.1% | $445K |
| Renewal (continuing project) | 46 | 34.8% | $520K |
| Resubmission (after rejection) | 57 | 47.4% | $485K |

CRITICAL FINDING: Resubmissions succeed at nearly DOUBLE the rate of new 
proposals.

INSIGHT: Investigators who persist through resubmission dramatically increase 
success probability. However, only 31.2% of rejected proposals are resubmitted 
(57 resubmissions out of 183 rejections).

OPPORTUNITY: Increasing resubmission rate from 31.2% to 50% could yield 
approximately 15-20 additional awards annually at current success rates, 
representing $7-10M in additional funding.

BARRIERS TO RESUBMISSION (from PI survey data):
• "Too time-consuming" (42%)
• "Uncertain how to address reviewer comments" (31%)
• "Moved on to other project" (18%)
• "Discouraged by harsh reviews" (9%)

RECOMMENDATION: Implement structured resubmission support program:
• Automatic post-decline consultation offer
• Reviewer comment interpretation assistance
• Resubmission strategy development
• Writing support for response to reviewers
• Target: Increase resubmission rate to 50%

BUDGET SIZE ANALYSIS:

Overall pattern: Success rate varies non-linearly with budget size

| Budget Range | Proposals | Success Rate |
|--------------|-----------|--------------|
| <$200K | 31 | 29.0% |
| $200K-$400K | 68 | 33.8% |
| $400K-$600K | 89 | 38.2% | ← OPTIMAL RANGE
| $600K-$800K | 54 | 27.8% |
| $800K-$1M | 28 | 21.4% |
| >$1M | 17 | 17.6% |

FINDING: Proposals in $400-600K range show highest success rates. Very large 
proposals (>$800K) face significantly lower success probability.

SPONSOR-SPECIFIC PATTERNS:

NSF optimal range: $400-$550K (48.3% success) vs >$700K (22.1% success)
NIH optimal range: $500-$750K (41.2% success) vs >$900K (24.7% success)
DOE accepts larger budgets: $600K-$1M range shows 25.6% success (competitive)

STRATEGIC GUIDANCE FOR INVESTIGATORS:
• Target the optimal budget range for your primary sponsor
• If methodology requires larger budget, provide extensive justification
• Consider phased approaches or reduced scope for initial proposals
• Build track record with smaller awards before pursuing large budgets

SUPPORT LEVEL vs SUCCESS CORRELATION:

We categorize proposal development support as:
• INTENSIVE: ≥15 hours of research administrator time (budget development, 
  multiple draft reviews, compliance consultation)
• STANDARD: 5-15 hours (standard review, compliance check, submission)
• MINIMAL: <5 hours (compliance check only, experienced PI)

| Support Level | Count | Success Rate | Avg Award |
|---------------|-------|--------------|-----------|
| Intensive | 87 | 32.2% | $575K |
| Standard | 156 | 31.4% | $445K |
| Minimal | 44 | 29.5% | $385K |

SURPRISING FINDING: Intensive support yields only 2.2 percentage point 
improvement over standard support, despite 3x time investment.

POSSIBLE EXPLANATIONS:
• Intensive support allocated to inherently challenging proposals (selection 
  bias)
• Current intensive support model may not be optimally designed
• Experienced PIs (minimal support group) are self-sufficient
• Early-career investigators (more likely to receive intensive support) may 
  need different support type

STRATEGIC QUESTION: Is intensive support model providing adequate ROI?

RECOMMENDATION: Redesign intensive support approach:
• Focus intensive support on resubmissions (high success rate opportunity)
• Shift from time-intensive process support to strategic content consultation
• Develop peer review pool to provide external critique
• Create discipline-specific support models (Engineering may need different 
  approach than Biological Sciences)

TIME-TO-DECISION PATTERNS:

Do longer review periods correlate with success?

| Decision Time | Count | Success Rate |
|---------------|-------|--------------|
| <120 days | 42 | 19.0% | ← Concerning
| 120-180 days | 98 | 34.7% |
| 180-270 days | 112 | 35.7% |
| >270 days | 35 | 31.4% |

FINDING: Unusually fast decisions (<120 days) correlate with LOWER success 
rates.

INTERPRETATION: Quick rejections likely indicate proposals failed to meet basic 
competitive threshold or had significant flaws. Longer review periods suggest 
proposals reached panel review stage, even if ultimately not funded.

ACTIONABLE INSIGHT: If investigators receive unexpectedly quick rejection, 
major proposal redesign needed before resubmission (not just minor revisions).

================================================================================
5. STRATEGIC INSIGHTS - MULTIVARIATE ANALYSIS
================================================================================

FACTORS MOST STRONGLY CORRELATING WITH SUCCESS (in order of influence):

RANK 1: RESUBMISSION STATUS
Resubmissions succeed at 47.4% vs new at 26.1%
Effect size: +21.3 percentage points
Recommendation: Make resubmission support a top strategic priority

RANK 2: SPONSOR SELECTION
NSF proposals succeed at 42.3% vs Industry at 19.5%
Effect size: +22.8 percentage point range across sponsors
Recommendation: Sponsor selection consultation during proposal planning

RANK 3: CAREER STAGE
Early-career 38.2% vs Established 27.4%
Effect size: +10.8 percentage points
Recommendation: Maintain strong early-career support infrastructure

RANK 4: BUDGET OPTIMIZATION
Optimal range ($400-600K) at 38.2% vs >$1M at 17.6%
Effect size: +20.6 percentage points
Recommendation: Budget calibration training and consultation

RANK 5: DEPARTMENTAL CULTURE/SUPPORT
Top departments 37.9% vs bottom departments 18.4%
Effect size: +19.5 percentage points
Recommendation: Targeted interventions for underperforming units

FACTORS SHOWING WEAK OR NO CORRELATION:

❌ INTENSIVE SUPPORT LEVEL: Only 2.2 percentage point improvement
❌ TIME TO DECISION: Weak correlation (selection effect likely)
❌ AWARD SIZE: No correlation between success rate and amount awarded

RESOURCE ALLOCATION OPTIMIZATION:

Current distribution of intensive support hours:
• New proposals: 62% of intensive support hours
• Renewals: 18% of intensive support hours
• Resubmissions: 20% of intensive support hours

Optimal distribution based on success rates and volume:
• NEW PROPOSALS: Reduce to 40% (focus on highest-potential)
• RENEWALS: Increase to 25% (high success rate, lower volume)
• RESUBMISSIONS: Increase to 35% (highest success rate opportunity)

ESTIMATED IMPACT: Reallocating support toward resubmissions could increase 
overall success rate by 3-4 percentage points without additional resources.

INVESTIGATOR POPULATIONS NEEDING ADDITIONAL SUPPORT:

Priority 1: MID-CAREER INVESTIGATORS
• 124 proposals, only 29.0% success (below average)
• Largest population but underperforming
• May be "stuck in middle" - not eligible for early-career programs, not yet 
  established
INTERVENTION: Create mid-career investigator development program

Priority 2: FIRST-TIME SUBMITTERS
• 23.8% success rate
• Common preventable errors
INTERVENTION: Mandatory pre-submission consultation and training

Priority 3: STRUGGLING DEPARTMENTS (Engineering, Physical Sciences)
• Success rates 11.8 and 12.6 points below average
• Require discipline-specific interventions
INTERVENTION: Targeted workshops and consultation

TIMING PATTERNS AFFECTING SUCCESS:

Submission season analysis:
Q1 (Jan-Mar): 89 proposals, 28.1% success
Q2 (Apr-Jun): 76 proposals, 35.5% success  ← HIGHEST
Q3 (Jul-Sep): 52 proposals, 30.8% success
Q4 (Oct-Dec): 70 proposals, 29.1% success

OBSERVATION: Q2 shows highest success rates. Possible factors:
• Investigators have more time (not teaching-intensive period)
• Less rushed proposals (more development time)
• Sponsor budget cycles may favor spring submissions

INSIGHT: Strategic timing consultation could improve success rates marginally.

================================================================================
6. ACTIONABLE RECOMMENDATIONS
================================================================================

RECOMMENDATION 1: IMPLEMENT STRUCTURED RESUBMISSION SUPPORT PROGRAM
Priority: HIGH | Est. Impact: 15-20 additional awards annually ($7-10M)

SPECIFIC ACTIONS:
✓ Automatic consultation offer within 2 weeks of any proposal decline
✓ Reviewer comment interpretation workshop (monthly, open to all)
✓ Assign dedicated resubmission specialist for complex cases
✓ Create resubmission timeline templates and checklists
✓ Develop "response to reviewers" writing guide
✓ Track resubmission rate as key performance indicator
✓ Target: Increase resubmission rate from 31.2% to 50% within 18 months

RESOURCE REQUIREMENT:
• 0.5 FTE dedicated resubmission support specialist
• Monthly 2-hour workshop facilitation
• Development of supporting materials

ROI ANALYSIS:
Investment: ~$50K annually (0.5 FTE + materials)
Expected return: 15 additional awards × $462K avg = $6.9M annually
ROI: 138:1 return on investment

RECOMMENDATION 2: EXPAND EARLY-CAREER INVESTIGATOR SUPPORT
Priority: HIGH | Est. Impact: Maintain competitive advantage in highest-
performing population

RATIONALE: Early-career investigators are MOST successful (38.2%) and represent 
strong ROI for support investment.

SPECIFIC ACTIONS:
✓ Guarantee intensive proposal support for all first R01/R15/CAREER submissions
✓ Create early-career PI cohort program (peer learning + mentorship)
✓ Develop mock review panel specifically for early-career proposals
✓ Provide seed funding for preliminary data development ($10K grants)
✓ Negotiate department commitments for protected proposal development time

RESOURCE REQUIREMENT:
• Maintain current support levels (do not reduce despite budget pressure)
• Add $100K annual seed funding program
• 0.25 FTE for cohort program coordination

EXPECTED OUTCOME:
Maintain 38% success rate in this population as volume grows

RECOMMENDATION 3: REDESIGN INTENSIVE SUPPORT MODEL
Priority: MEDIUM-HIGH | Est. Impact: More efficient use of limited staff time

RATIONALE: Current intensive support model shows only 2.2 percentage point 
improvement despite 3x time investment. Redesign for higher impact.

CURRENT MODEL PROBLEMS:
• Time-intensive process support (budget spreadsheet formatting, compliance 
  checking)
• Reactive rather than strategic (responding to PI submissions rather than 
  proactive planning)
• Uniform approach regardless of discipline or proposal type

PROPOSED NEW MODEL - "STRATEGIC CONSULTATION" APPROACH:
✓ Shift from process support to content strategy consultation
✓ Front-load support in planning phase (sponsor selection, budget calibration, 
  preliminary data assessment)
✓ Utilize external peer review rather than internal multiple-draft review
✓ Create discipline-specific support tracks
✓ Reserve intensive support for resubmissions (highest ROI)

PILOT IMPLEMENTATION:
• Test new model with Engineering and Physical Sciences (underperforming depts)
• Compare outcomes to control group using traditional model
• Assess after 12 months, refine, scale if successful

RECOMMENDATION 4: TARGETED INTERVENTIONS FOR UNDERPERFORMING COLLEGES
Priority: HIGH for Engineering & Physical Sciences | Est. Impact: 8-12 
additional awards annually

ENGINEERING (19.2% success rate, -11.8 vs average):

Specific Issues Identified:
• Budget requests 36% higher than institutional average
• Resubmission rate only 15.4% vs 31.2% institutional average
• Industry partnerships failing (0% success rate)

Targeted Interventions:
✓ Mandatory budget calibration consultation for proposals >$600K
✓ Resubmission strategy training (partner with peer institution successful 
  Engineering PIs)
✓ Program officer consultation requirement before submission
✓ Industry partnership proposal workshop (address unique challenges of 
  corporate sponsors)
✓ Equipment request justification intensive support

PHYSICAL SCIENCES (18.4% success rate, -12.6 vs average):

[Similar detailed intervention plan]

RESOURCE REQUIREMENT:
• 0.5 FTE embedded support specialist for each college
• Partnership development with successful peer institutions
• Quarterly progress monitoring

EXPECTED OUTCOME:
Increase success rates to within 5 percentage points of institutional average 
within 2 years

RECOMMENDATION 5: BUDGET CALIBRATION TRAINING PROGRAM
Priority: MEDIUM | Est. Impact: 5-8 additional awards annually

RATIONALE: Budget size strongly correlates with success; investigators often 
lack strategic budget planning knowledge.

PROGRAM COMPONENTS:
✓ Sponsor-specific optimal budget range guidance
✓ Competitive landscape analysis (what funded proposals in your field typically 
  cost)
✓ "Rightsizing" consultation: maximum achievable scope within optimal budget 
  range
✓ Justification strategy for unavoidable large-budget proposals
✓ Cost-sharing implications and strategy

DELIVERY FORMAT:
• Quarterly 90-minute interactive workshop
• One-on-one consultation for proposals >$750K
• Written guidance document with sponsor-specific recommendations
• Integration into proposal planning consultations

RESOURCE REQUIREMENT:
• Workshop development and delivery (use existing staff)
• Minimal additional resources

EXPECTED OUTCOME:
• Increase proportion of proposals in optimal budget ranges by 15%
• Reduce rejection rate due to "overambitious budget" reviewer comments

================================================================================
IMPLEMENTATION TIMELINE & PRIORITIES
================================================================================

IMMEDIATE (Months 1-3):
☑ Launch resubmission support program (Recommendation 1)
☑ Develop budget calibration training (Recommendation 5)
☑ Begin Engineering/Physical Sciences needs assessment (Recommendation 4)

SHORT-TERM (Months 4-9):
☑ Pilot redesigned intensive support model (Recommendation 3)
☑ Implement Engineering-specific interventions (Recommendation 4)
☑ Expand early-career investigator seed funding (Recommendation 2)

MEDIUM-TERM (Months 10-18):
☑ Assess pilot outcomes and refine approaches
☑ Scale successful interventions across institution
☑ Conduct follow-up analysis to measure impact

ONGOING:
☑ Quarterly success rate monitoring by department and sponsor
☑ Annual comprehensive portfolio analysis
☑ Continuous refinement based on outcomes

================================================================================
REPORT LIMITATIONS & CONSIDERATIONS
================================================================================

DATA LIMITATIONS:
• Analysis covers 18-month period; longer timeframes may reveal different patterns
• Some small sample sizes (foundations, certain departments) limit statistical 
  confidence
• Success/failure reasons based on limited reviewer feedback where available
• Does not account for proposal quality (unmeasurable variable)

CONFOUNDING FACTORS NOT CAPTURED:
• PI research productivity and reputation (impacts success independent of 
  support)
• Availability of institutional resources (facilities, equipment)
• Timing of submissions relative to sponsor funding cycles
• External factors (overall funding climate, policy changes)

RECOMMENDED ADDITIONAL ANALYSIS:
• Qualitative interviews with high-performing and struggling PIs
• Deep-dive analysis of reviewer comments (where available)
• Comparison with peer institutional benchmarks
• Cost-benefit analysis of proposed interventions

================================================================================
CONCLUSION
================================================================================

The institution's 31.0% proposal success rate represents solid performance, with 
notable strengths in early-career investigator support and resubmission success. 
However, significant opportunities exist to improve overall competitiveness 
through strategic reallocation of support resources, targeted interventions for 
underperforming units, and systematic resubmission support infrastructure.

Priority actions with highest impact:
1. Implement resubmission support program (est. $7-10M additional funding)
2. Targeted support for Engineering and Physical Sciences
3. Maintain and expand early-career investigator programs

These evidence-based recommendations position the institution to increase annual 
research awards by an estimated 15-25% ($6-10M) within 24 months through more 
strategic deployment of existing resources.

================================================================================

⚠️ VALIDATION & NEXT STEPS:
This analysis should be:
1. Validated by institutional research/IR office for data accuracy
2. Reviewed by academic leadership for strategic alignment
3. Vetted by research administrators for operational feasibility
4. Assessed by finance for resource availability
5. Presented to Faculty Senate Research Committee for faculty input

Do not implement recommendations without appropriate stakeholder consultation 
and leadership approval.
```

**Caveats:**
- ⚠️ **Correlation vs Causation:** AI identifies patterns but cannot definitively establish causal relationships
- ⚠️ **Data Quality:** Analysis quality depends on completeness and accuracy of input data
- ⚠️ **Sample Size:** Some findings may be based on small samples with limited statistical power
- ⚠️ **Unmeasured Variables:** Many factors affecting success (PI reputation, proposal quality) cannot be quantified
- ⚠️ **Institutional Context:** Recommendations may not account for specific institutional constraints or culture
- ⚠️ **Implementation Complexity:** ROI estimates don't account for change management challenges

**Validation Checklist:**
- [ ] Verify data accuracy with institutional research office
- [ ] Confirm statistical significance of identified patterns
- [ ] Validate budget figures and financial calculations
- [ ] Cross-reference findings with qualitative PI feedback
- [ ] Assess recommendations for operational feasibility
- [ ] Review resource requirements with finance office
- [ ] Benchmark findings against peer institutions if possible
- [ ] Consult with academic leadership before finalizing recommendations
- [ ] Identify any sensitive findings requiring careful communication
- [ ] Plan change management strategy for implementing recommendations

---

**Created:** 02/17/2026. (C. Lizárraga) <br>
**Last Updated:** 02/17/2026 (C. Lizárraga).  <br>

**Feedback:** Please share your experiences using these prompts with _clizarraga @ arizona.edu_ to inform continuous improvement of this library.

_**DISCLAIMER:** **Claude AI** Assisted development of Learning Materials._


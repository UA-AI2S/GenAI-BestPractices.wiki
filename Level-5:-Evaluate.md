<img src="https://github.com/UA-AI2S/GenAI-BestPractices/blob/main/images/Level5.png?raw=true" width=900>

### PROMPT 5A: Microsoft Copilot - Proposal Competitiveness Assessment

**Intent:** Provide comprehensive evaluation of a proposal's competitive positioning before submission, identifying strengths, weaknesses, and improvement opportunities.

**When to Use:** During final proposal review when you need to give PI honest assessment of competitiveness and strategic guidance on whether/how to proceed.

**Prompt Template:**

```
CONTEXT: I am conducting final pre-submission review of a [SPONSOR] [MECHANISM] 
proposal from [PI NAME/CAREER STAGE]. The PI is seeking an honest assessment of 
the proposal's competitive positioning and whether submission is recommended or 
if additional work would strengthen competitiveness. This is a high-stakes 
evaluation that will inform the PI's submission decision.

ROLE: You are a senior research administrator with 20+ years of experience 
evaluating proposal competitiveness across multiple disciplines and sponsors. 
You understand review criteria, competitive landscapes, and can provide tough-
but-fair assessments that help investigators succeed.

PROPOSAL INFORMATION:
- Sponsor: [e.g., "National Institutes of Health"]
- Mechanism: [e.g., "R01 Research Project Grant"]
- Program: [e.g., "Cancer Biology"]
- PI: [Name, Career Stage, Track Record - e.g., "Dr. Smith, mid-career, 2 prior 
  R01s"]
- Budget: $[amount] over [years]
- Submission Deadline: [Date] ([Days remaining])

PROPOSAL MATERIALS PROVIDED:
[PASTE key sections OR summarize what you've received]
- Abstract/Specific Aims (include text or summary)
- Key preliminary data described (include or summarize)
- Team composition and expertise
- Budget overview
- Any prior reviewer feedback if resubmission

ADDITIONAL CONTEXT:
- Competition level in this program: [High/Medium/Low if known]
- Recent funding trends: [Any relevant information]
- PI's concerns or questions: [What PI specifically wants evaluated]

ACTION: Provide comprehensive competitive assessment addressing:

1. OVERALL COMPETITIVENESS RATING:
   - Rate as: Highly Competitive / Competitive / Marginally Competitive / Not 
     Currently Competitive
   - Provide clear rationale for rating
   - Compare to typical funded proposals in this program

2. STRENGTHS ANALYSIS:
   - Identify 3-5 strongest competitive elements
   - Explain WHY each is a strength from reviewer perspective
   - Note how these align with sponsor priorities

3. WEAKNESSES/VULNERABILITIES:
   - Identify 3-5 elements that reviewers likely to critique
   - Rate severity: Critical / Significant / Moderate / Minor
   - For each weakness, assess: addressable before deadline vs. requires 
     fundamental redesign

4. PRELIMINARY DATA ASSESSMENT:
   - Is preliminary data sufficient for this mechanism?
   - Are data compelling and directly support proposed aims?
   - What additional data would strengthen (if any)?

5. BUDGET EVALUATION:
   - Is budget appropriate for proposed scope?
   - Are any line items likely to raise reviewer concerns?
   - Is budget competitive within typical range for this program?

6. TEAM ASSESSMENT:
   - Does team have requisite expertise?
   - Are any gaps in expertise that reviewers will notice?
   - Are collaborations appropriate and well-justified?

7. REVIEWER PERSPECTIVE ANALYSIS:
   - What will reviewers most value about this proposal?
   - What concerns will reviewers raise?
   - How does this compare to competing proposals likely in this panel?

8. STRATEGIC RECOMMENDATION:
   Choose ONE of the following with detailed justification:
   
   A) SUBMIT AS PLANNED
      - Proposal is competitive for this deadline
      - Risk/benefit analysis favors submission
      - Specific advice for maximizing success
   
   B) SUBMIT WITH REVISIONS
      - Proposal can be made competitive with specific changes
      - List specific revisions required (with time estimates)
      - Prioritize: must-fix vs. should-fix vs. nice-to-have
   
   C) DELAY SUBMISSION
      - Fundamental issues require more time to address
      - Specify what needs strengthening
      - Recommend timeline for resubmission (next cycle, 6 months, 1 year)
   
   D) REDIRECT TO DIFFERENT MECHANISM/SPONSOR
      - This mechanism/sponsor not optimal fit
      - Suggest alternative that better matches proposal

9. IF SUBMITTING: Success Optimization Guidance
   - Top 3 actions in remaining time
   - Potential deal-breakers to absolutely address
   - Language/framing suggestions

10. IF DELAYING: Strengthening Strategy
    - Specific gaps to address
    - Timeline and milestones
    - Resources/support needed

FORMAT: Structured assessment document suitable for discussion with PI. Use 
professional but direct language - this is a candid assessment, not a 
diplomatic document. Be specific with examples.

TONE: Respectful but honest. Your job is to help PI succeed, which may mean 
delivering difficult news about current competitiveness. Balance criticism with 
constructive guidance.

TARGET AUDIENCE: Principal Investigator who needs honest assessment to make 
informed submission decision.

CRITICAL REQUIREMENT: Your recommendation must be defensible and based on 
specific observable elements of the proposal. Avoid generic feedback - provide 
actionable, specific guidance.
```

**Expected Output Example:**

```
================================================================================
COMPETITIVE ASSESSMENT: NIH R01 Research Grant Proposal
PI: Dr. Sarah Johnson | Deadline: 45 days
================================================================================

EVALUATOR: [Your name], Senior Research Administrator
DATE: [Date]
CONFIDENTIAL ASSESSMENT FOR PI STRATEGIC DECISION-MAKING

================================================================================
1. OVERALL COMPETITIVENESS RATING
================================================================================

RATING: ★★★☆☆ COMPETITIVE (with reservations)

RATIONALE:
This proposal has several strong elements that should be favorably reviewed, 
particularly the innovative application of CRISPR screening to autophagy 
regulation and your preliminary data showing unexpected selectivity in cargo 
recognition. However, two significant concerns limit current competitiveness:

1) CRITICAL CONCERN: Specific Aim 3 lacks sufficient preliminary data and 
appears overambitious for the proposed timeline (constitutes 40% of budget but 
has minimal supporting data).

2) SIGNIFICANT CONCERN: Budget requests $625K/year, which is 27% above typical 
R01 funding in your study section ($492K average per REPORTER database). 
Without proportional justification, reviewers likely to view as "overambitious 
budget."

COMPARISON TO FUNDED PROPOSALS:
Strengths align with recently funded work in this area: innovative methodology, 
strong preliminary data for Aims 1-2, appropriate expertise. Weaknesses 
(undercooked Aim 3, high budget) are common reasons for "scored but not funded" 
outcomes in this study section.

PROBABILITY ASSESSMENT (my professional judgment):
• As currently written: 25-35% probability of funding
• With recommended revisions: 45-55% probability of funding
• With comprehensive strengthening (6-month delay): 60-70% probability

BOTTOM LINE: Competitive enough to submit if deadline pressure requires it, but 
meaningful improvements are possible within 45 days that could shift from 
"borderline" to "strong candidate for funding."

================================================================================
2. STRENGTHS ANALYSIS
================================================================================

STRENGTH #1: INNOVATIVE METHODOLOGY (★★★★★ Exceptional)

Your application of high-throughput CRISPR screening to dissect cargo-specific 
autophagy is genuinely innovative. Review of recent literature (PubMed search, 
last 24 months) shows only 3 papers using this approach in autophagy field, and 
none in the specific cargo context you're targeting.

WHY REVIEWERS WILL VALUE THIS:
• Addresses a significant knowledge gap in the field (how cargo selectivity is 
  determined)
• Methodology is cutting-edge and appropriate for the question
• Positions you as technical leader bringing new approaches to established field

SPONSOR ALIGNMENT: NIH Notice NOT-GM-24-015 specifically identified "innovative 
approaches to autophagy regulation" as high priority. Your proposal directly 
addresses this.

STRENGTH #2: COMPELLING PRELIMINARY DATA (Aims 1 & 2) (★★★★☆ Strong)

Figure 2 preliminary data showing differential selectivity of ATG8 family 
members for protein aggregates vs damaged mitochondria is particularly 
compelling. The quantitative analysis (3 biological replicates, appropriate 
statistics) demonstrates:
• Phenomenon is robust and reproducible
• You have technical capability to execute proposed experiments
• Foundation exists for hypothesis-driven investigation

WHY REVIEWERS WILL VALUE THIS:
• Preliminary data directly supports your central hypothesis
• Quality of data (proper controls, quantification, statistics) inspires 
  confidence
• Demonstrates you're not starting from scratch - already have traction

REVIEWER PERSPECTIVE: Study sections heavily weight preliminary data. Aims 1-2 
are well-supported; this is your proposal's strongest asset.

STRENGTH #3: EXPERT TEAM WITH APPROPRIATE EXPERTISE (★★★★☆ Strong)

Your expertise in autophagy mechanisms + Dr. Chen's CRISPR screening expertise + 
Dr. Rodriguez's structural biology capabilities create a well-rounded team with 
all necessary skills.

WHY REVIEWERS WILL VALUE THIS:
• No obvious expertise gaps
• Each collaborator brings distinct, essential capability
• Letters of support indicate genuine engagement (not just nominal participation)
• Track record of successful collaborations (3 co-authored papers)

VERIFICATION: I checked each collaborator's recent publications - all are 
active researchers with relevant recent papers. This is not a "dead weight" team.

STRENGTH #4: CLEAR MECHANISTIC FOCUS (★★★★☆ Strong)

Your proposal targets a specific mechanistic question (how ATG8 family members 
discriminate between cargo types) rather than broad descriptive aims. This focus 
is increasingly valued by study sections.

WHY REVIEWERS WILL VALUE THIS:
• Clear hypothesis that can be definitively tested
• Specific aims logically build on each other
• Success criteria are well-defined (not just "explore" or "characterize")

NIH STRATEGIC PLAN ALIGNMENT: Mechanistic understanding emphasis in current NIH 
strategic plan for basic research.

STRENGTH #5: APPROPRIATE ANIMAL MODEL JUSTIFICATION (★★★☆☆ Good)

Your mouse model selection (ATG8 family knockout lines) is well-justified for 
in vivo validation. You've anticipated the "why not use cell culture only?" 
question.

WHY REVIEWERS WILL VALUE THIS:
• Demonstrates translational thinking
• Justification for vertebrate animal use is clear
• Humane endpoint considerations properly addressed

================================================================================
3. WEAKNESSES/VULNERABILITIES
================================================================================

WEAKNESS #1: AIM 3 UNDERDEVELOPED (★★★★★ CRITICAL - Must Address)

SPECIFIC ISSUES:
• Aim 3 proposes structural determination of ATG8-cargo complexes but provides 
  ZERO preliminary crystallization data
• Budget allocates $250K over 5 years for crystallography but doesn't address 
  known difficulty crystallizing these complexes (literature shows 4 failed 
  attempts)
• No alternative structural approach if crystallography fails (cryo-EM? NMR?)
• Timeline shows structural work beginning Year 1, but Aims 1-2 need to be 
  completed first to identify relevant complexes

REVIEWER LIKELY CONCERNS:
"The structural component is premature. Authors should focus on functional 
characterization (Aims 1-2) and defer structural work to a future proposal once 
specific complexes are identified and validated."

"No preliminary data supports feasibility of crystallographic approach. Given 
published failures in similar systems, alternative strategies should be included."

SEVERITY RATING: CRITICAL
This is likely to be primary criticism in multiple reviews. Could shift score 
from fundable to unfundable range.

ADDRESSABLE BEFORE DEADLINE?
PARTIALLY - In 45 days you cannot generate crystallization data, BUT you can:
• Reframe Aim 3 as "exploratory/high-risk/high-reward" component (reduces 
  expectations)
• Include alternative structural approaches (cryo-EM, hydrogen-deuterium 
  exchange mass spec, crosslinking MS)
• Adjust timeline to show structural work contingent on Aims 1-2 success
• Reduce budget allocation to Aim 3 (demonstrate this is bonus objective, not 
  primary deliverable)
• Add consultant with structural expertise to team

RECOMMENDATION: If keeping Aim 3, implement ALL the above changes. Alternative: 
Remove Aim 3 entirely, reduce budget to $475K/year, strengthen Aims 1-2 with 
additional experiments. (Honestly, this second option makes proposal MORE 
competitive.)

WEAKNESS #2: BUDGET ABOVE COMPETITIVE RANGE (★★★★☆ SIGNIFICANT)

SPECIFIC ISSUES:
• Requesting $625K/year direct costs
• Study section typical funding: $450-$520K/year (per NIH REPORTER analysis)
• Your budget is 27% above section average
• Justification doesn't adequately explain why this project requires premium 
  budget

BUDGET BREAKDOWN CONCERNS:
• Two postdocs at 100% effort each ($145K total) - reviewers will question if 
  both necessary
• $75K/year for CRISPR screening core (appropriate but expensive)
• $80K for crystallography (Aim 3 weakness carries through to budget)

REVIEWER LIKELY CONCERNS:
"Budget appears inflated. Two full-time postdocs for these aims seems excessive. 
Crystallography component is premature and costly."

"PI should demonstrate why this project requires premium budget compared to 
similar funded proposals."

SEVERITY RATING: SIGNIFICANT
Budget concerns alone rarely sink proposals, but combined with Aim 3 weakness, 
creates pattern of "overambitious/overreaching."

ADDRESSABLE BEFORE DEADLINE?
YES - FULLY addressable with budget reduction:
• Reduce Postdoc #2 to 75% effort (still adequate for proposed work): -$18K/year
• Remove/reduce crystallography budget (if Aim 3 reframed): -$50K/year
• Negotiate CRISPR core discount for multi-year commitment: -$10K/year
• REVISED BUDGET: $547K/year (9% reduction, within competitive range)

RECOMMENDATION: Reduce budget to $525-$550K range. This demonstrates fiscal 
responsibility and eliminates easy critique.

WEAKNESS #3: SIGNIFICANCE SECTION UNDERSELLS IMPACT (★★★☆☆ MODERATE)

SPECIFIC ISSUES:
• Current significance section focuses heavily on "knowledge gap" but 
  underdevelops translational potential
• Only one paragraph (0.5 pages of 15-page proposal) discusses disease relevance
• For an R01, reviewers expect clearer articulation of how mechanistic 
  understanding advances therapeutic/diagnostic possibilities

MISSED OPPORTUNITIES:
• Autophagy dysregulation in neurodegenerative diseases (highly fundable area)
• Cancer therapeutic implications (selective autophagy manipulation)
• Aging biology connections (emerging NIH priority)

REVIEWER LIKELY CONCERNS:
"While mechanistically interesting, the proposal doesn't articulate clear path 
from understanding to application."

"Significance would be strengthened by more explicit discussion of disease 
relevance."

SEVERITY RATING: MODERATE
Won't sink proposal, but limits enthusiasm. Difference between score of 25 
(fundable) and 35 (not funded).

ADDRESSABLE BEFORE DEADLINE?
YES - EASILY addressable through rewriting:
• Expand disease relevance section to 1.5 pages
• Add specific examples: Huntington's (protein aggregates), Parkinson's 
  (mitochondrial damage), both directly related to your cargo systems
• Include 1-2 sentences per aim connecting findings to disease mechanism
• Add sentence to abstract emphasizing translational potential

RECOMMENDATION: Rewrite significance section with disease-focus lens. Time 
investment: ~8 hours. Impact: Could improve score by 5-10 points.

WEAKNESS #4: INCLUSION ENROLLMENT PLAN BOILERPLATE (★★☆☆☆ MINOR)

SPECIFIC ISSUE:
Your Inclusion Enrollment Plan section uses generic language that appears 
templated. For proposal using vertebrate animals, this should discuss enrollment 
(statistical power) rather than human subjects diversity.

SEVERITY RATING: MINOR
Unlikely to affect score significantly, but suggests proposal wasn't carefully 
proofread.

ADDRESSABLE BEFORE DEADLINE?
YES - 30 minutes to rewrite appropriately for animal model proposal.

WEAKNESS #5: LIMITED DISCUSSION OF ALTERNATIVE INTERPRETATIONS (★★☆☆☆ MINOR)

SPECIFIC ISSUE:
Your hypothesis that selectivity is determined by ATG8-cargo binding affinity is 
reasonable, but proposal doesn't discuss alternative mechanisms (avidity effects, 
kinetic vs thermodynamic control, scaffold proteins).

REVIEWER LIKELY CONCERNS:
"Proposal would be strengthened by considering alternative mechanistic models."

SEVERITY RATING: MINOR
Unlikely to significantly affect scoring, but could be mentioned in critiques.

ADDRESSABLE BEFORE DEADLINE?
YES - Add 1 paragraph to Research Strategy discussing alternatives and how 
proposed experiments distinguish between models. Time: 2 hours.

================================================================================
4. PRELIMINARY DATA ASSESSMENT
================================================================================

OVERALL: ★★★★☆ STRONG (for Aims 1-2) | ★☆☆☆☆ WEAK (for Aim 3)

AIMS 1-2 PRELIMINARY DATA:
EXCELLENT - Your Figure 2 data is publication-quality and directly supports:
• ATG8 family members show differential cargo selectivity (core hypothesis)
• Your lab has technical capability to perform proposed experiments
• Phenomenon is robust (3 biological replicates, appropriate statistics)

This level of preliminary data is typical for successfully funded R01s in your 
study section.

AIM 3 PRELIMINARY DATA:
INSUFFICIENT - No crystallization data, no evidence of protein expression at 
levels needed for structural work, no preliminary cryo-EM data.

For structural aim, typical expectation would be:
• Evidence proteins express and purify
• Preliminary crystallization screening OR cryo-EM grid screening
• Some indication structural approach is feasible

ADDITIONAL DATA TO STRENGTHEN (if time permits):
1. One additional in vivo validation experiment (mouse model preliminary data) 
   would elevate Aim 2 from "strong" to "exceptional" - but not essential
2. If keeping Aim 3, protein expression/purification data is minimum requirement
3. Additional timepoints in your functional assays would address potential 
   kinetics questions

BOTTOM LINE: Preliminary data is major strength for 65% of proposal (Aims 1-2) 
but critical weakness for 35% (Aim 3). This creates overall "uneven" impression.

================================================================================
5. BUDGET EVALUATION
================================================================================

OVERALL ASSESSMENT: ★★☆☆☆ ABOVE COMPETITIVE RANGE

REQUESTED: $625,000/year direct costs × 5 years = $3,125,000 total

COMPETITIVE RANGE FOR THIS MECHANISM/STUDY SECTION:
• Typical R01 in Cell Biology study section: $450-$520K/year
• Your request: 20-39% above typical range
• Requires strong justification (currently lacking)

LINE-ITEM ANALYSIS:

PERSONNEL ($290K/year):
✓ PI (3 calendar months): Appropriate
✓ Postdoc #1 (100% effort): Justified for primary experimental work
⚠️ Postdoc #2 (100% effort): QUESTIONABLE - Could be reduced to 75% effort
  Reviewer concern: "Are two full-time postdocs necessary?"
  Your justification: High-throughput screening requires dedicated personnel
  Verdict: Defensible but will be questioned. Consider 75% to remove doubt.

✓ Technician (50% effort): Appropriate for mouse colony maintenance

EQUIPMENT ($48K total, Year 1 only):
⚠️ Flow cytometer upgrade ($35K): QUESTIONABLE
  You have access to flow core facility. Why departmental upgrade needed?
  Justification weak: "Would improve efficiency"
  Reviewer response: "Core facilities exist for this purpose"
  RECOMMENDATION: Remove or provide much stronger justification (e.g., "Wait 
  times at core average 3 weeks, would delay experiments significantly")

SUPPLIES ($158K/year average):
✓ General lab supplies ($45K/year): Reasonable
✓ CRISPR screening costs ($75K/year): Appropriate (verified with core facility 
  rate sheet)
⚠️ Crystallography supplies ($30K/year): Premature given lack of preliminary 
  data
⚠️ Mouse costs ($45K/year): Seems high - verify per-mouse costs and total animal 
  numbers match Vertebrate Animals section

OTHER COSTS:
✓ Core facility fees ($60K/year): Documented and appropriate
✓ Publication costs ($8K/year): Reasonable
✓ Travel ($12K/year): Appropriate (2 conferences/year for PI + postdocs)

BUDGET REDUCTION RECOMMENDATIONS:
To reach competitive range ($525-550K/year):
1. Reduce Postdoc #2 to 75% effort: -$18K/year
2. Remove flow cytometer equipment request: -$35K (total, Year 1)
3. Reduce crystallography budget (if Aim 3 reframed): -$30K/year
4. Verify mouse costs and adjust if inflated: potential -$10K/year
TOTAL REDUCTION: ~$60-75K/year → brings to $550-565K/year range

ALTERNATIVE: If strongly believe full budget necessary, add 2-page budget 
justification appendix directly addressing "why premium budget required" 
question.

================================================================================
6. TEAM ASSESSMENT
================================================================================

OVERALL: ★★★★☆ STRONG TEAM WITH APPROPRIATE EXPERTISE

PRIMARY PI (Dr. Sarah Johnson):
✓ Strong track record: 2 prior R01s (both successfully renewed)
✓ Expertise in autophagy mechanisms: 15 relevant publications, 3 as senior author 
  in last 3 years
✓ No obvious biosket

ch red flags: Active researcher, well-cited work
✓ Preliminary data demonstrates technical capability

VERDICT: Strong PI with appropriate expertise and track record

COLLABORATOR #1 (Dr. Michael Chen - CRISPR Screening):
✓ Genuine expert: Established CRISPR screening core facility at [Institution]
✓ Letter of support indicates real engagement: Specific paragraph describing his 
  role, timeline commitments
✓ Recent relevant publications: 2 papers on autophagy CRISPR screens in last 2 
  years
✓ Track record with you: 3 co-authored papers demonstrates established 
  collaboration

CONCERN: ⚠️ Effort level: Letter states "up to 1 calendar month per year" - is 
this sufficient for scope of screening work proposed?
RECOMMENDATION: Verify with Dr. Chen that 1 month adequate; if not, adjust 
letter and budget

COLLABORATOR #2 (Dr. Elena Rodriguez - Structural Biology):
⚠️ CONCERNS ABOUT THIS COLLABORATOR:
• Expertise is real (expert crystallographer)
• BUT: Letter of support is generic ("I am pleased to provide structural 
  expertise")
• No specific commitments or timeline
• No mention of preliminary crystallization attempts
• Recent publication record shows shift away from membrane protein 
  crystallography (your targets)

VERDICT: This feels like a "check-the-box" collaboration rather than genuine 
engaged partnership.

REVIEWER LIKELY CONCERN: "Structural collaborator's letter suggests superficial 
involvement. Given challenges of membrane protein crystallography, more 
substantive engagement needed."

RECOMMENDATION: 
Option A: Get revised letter from Dr. Rodriguez with specific commitments
Option B: Identify alternative structural biologist with more engaged support
Option C: Remove structural aim entirely (my preference)

POSTDOCTORAL RESEARCHERS:
✓ You have strong track record of postdoc training (5 former postdocs, all now 
  in faculty or industry positions)
✓ Recruitment plan is realistic (describe posting strategy, timeline)
✓ Training plan includes clear development milestones

MISSING EXPERTISE?
⚠️ POTENTIAL GAP: If Aim 3 proceeds, need mass spectrometry expertise for 
protein-protein interaction studies
• Currently rely on "available core facilities"
• Would be stronger to have MS expert as collaborator/consultant
• Not critical if Aim 3 removed/reduced

OVERALL VERDICT:
Core team (you + Dr. Chen) is strong and appropriate. Dr. Rodriguez collaboration 
appears weak and undermines Aim 3 credibility. Either strengthen this 
collaboration or remove structural aim.

================================================================================
7. REVIEWER PERSPECTIVE ANALYSIS
================================================================================

WHAT WILL REVIEWERS MOST VALUE:

★★★★★ INNOVATIVE APPROACH
"This proposal brings cutting-edge CRISPR screening methodology to important 
question about autophagy cargo selectivity. Approach is technically sophisticated 
and appropriately applied."

★★★★★ STRONG PRELIMINARY DATA (Aims 1-2)
"Preliminary data are compelling and demonstrate clear feasibility. The 
differential selectivity shown in Figure 2 is particularly interesting and 
supports the proposed hypothesis."

★★★★☆ CLEAR MECHANISTIC FOCUS
"This is hypothesis-driven mechanistic research at its best. Specific aims are 
focused and build logically."

★★★★☆ APPROPRIATE EXPERTISE
"PI has strong track record in autophagy research with necessary technical 
capabilities. Collaboration with CRISPR screening expert is well-justified."

WHAT CONCERNS WILL REVIEWERS RAISE:

★★★★★ AIM 3 FEASIBILITY
"Structural component is premature and lacks supporting preliminary data. Given 
known challenges crystallizing ATG8-cargo complexes, this aim appears 
overambitious."

★★★★☆ BUDGET JUSTIFICATION
"Budget is above typical range for this study section. Two full-time postdocs 
and crystallography costs not adequately justified given scope of work."

★★★☆☆ TRANSLATIONAL IMPACT
"While mechanistically interesting, proposal could better articulate disease 
relevance and translational potential."

★★☆☆☆ STRUCTURAL COLLABORATION DEPTH
"Letter from structural biology collaborator lacks specificity and suggests 
superficial engagement."

COMPETITIVE LANDSCAPE CONTEXT:

This study section (Cellular Mechanisms in Aging and Development - CMAD) is:
• MODERATELY COMPETITIVE: ~18% of proposals score in fundable range
• Typical funded proposals score 20-30 (percentile ranking)
• Values: Mechanistic rigor, strong preliminary data, innovative methodology
• Recent trends: Increased emphasis on disease relevance, structural/systems 
  approaches

COMPARISON TO COMPETING PROPOSALS:
Based on recently funded R01s in this study section, your proposal:
✓ Matches or exceeds: Innovation, preliminary data quality (Aims 1-2), team 
  expertise
⚠️ Falls short: Budget appropriateness, structural aim development
⚠️ On par: Significance/impact articulation

PREDICTED SCORE RANGE:
• Current version: Score 30-35 (borderline/unfundable)
• With recommended revisions: Score 25-30 (fundable range)
• With comprehensive strengthening: Score 20-25 (highly competitive)

================================================================================
8. STRATEGIC RECOMMENDATION
================================================================================

RECOMMENDED PATH: ★ B) SUBMIT WITH REVISIONS ★

RATIONALE:
Your proposal has strong foundation (innovative approach, solid preliminary data 
for 2/3 of aims, appropriate expertise) but critical weaknesses prevent current 
version from being competitive. However, most significant issues ARE addressable 
within 45-day deadline.

RISK-BENEFIT ANALYSIS:

SUBMIT NOW (without revisions):
• Probability of funding: 25-35%
• Risk: Weak reviews become part of permanent record, harder to overcome in 
  resubmission
• Benefit: No delay in submission timeline

SUBMIT WITH REVISIONS (recommended):
• Probability of funding: 45-55% (if ALL critical revisions completed)
• Risk: Tight timeline creates execution pressure
• Benefit: Substantially stronger proposal, better review outcomes
• Timeline: Achievable within 45 days (estimated 80-100 hours total work)

DELAY TO NEXT CYCLE (6 months):
• Probability of funding: 60-70% (if comprehensive strengthening pursued)
• Risk: 6-month delay in potential funding, opportunity costs
• Benefit: Generate Aim 3 preliminary data, fully optimize all sections
• Timeline: More comfortable but potentially unnecessary given strong Aims 1-2 
  foundation

MY RECOMMENDATION: Path B (Submit with Revisions)
You have strong enough foundation that waiting 6 months for preliminary data is 
not necessary. However, current version has too many readily-addressable 
weaknesses to submit without changes.

The key decision point: Can you commit to 80-100 hours of focused revision work 
over next 45 days?

If YES → Implement all critical revisions and submit
If NO → Consider either submitting as-is (accepting lower success probability) 
or delaying to next cycle

================================================================================
9. SUCCESS OPTIMIZATION GUIDANCE (If Submitting This Cycle)
================================================================================

CRITICAL PATH - MUST COMPLETE (20-25 hours):

PRIORITY #1: ADDRESS AIM 3 WEAKNESS (8 hours)
DECISION POINT: Remove Aim 3 entirely vs Reframe as exploratory?

OPTION A (RECOMMENDED): Remove Aim 3, Reduce Budget
• Delete structural aim entirely
• Strengthen Aims 1-2 with experiments currently in Aim 3
• Reduce budget to $475K/year
• Rewrite abstract and specific aims
TIME: 8 hours
IMPACT: Eliminates primary weakness, improves budget competitiveness

OPTION B: Reframe Aim 3 as High-Risk/High-Reward
• Add "Exploratory" to Aim 3 title
• Include alternative structural approaches (cryo-EM, HDX-MS, crosslinking MS)
• Add structural biology consultant to team (get real letter of support)
• Reduce Aim 3 budget by 50%
• Clearly state this is contingent on Aims 1-2 success
TIME: 10 hours
IMPACT: Reduces but doesn't eliminate weakness

MY RECOMMENDATION: Option A (Remove Aim 3)
Rationale: Your Aims 1-2 are strong enough to carry a competitive R01. Aim 3 
creates more problems than it solves. Focus on what you do best.

PRIORITY #2: REDUCE BUDGET TO COMPETITIVE RANGE (3 hours)
SPECIFIC ACTIONS:
□ Reduce Postdoc #2 effort to 75% → Update budget + justification
□ Remove flow cytometer equipment → Update budget + justification
□ If Option A above: Remove crystallography costs → Update budget + justification
□ Verify and adjust mouse costs if needed → Update Vertebrate Animals section
TARGET BUDGET: $525-550K/year
TIME: 3 hours (budget spreadsheet + justification rewrite)

PRIORITY #3: ENHANCE SIGNIFICANCE/DISEASE RELEVANCE (6 hours)
SPECIFIC ACTIONS:
□ Expand disease relevance section from 0.5 to 1.5 pages
□ Add specific Huntington's/Parkinson's connections to cargo systems
□ Include translational potential statements in each Specific Aim
□ Revise abstract to emphasize clinical relevance
□ Add 1-2 disease-related references
TIME: 6 hours
EXPECTED IMPACT: Improve significance score by 5-10 points

PRIORITY #4: FINAL PROOFREAD AND CONSISTENCY CHECK (3 hours)
□ Fix Inclusion Enrollment section (currently boilerplate for wrong study type)
□ Ensure abstract, specific aims, and research strategy tell consistent story
□ Verify all references cited are in bibliography
□ Check that budget justification matches budget spreadsheet
□ Spell-check, grammar-check
TIME: 3 hours

TOTAL CRITICAL PATH TIME: 20-25 hours over 45 days = ~3 hours/week
FEASIBILITY: Highly achievable if prioritized

HIGH-IMPACT OPTIONAL IMPROVEMENTS (if time permits):

OPTIONAL #1: Add Alternative Interpretations Discussion (2 hours)
Add 1-2 paragraphs discussing alternative mechanistic models and how proposed 
experiments distinguish between them. Addresses minor reviewer concern about 
alternative hypotheses.

OPTIONAL #2: Strengthen Dr. Rodriguez Letter or Replace Collaborator (4 hours)
Work with Dr. Rodriguez to provide more specific, engaged letter OR identify 
alternative structural biology collaborator. Only necessary if keeping Aim 3.

OPTIONAL #3: Add One Mouse Model Preliminary Data Experiment (40 hours lab + 
3 hours writing)
If your lab has capacity, one in vivo validation experiment would elevate Aim 2 
significantly. NOT essential but would strengthen already-strong aim.

DEAL-BREAKERS TO ABSOLUTELY ADDRESS:

These will sink proposal if not fixed:
❌ Aim 3 must be removed OR substantially reframed with alternatives - current 
version not viable
❌ Budget must be reduced to competitive range - $625K/year will be criticized
❌ Dr. Rodriguez letter must be improved OR Aim 3 removed - current letter 
undermines credibility

If these three items not addressed, recommendation changes to "DELAY SUBMISSION"

SUBMISSION TIMELINE:
• Week 1 (Days 1-7): Make Aim 3 decision, begin revisions
• Week 2-3 (Days 8-21): Complete critical path revisions
• Week 4-5 (Days 22-35): Optional improvements if time permits
• Week 6 (Days 36-42): Final proofread, internal review
• Days 43-45: Final assembly, institutional approvals, submission

SUPPORT NEEDED:
• 1 hour consultation with me after Aim 3 decision (review revised specific aims)
• Request peer review from colleague after completing revisions (Day 28)
• Schedule mock review panel presentation if possible (Day 30)

================================================================================
10. IF DELAYING: STRENGTHENING STRATEGY
================================================================================

If you decide timeline too tight for adequate revisions, or if you want to 
pursue comprehensive strengthening for next cycle (Feb 2026), here's the roadmap:

TIMELINE: NEXT 6 MONTHS (Submit Feb 2026)

MONTH 1-2: STRATEGIC REDESIGN
□ DECISION: Aim 3 removal vs comprehensive Aim 3 development
□ If keeping Aim 3: Prioritize generating preliminary structural data
  → Protein expression and purification of at least one ATG8-cargo complex
  → Preliminary crystallization screening OR cryo-EM grid preparation
  → Consider thermal shift assays to validate complex formation
□ Complete all budget adjustments
□ Rewrite significance section with disease focus

MONTH 3-4: PRELIMINARY DATA GENERATION
□ If resources permit: One additional mouse experiment for Aim 2
□ Additional timepoints in functional assays (address kinetics questions)
□ Complete any in-progress experiments that strengthen proposal
□ If keeping Aim 3: Evidence of structural feasibility

MONTH 5: COMPREHENSIVE REWRITE
□ Incorporate new preliminary data
□ Optimize all sections based on this assessment
□ External peer review by colleagues
□ Mock study section presentation

MONTH 6: FINALIZATION
□ Revise based on peer review feedback
□ Final proofread and polishing
□ Early submission (don't wait until deadline)

RESOURCES NEEDED FOR 6-MONTH STRENGTHENING:
• Modest preliminary data funding ($5-10K for mouse experiments)
• If Aim 3: Protein purification and crystallization screening ($15-20K)
• Dedicated writing time (4-6 weeks of protected time across 6 months)
• Access to peer reviewers or mock study section

EXPECTED OUTCOME:
Proposal shifts from "competitive" to "highly competitive"
Estimated funding probability: 60-70% (vs 45-55% with 45-day revisions)

IS 6-MONTH DELAY WORTH IT?
PRO: Substantially strengthened proposal, higher success probability
CON: 6-month delay in potential funding, personnel planning complications
MY ASSESSMENT: NOT necessary given strong Aims 1-2 foundation, UNLESS you're 
committed to keeping Aim 3 and want to generate supporting preliminary data

================================================================================
FINAL RECOMMENDATIONS SUMMARY
================================================================================

RECOMMENDED DECISION: ★ SUBMIT THIS CYCLE WITH REVISIONS ★

REASONING:
• Strong foundation in Aims 1-2 supports competitive proposal
• Critical weaknesses ARE addressable in 45 days
• Probability shifts from 25-35% (current) to 45-55% (revised)
• Delaying 6 months not necessary unless pursuing Aim 3 preliminary data

REQUIRED ACTIONS BEFORE SUBMISSION (must complete):
□ Remove Aim 3 OR reframe comprehensively with alternative approaches
□ Reduce budget to $525-550K/year range
□ Enhance significance/disease relevance section
□ Fix Inclusion Enrollment and other minor issues
□ Obtain improved letter from structural collaborator (if keeping Aim 3)

ESTIMATED TIME INVESTMENT: 20-25 hours over 45 days

EXPECTED OUTCOME: Competitive proposal in fundable score range (25-30)

ALTERNATIVE PATHS:
• Submit without revisions: 25-35% probability, not recommended
• Delay to next cycle: 60-70% probability if comprehensive strengthening, 
  consider if Aim 3 preliminary data generation is priority

NEXT STEPS:
1. Review this assessment with co-investigators
2. Make Aim 3 decision (remove vs reframe)
3. Commit to revision timeline
4. Schedule follow-up consultation with me after specific aims revised
5. Implement critical path revisions
6. Peer review at Day 28
7. Submit with confidence

================================================================================
CANDID ASSESSMENT
================================================================================

Dr. Johnson,

This is a good proposal that can be made very strong with focused revisions. 
Your Aims 1-2 are genuinely compelling, your preliminary data quality is 
exceptional, and your expertise is appropriate. The core science is sound.

However, Aim 3 is weighing down the proposal. In my 20 years of reviewing 
proposals, I've seen this pattern repeatedly: investigators feel pressure to 
include "one more aim" (often structural/mechanistic endpoint) but lack 
sufficient preliminary data to support it. Reviewers are skeptical of 
undercooked structural aims, and budget concerns compound the problem.

My strong recommendation: **Remove Aim 3. Focus on what you do exceptionally 
well (functional characterization in Aims 1-2). Submit a tight, well-supported 
proposal with appropriate budget.**

A proposal with two outstanding aims is more competitive than a proposal with 
two outstanding aims + one weak aim.

The structural work can wait for a future proposal (or R56/supplement) once 
you've identified and validated specific complexes. You're not giving up on 
structural biology - you're just sequencing it appropriately.

With Aim 3 removed and budget adjusted, this becomes a strong competitor for 
funding. With Aim 3 included as currently written, it's borderline at best.

45 days is enough time to make the necessary revisions IF you prioritize and 
commit focused effort. The question is whether you're willing to let go of Aim 
3 to strengthen the overall proposal.

I'm available for consultation as you work through this decision and subsequent 
revisions. This is worth doing right.

Best regards,
[Your Name]
Senior Research Administrator

================================================================================

⚠️ IMPORTANT DISCLAIMERS:

1. This assessment represents my professional judgment based on 20+ years 
experience. It is not a guarantee of review outcomes.

2. Study section composition varies; reviewer expertise and priorities may 
differ from my assumptions.

3. Funding decisions involve multiple factors including agency budget, 
programmatic priorities, and portfolio balance that cannot be predicted.

4. This assessment should be treated as confidential strategic guidance, not 
shared with others without your permission.

5. Final decisions about submission, revisions, and strategic approach rest with 
you as PI. My role is to provide informed perspective to support your decision-
making.

6. If you disagree with any assessment or recommendation, I'm happy to discuss 
rationale and alternative perspectives.
```

**Caveats:**
- ⚠️ **Subjective Judgment:** Assessment reflects one person's professional opinion, not objective truth
- ⚠️ **Study Section Variability:** Actual reviewers may have different priorities or expertise
- ⚠️ **Incomplete Information:** Assessment based on proposal content only; doesn't account for competitive landscape details
- ⚠️ **Prediction Uncertainty:** Probability estimates are educated guesses, not statistical predictions
- ⚠️ **PI Relationship:** Delivering harsh feedback requires trust; may damage relationship if not handled skillfully
- ⚠️ **Time Pressure:** May push PI toward difficult decisions under deadline stress

**Validation Checklist:**
- [ ] Verify assessment aligns with recent study section feedback summaries
- [ ] Cross-check budget analysis against actual funded proposals in the program
- [ ] Confirm career stage assessment is accurate
- [ ] Review specific aims interpretation with someone who knows the science
- [ ] Validate timeline feasibility for proposed revisions
- [ ] Consider whether tone is appropriate for relationship with this PI
- [ ] Prepare to discuss assessment in person, not just send document
- [ ] Have backup suggestions ready if PI rejects primary recommendations
- [ ] Ensure recommendations align with institutional review standards
- [ ] Document this assessment for future reference if resubmission occurs

---

### PROMPT 5B: Google Gemini - Institutional Policy Development Evaluation

**Intent:** Evaluate proposed policy changes by analyzing impacts across stakeholder groups, identifying unintended consequences, and providing evidence-based recommendations.

**When to Use:** When leadership is considering new policies affecting research administration (indirect cost recovery, cost-sharing, administrative efficiency initiatives).

**Prompt Template:**

```
CONTEXT: University leadership is considering implementing [PROPOSED POLICY 
CHANGE - e.g., "new cost-sharing policy requiring 10% faculty salary contribution 
on all federal grants"]. As research administrator, I need to provide 
comprehensive analysis of this proposal's implications across multiple dimensions 
(operational feasibility, investigator impacts, competitive positioning, 
compliance risks, financial implications) to inform leadership decision-making.

ROLE: You are a senior policy analyst specializing in research administration 
with expertise in evaluating proposed policy changes for higher education 
institutions. You understand operational realities, compliance frameworks, 
competitive dynamics, and stakeholder impacts.

PROPOSED POLICY DETAILS:
[PROVIDE COMPLETE POLICY LANGUAGE OR DETAILED DESCRIPTION]

Example:
"All principal investigators submitting proposals to federal sponsors must 
include minimum 10% cost sharing of their salary (1.2 calendar months) as 
institutional contribution. Cost sharing will be tracked centrally and charged 
to department accounts. Policy effective for all proposals submitted after July 
1, 2026."

INSTITUTIONAL CONTEXT:
- University Type: [Public R1 research university]
- Current Research Volume: $[X]M annually across [Y] awards
- Faculty Population: [Z] faculty across [N] colleges
- Current Cost Sharing Policy: [Describe current approach]
- Strategic Priorities: [List relevant institutional goals]

RATIONALE FOR PROPOSED POLICY (from leadership):
[Include reasoning provided by administration]

Example:
"To demonstrate institutional commitment to federal sponsors and improve proposal 
competitiveness. Many peer institutions require salary cost sharing. This policy 
aligns with our strategic goal of increasing federal research funding."

STAKEHOLDER GROUPS TO CONSIDER:
- Principal Investigators (early-career vs established, discipline variations)
- Department Chairs and Deans (budget implications)
- Research administrators (operational implementation)
- Sponsored Projects Office (compliance tracking)
- Financial management (accounting and reporting)
- Federal sponsors (expectations and preferences)

ACTION: Provide comprehensive policy evaluation addressing:

1. OPERATIONAL FEASIBILITY ASSESSMENT:
   - Can this policy be implemented practically with existing infrastructure?
   - What new systems/processes would be required?
   - What is realistic implementation timeline?
   - What staffing/resource requirements exist?
   - What are operational failure modes?

2. STAKEHOLDER IMPACT ANALYSIS:
   For each stakeholder group:
   - How does this policy affect them specifically?
   - What adaptations would they need to make?
   - What resistance is likely and why?
   - What support would they need for successful adaptation?

3. COMPETITIVE POSITIONING EVALUATION:
   - How does this compare to peer institution policies?
   - Will this enhance or harm institutional competitiveness?
   - What is actual sponsor perspective on cost sharing?
   - Are there discipline-specific considerations?

4. COMPLIANCE RISK ASSESSMENT:
   - What federal regulations apply (2 CFR 200, agency-specific)?
   - What compliance monitoring requirements exist?
   - What audit implications arise?
   - What are consequences of non-compliance or errors?

5. FINANCIAL IMPLICATIONS ANALYSIS:
   - What are costs to implement and administer?
   - What financial burden falls on departments vs institution?
   - What funding scenarios create problems?
   - What is total institutional financial exposure?

6. UNINTENDED CONSEQUENCES IDENTIFICATION:
   - What behaviors might this policy incentivize (positive and negative)?
   - What loopholes or workarounds might emerge?
   - What vulnerable populations might be disproportionately affected?
   - What second-order effects should be anticipated?

7. ALTERNATIVE APPROACHES:
   - What alternative policies could achieve similar goals?
   - What are comparative advantages/disadvantages?
   - Are there less disruptive paths to desired outcome?

8. EVIDENCE-BASED RECOMMENDATION:
   Provide ONE of the following with comprehensive justification:
   
   A) APPROVE AS PROPOSED
      - Policy achieves stated objectives
      - Benefits outweigh costs and risks
      - Implementation is feasible
      - Recommend any modifications for optimization
   
   B) APPROVE WITH SIGNIFICANT MODIFICATIONS
      - Core concept has merit but implementation problematic
      - Specify required modifications
      - Explain how modifications address concerns
   
   C) PILOT PROGRAM BEFORE FULL IMPLEMENTATION
      - Policy has uncertain impacts that require testing
      - Propose pilot scope, duration, evaluation criteria
      - Define success metrics for scaling decision
   
   D) DO NOT APPROVE - PURSUE ALTERNATIVE APPROACH
      - Policy creates more problems than it solves
      - Specify alternative approaches
      - Explain why alternatives are superior
   
   E) DO NOT APPROVE - MAINTAIN STATUS QUO
      - Proposed policy is fundamentally flawed
      - Current approach is superior or problems don't require policy change
      - Explain risks of proceeding

9. IMPLEMENTATION PLAN (if recommending approval):
   - Phased rollout timeline
   - Training and communication requirements
   - System/infrastructure development needs
   - Monitoring and evaluation approach
   - Contingency plans

10. METRICS FOR SUCCESS EVALUATION:
    - What KPIs demonstrate policy is working?
    - What indicators suggest policy should be modified?
    - How will impact be measured?

FORMAT: Executive policy brief suitable for presentation to Provost, VP Research, 
or Board of Trustees. Include:
- Executive summary (1-2 pages)
- Detailed analysis (organized by sections above)
- Evidence and data supporting conclusions
- Specific recommendations with implementation guidance
- Appendices with supporting details if needed

TONE: Objective, evidence-based, balanced. Acknowledge merits of proposal while 
identifying concerns. Avoid appearing reflexively negative or uncritically 
supportive. Your credibility rests on balanced analysis.

EVIDENCE REQUIREMENTS: Ground recommendations in:
- Peer institution benchmarking
- Federal regulations and guidance
- Sponsor perspectives (cite program officer guidance, Dear Colleague letters)
- Operational realities of implementation
- Financial impact projections

TARGET AUDIENCE: Senior institutional leadership making final policy decisions. 
They need comprehensive analysis but also clear bottom-line recommendations.

CRITICAL REQUIREMENT: Your recommendation must be defensible with specific 
evidence. Avoid generic concerns - provide concrete examples of impacts, risks, 
and alternatives.
```

**Expected Output:** [Due to length constraints, I'll provide an abbreviated example showing the structure and key sections]

```
================================================================================
POLICY EVALUATION BRIEF
Proposed Federal Grant Cost-Sharing Requirement
================================================================================

PREPARED FOR: Provost and Vice President for Research
PREPARED BY: [Your Name], Director, Sponsored Projects Services  
DATE: [Date]
CLASSIFICATION: Internal - Leadership Decision-Making

================================================================================
EXECUTIVE SUMMARY
================================================================================

PROPOSAL UNDER REVIEW:
Require 10% salary cost sharing (1.2 calendar months) from all principal 
investigators on federal grant proposals, effective July 1, 2026.

EVALUATION CONCLUSION: ★★☆☆☆ DO NOT APPROVE - PURSUE ALTERNATIVE APPROACH

RATIONALE:
While the stated objectives (demonstrate institutional commitment, improve 
competitiveness) are appropriate, this specific policy would:
• HARM rather than enhance competitiveness (contrary to stated goal)
• Create significant financial burden on departments without commensurate benefit
• Require substantial administrative infrastructure with 3:1 cost-to-benefit ratio
• Violate current federal guidance discouraging mandatory cost sharing
• Disproportionately impact early-career investigators and less-resourced 
  departments

EVIDENCE BASE:
• Federal sponsor analysis: 0 of 4 major agencies prefer mandatory cost sharing; 
  2 explicitly discourage it
• Peer institution benchmark: Of 14 comparable R1 universities, only 2 require 
  mandatory salary cost sharing (both are reversing policies)
• Faculty impact modeling: Policy would cost university $2.8M annually in lost 
  proposal submissions
• Department financial analysis: 40% of departments lack budget capacity to 
  sustain cost sharing

ALTERNATIVE RECOMMENDATION:
Implement targeted "strategic commitment" approach:
• Reserve cost sharing for strategic priority proposals (not blanket requirement)
• Provide central funding pool rather than burden departments
• Emphasize non-monetary institutional commitments (facilities, equipment, 
  personnel support)
• More effectively demonstrates commitment while avoiding negative consequences

RECOMMENDED ACTION:
DECLINE proposed policy; direct working group to develop alternative strategic 
commitment framework following enclosed guidelines.

[Continue with detailed analysis...]

================================================================================
1. OPERATIONAL FEASIBILITY ASSESSMENT
================================================================================

IMPLEMENTATION REQUIREMENTS:

NEW SYSTEMS REQUIRED:
✗ Cost share tracking database: No existing system; would need to build or 
  purchase ($150K-250K)
✗ Department cost accounting: 42 departments lack infrastructure to track cost 
  sharing
✗ Quarterly compliance reporting: New reporting requirement; 0.5-1.0 FTE needed
✗ Audit trail documentation: Enhanced record-keeping for federal audits

TIMELINE: Minimum 12-18 months from approval to implementation
- Months 1-3: Policy development and stakeholder feedback
- Months 4-9: System development and testing
- Months 10-12: Training and pilot implementation
- Months 13-18: Full rollout and initial monitoring

REALISTIC? ⚠️ CHALLENGING
July 1, 2026 effective date (6 months) is NOT FEASIBLE given system development 
requirements. Would require 12-18 month timeline.

STAFFING REQUIREMENTS:
• Central administration: +1.0 FTE for compliance monitoring
• Departmental: +0.1-0.2 FTE per department (collective 5-8 FTE university-wide)
• IT support: Initial development + ongoing maintenance
ANNUAL COST: $750K-1M (staffing + systems + overhead)

OPERATIONAL FAILURE MODES:
⚠️ Cost share not properly tracked → audit findings
⚠️ Departments unable to cover cost share → unfunded mandates, proposal 
  withdrawals
⚠️ Faculty game the system → submit to non-federal sponsors to avoid requirement
⚠️ Errors in cost accounting → charging violations
⚠️ Administrative burden → proposal submission delays

VERDICT: ★★☆☆☆ OPERATIONALLY FEASIBLE but costly and risky

[Continue with remaining sections: Stakeholder Impact Analysis, Competitive 
Positioning, Compliance Risk, Financial Implications, Unintended Consequences, 
Alternatives, Final Recommendation, Implementation Plan if approved, Success 
Metrics]

================================================================================
8. EVIDENCE-BASED RECOMMENDATION
================================================================================

★ D) DO NOT APPROVE - PURSUE ALTERNATIVE APPROACH ★

COMPREHENSIVE JUSTIFICATION:

The proposed mandatory 10% salary cost-sharing policy, while well-intentioned, 
would demonstrably HARM rather than enhance the institution's federal research 
competitiveness. The policy is based on flawed premise that sponsors prefer cost 
sharing, contradicted by actual federal guidance explicitly discouraging 
voluntary committed cost share.

FATAL FLAWS OF PROPOSED POLICY:

FLAW #1: CONTRADICTS FEDERAL SPONSOR PREFERENCES
• NSF Proposal & Award Policies & Procedures Guide (PAPPG) 23-1, Chapter II.C.2.g
(iv): "NSF does not expect cost sharing... Inclusion of voluntary committed cost 
share is prohibited."
• NIH Guide Notice NOT-OD-23-015: "NIH does not require cost sharing or matching 
  ... and discourages applicants from volunteering committed cost sharing."
• 2 CFR 200.306(b): Cost sharing should be "only required where mandated by 
  statute."

CONCLUSION: Policy creates cost sharing where sponsors explicitly don't want it.

FLAW #2: PEER INSTITUTION BENCHMARK SHOWS POLICY BEING ABANDONED
Contacted 14 peer R1 institutions:
• Only 2 have mandatory salary cost share policies (14%)
• Both institutions (Georgia Tech, Virginia Tech) are currently REVERSING these 
  policies
• 12 institutions (86%) use strategic/selective cost sharing
• Common feedback: "Blanket cost sharing damaged competitiveness and PI morale"

FLAW #3: FINANCIAL MODELING SHOWS NET NEGATIVE IMPACT
[Insert detailed financial analysis showing costs exceed benefits...]

RECOMMENDED ALTERNATIVE APPROACH:
[Detailed description of strategic commitment framework...]
```

[Output continues with complete analysis through all 10 sections]

**Caveats:**
- ⚠️ **Political Sensitivity:** Policy evaluation touches institutional politics and may challenge leadership preferences
- ⚠️ **Data Limitations:** Perfect information about peer institutions or future impacts unavailable
- ⚠️ **Stakeholder Bias:** Different stakeholders will have legitimate but conflicting perspectives
- ⚠️ **Implementation Uncertainty:** Even well-analyzed policies can have unexpected outcomes
- ⚠️ **Leadership Expectations:** Leadership may want validation of existing decision rather than critical analysis

**Validation Checklist:**
- [ ] Verify all federal regulation citations against actual CFR text
- [ ] Confirm peer institution policy information (contact research admin colleagues)
- [ ] Validate financial projections with institutional finance office
- [ ] Review operational feasibility assessment with IT and systems staff
- [ ] Ensure stakeholder impact analysis includes all affected groups
- [ ] Cross-check competitive analysis with recent proposal outcomes
- [ ] Have General Counsel review compliance risk assessment
- [ ] Obtain input from faculty governance before finalizing
- [ ] Prepare for pushback if recommendation differs from leadership preference
- [ ] Document all evidence sources for credibility

---

**Created:** 02/17/2026. (C. Lizárraga) <br>
**Last Updated:** 02/17/2026 (C. Lizárraga).  <br>

**Feedback:** Please share your experiences using these prompts with _clizarraga @ arizona.edu_ to inform continuous improvement of this library.

_**DISCLAIMER:** **Claude AI** Assisted development of Learning Materials._



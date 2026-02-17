
<img src="https://github.com/UA-AI2S/GenAI-BestPractices/blob/main/images/Level2.png?raw=true" width=900>

### PROMPT 2A: Microsoft Copilot - Contract Clause Interpretation

**Intent:** Understand the meaning and implications of complex contract language in research agreements.

**When to Use:** When reviewing contracts, MOUs, or subaward agreements that contain legal language requiring interpretation before negotiation strategy development.

**Prompt Template:**

```
CONTEXT: I am reviewing a [TYPE OF AGREEMENT - e.g., "sponsored research 
agreement"] from [SPONSOR TYPE - e.g., "pharmaceutical company"]. The agreement 
contains legal language that requires interpretation before I can assess 
institutional risk and develop a negotiation strategy.

ROLE: You are an experienced research contracts administrator with expertise in 
translating legal language into operational implications for university 
research administration.

CONTRACT CLAUSE TO INTERPRET:
"[PASTE COMPLETE CLAUSE TEXT HERE - for example: 'University shall indemnify, 
defend, and hold harmless Sponsor, its affiliates, officers, directors, 
employees, and agents from and against any and all claims, damages, losses, 
liabilities, costs, and expenses (including reasonable attorneys' fees) arising 
out of or resulting from the performance of the Research Program by University, 
its employees, or agents, except to the extent such claims arise from Sponsor's 
sole negligence or willful misconduct.']"

ACTION: Please provide a comprehensive interpretation including:
1. PLAIN LANGUAGE SUMMARY: What does this clause actually require in everyday 
   terms?
2. PARTY OBLIGATIONS: What specific obligations does this place on the 
   university?
3. RISK ANALYSIS: What are the potential risks or exposures this creates?
4. OPERATIONAL IMPACT: How would this affect day-to-day research operations?
5. COMPARISON TO STANDARDS: How does this compare to typical university 
   standard terms?
6. RED FLAGS: What specific concerns should I raise with General Counsel?

FORMAT: Structured analysis with clear headers for each component. Use bullet 
points for clarity.

TARGET AUDIENCE: This analysis will inform discussions with General Counsel and 
university leadership about negotiation strategy.

IMPORTANT LIMITATIONS: Please clearly state that this is a preliminary analysis 
and that final interpretation must come from our university's General Counsel, 
as legal interpretation is jurisdiction-specific and institution-specific.
```

**Expected Output Example:**

```
INTERPRETATION OF INDEMNIFICATION CLAUSE:

1. PLAIN LANGUAGE SUMMARY:
This clause requires the University to:
- Protect the Sponsor from legal claims
- Pay for Sponsor's legal defense costs
- Cover any damages or losses Sponsor experiences
- Take on this responsibility for almost anything that goes wrong during the 
  research, unless the Sponsor was solely negligent or acted willfully wrong

2. PARTY OBLIGATIONS:
University must:
• Accept legal responsibility for actions of all university employees and agents
• Pay for Sponsor's attorneys' fees if claims arise
• Cover all damages, losses, and costs resulting from the research
• Provide this protection even if University was only partially at fault
• Defend Sponsor in legal proceedings

3. RISK ANALYSIS:
RISK LEVEL: HIGH
Specific concerns:
• Unlimited liability exposure (no cap on damages)
• Broad scope (covers "any and all claims")
• Low threshold for triggering obligation (doesn't require University negligence)
• Includes indirect costs (attorneys' fees, expenses)
• Covers Sponsor's affiliates and personnel, not just Sponsor itself
• Exception is narrow (only Sponsor's "sole" negligence - partial fault still 
  triggers University obligation)

4. OPERATIONAL IMPACT:
- Risk Management office would need to assess insurance coverage adequacy
- May require special insurance riders or increased coverage
- Could affect University's willingness to conduct certain high-risk research
- PI would need extensive training on risk mitigation protocols
- May require additional oversight and monitoring of research activities

5. COMPARISON TO STANDARDS:
SIGNIFICANT DEVIATION from standard university terms:
• Standard: Mutual indemnification (both parties protect each other equally)
• Standard: Limitation to direct damages caused by indemnifying party's 
  negligence
• Standard: Exclusion of consequential damages
• Standard: Cap on liability amounts
• This clause: One-sided (only University indemnifies), broad scope, unlimited 
  liability

6. RED FLAGS FOR GENERAL COUNSEL REVIEW:
🚩 CRITICAL CONCERNS:
- One-sided indemnification (Sponsor has no reciprocal obligation)
- No limitation on damages amount
- No causation requirement (University liable even without negligence)
- "Arising out of" language is extremely broad
- Includes Sponsor's attorneys' fees
- Exception requires "sole" negligence (very high bar)

RECOMMENDED ACTION: This clause should be flagged as non-negotiable under 
current form. University General Counsel review is MANDATORY before proceeding.

⚠️ LEGAL INTERPRETATION REQUIRED: This analysis is preliminary and for 
discussion purposes only. Final legal interpretation must come from University 
of Arizona General Counsel, as contract law is state-specific (Arizona law 
governs) and institution-specific (based on UA's risk tolerance and legal 
position). Do not use this analysis as authoritative legal guidance.
```

**Caveats:**
- ⚠️ **Not Legal Advice:** AI analysis does not constitute legal counsel
- ⚠️ **Jurisdiction Matters:** Contract interpretation varies by state law
- ⚠️ **Institutional Context:** University's specific policies and risk tolerance affect interpretation
- ⚠️ **Incomplete Analysis:** AI may miss nuanced legal implications
- ⚠️ **Negotiation Sensitivity:** Sponsor may view certain interpretations as adversarial

**Validation Checklist:**
- [ ] Share analysis with General Counsel for validation
- [ ] Consult Risk Management about insurance implications
- [ ] Review against university standard agreement templates
- [ ] Discuss with senior contracts administrator before engaging sponsor
- [ ] Document the complete analysis in contract file
- [ ] Never represent AI analysis as official legal interpretation to sponsor

---

### PROMPT 2B: Google Gemini - Sponsor Guideline Comprehension

**Intent:** Understand the meaning, intent, and practical application of complex sponsor requirements that go beyond simple rule retrieval.

**When to Use:** When sponsor guidelines are ambiguous, when requirements seem contradictory, or when you need to explain sponsor expectations to PIs in clear terms.

**Prompt Template:**

```
CONTEXT: I am assisting a Principal Investigator with understanding [SPONSOR 
NAME] requirements for [PROGRAM NAME]. The PI has questions about how to 
interpret and apply specific guidelines that are not straightforward.

ROLE: You are a seasoned research administrator who regularly interprets 
sponsor guidelines and explains them to faculty in practical, actionable terms.

SPONSOR REQUIREMENT TO INTERPRET:
[PASTE GUIDELINE TEXT - e.g., "Proposals must demonstrate significant broader 
impacts. NSF values the advancement of discovery and understanding while 
promoting teaching, training, and learning; increasing participation of 
underrepresented groups; enhancing infrastructure for research and education; 
increasing partnerships with industry and other sectors; and improving public 
scientific literacy."]

PI'S SPECIFIC QUESTION:
[e.g., "Does our graduate student training program count as broader impacts? We 
don't have formal outreach to K-12 schools but we train diverse students in 
cutting-edge methods."]

ACTION: Please provide a comprehensive explanation that includes:
1. REQUIREMENT BREAKDOWN: What are the distinct components of this requirement?
2. INTENT ANALYSIS: What is the sponsor trying to achieve with this requirement?
3. PRACTICAL MEANING: What does this look like in actual practice?
4. APPLICATION TO PI'S QUESTION: How does this requirement apply to their 
   specific situation?
5. EXAMPLES: What are 2-3 concrete examples that would satisfy this requirement?
6. COMMON MISUNDERSTANDINGS: What do PIs often get wrong about this requirement?
7. REVIEWER PERSPECTIVE: What will reviewers be looking for when evaluating this?

FORMAT: Structured explanation suitable for email to PI. Use accessible 
language that faculty from any discipline can understand. Include examples.

TARGET AUDIENCE: Principal Investigator who is not a grants specialist but 
needs to understand requirements to write competitive proposal.

VERIFICATION REQUIREMENT: Please remind me to suggest that the PI review 
successful proposal examples or consult with their program officer if questions 
remain after reading your interpretation.
```

**Expected Output Example:**

```
UNDERSTANDING NSF BROADER IMPACTS REQUIREMENT

Dear [PI Name],

Let me help you understand NSF's broader impacts criterion and how your graduate 
training program relates to it.

1. REQUIREMENT BREAKDOWN:
The broader impacts criterion has several acceptable pathways:
   a) Advancing teaching, training, and learning
   b) Increasing diversity and participation of underrepresented groups
   c) Enhancing research/education infrastructure
   d) Building partnerships beyond academia
   e) Improving public scientific literacy

You don't need ALL of these—demonstrating excellence in one or more is 
sufficient.

2. INTENT ANALYSIS:
NSF wants to see how your research benefits society beyond just creating new 
knowledge. They're asking: "What positive difference will this project make 
beyond the specific scientific findings?" They value research that creates 
multiple types of value for the broader community.

3. PRACTICAL MEANING:
Strong broader impacts are:
• Directly integrated with the research (not just add-ons)
• Specific and measurable (not vague aspirations)
• Realistic and achievable within your project scope
• Clearly connected to your research topic
• Demonstrate clear benefit to specific constituencies

4. APPLICATION TO YOUR SITUATION:
YES, your graduate training program CAN serve as broader impacts, especially if:
- You're training students in cutting-edge methods they'll use throughout 
  careers
- You're recruiting students from underrepresented groups in your field
- Your training program has measurable outcomes
- Students will go on to train others or work in sectors beyond academia

The absence of K-12 outreach does NOT disqualify your broader impacts. While 
K-12 outreach is common, it's not required. The key is demonstrating significant 
impact through whatever pathway you choose.

5. CONCRETE EXAMPLES THAT WOULD STRENGTHEN YOUR APPROACH:

EXAMPLE A (Training & Diversity):
"This project will train 3 PhD students and 2 postdocs in [specific techniques]. 
We will actively recruit from [University's program for underrepresented 
students]. Trainees will develop skills that are in high demand in both 
academia and [specific industry sector], with career placement tracked for 5 
years post-graduation. Our lab has 60% representation from underrepresented 
groups, exceeding the 22% discipline average."

EXAMPLE B (Training & Dissemination):
"Project personnel will develop open-source software tools that enable other 
researchers to apply our methods. We will host an annual workshop training 
researchers from other institutions in these techniques (30 participants per 
year, based on our track record from previous workshops). Training materials 
will be freely available online, with usage metrics tracked."

EXAMPLE C (Infrastructure & Partnership):
"This research will enhance university research infrastructure by establishing 
a [specific facility/capability] that will serve 15 research groups across 4 
departments. We have committed partnerships with [2 industry partners] who will 
provide internships for students and help translate research findings into 
practical applications."

6. COMMON MISUNDERSTANDINGS:
❌ INCORRECT: "Broader impacts must involve K-12 outreach"
✓ CORRECT: K-12 outreach is ONE option, but training graduate students, 
building infrastructure, or partnering with industry can be equally strong

❌ INCORRECT: "Broader impacts can be vague statements about general benefit to 
society"
✓ CORRECT: Must be specific, measurable activities directly connected to your 
project

❌ INCORRECT: "Broader impacts are separate from my research"
✓ CORRECT: Best proposals integrate broader impacts naturally with research 
activities

7. REVIEWER PERSPECTIVE:
Reviewers will evaluate your broader impacts by asking:
- Is there a clear plan with specific activities?
- Are outcomes measurable and realistic?
- Does the PI have the capability/track record to accomplish this?
- Is the impact significant enough to justify NSF investment?
- Is this integrated with the research or just tacked on?

YOUR NEXT STEPS:
Based on your graduate training program, I recommend:
1. Quantify your training activities (how many students, what skills, over what 
   timeframe)
2. Emphasize any diversity recruitment efforts
3. Describe measurable outcomes (publications, career placements, skills 
   acquired)
4. Connect training directly to your research methodology
5. Consider adding one complementary activity (workshop, open-source tools, etc.) 
   if feasible

ADDITIONAL RESOURCES:
- Review examples of successful broader impacts statements in NSF's award 
  abstracts database
- Consider scheduling a call with your NSF program officer to discuss your 
  approach
- UA's Office of Research may have examples from funded proposals

Would you like me to review a draft of your broader impacts section once you've 
developed it?

⚠️ VERIFICATION RECOMMENDED: This interpretation is based on my experience with 
NSF guidelines, but NSF program officers are the authoritative source. I 
recommend discussing your specific approach with your assigned program officer 
during the proposal development phase to confirm it aligns with their 
expectations.
```

**Caveats:**
- ⚠️ **Program Variation:** Different NSF programs may emphasize different broader impacts pathways
- ⚠️ **Reviewer Subjectivity:** Broader impacts evaluation involves reviewer judgment
- ⚠️ **Evolving Priorities:** NSF priorities can shift over time
- ⚠️ **Not Program Officer:** AI cannot substitute for direct guidance from sponsor program staff
- ⚠️ **Competitive Context:** What's competitive varies by program and funding climate

**Validation Checklist:**
- [ ] Review interpretation against most recent NSF guidance documents
- [ ] Suggest PI review successful proposals in their specific program
- [ ] Recommend PI consultation with program officer if significant uncertainty remains
- [ ] Check if specific program solicitation has additional broader impacts guidance
- [ ] Consider whether interpretation aligns with recent NSF Dear Colleague Letters
- [ ] Ensure advice is tailored to PI's discipline and institutional resources

---

**Created:** 02/17/2026. (C. Lizárraga) <br>
**Last Updated:** 02/17/2026 (C. Lizárraga).  <br>

**Feedback:** Please share your experiences using these prompts with _clizarraga @ arizona.edu_ to inform continuous improvement of this library.

_**DISCLAIMER:** **Claude AI** Assisted development of Learning Materials._

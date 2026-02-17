# Best Practices Prompt Library for Research Administration
## Microsoft Copilot & Google Gemini Applications

**Document Purpose:** This library provides ready-to-use prompts for common research administration tasks, organized by cognitive complexity using Bloom's Taxonomy. Staff can copy, customize, and deploy these prompts immediately without advanced prompt engineering knowledge.

**How to Use This Library:**
1. Identify your task and cognitive complexity level
2. Select the appropriate prompt template
3. Replace [BRACKETED ITEMS] with your specific information
4. Copy the complete prompt into your AI tool
5. Review the output using the validation checklist provided
6. Customize for future use based on results

---

## Underlying Prompt Framework: CRAFT Method

This library uses the **CRAFT Framework** for maximum clarity and effectiveness:

- **C**ontext: Background information and situation
- **R**ole: Who the AI should act as
- **A**ction: Specific task to perform
- **F**ormat: Desired output structure
- **T**arget: Intended audience and purpose

**Why CRAFT?** This framework is intuitive for non-technical users and produces consistently high-quality outputs across different AI platforms.

---

# BLOOM'S TAXONOMY LEVEL 1: REMEMBER
## (Information Retrieval and Recognition)

### PROMPT 1A: Microsoft Copilot - Sponsor Guideline Retrieval

**Intent:** Quickly retrieve specific requirements from sponsor guidelines without reading entire solicitation documents.

**When to Use:** During proposal intake when you need to verify eligibility, page limits, budget caps, or submission requirements.

**Prompt Template:**

```
CONTEXT: I am a research administrator reviewing a proposal for submission to 
[SPONSOR NAME - e.g., National Science Foundation]. I need to verify specific 
requirements from their funding opportunity announcement.

ROLE: You are an expert research administrator familiar with federal sponsor 
guidelines and proposal requirements.

ACTION: Please retrieve the following specific information from [SPONSOR] 
[PROGRAM NAME] guidelines:
1. Principal Investigator eligibility requirements
2. Page limits for each proposal section
3. Budget limitations (direct cost caps, if any)
4. Required proposal components (mandatory vs. optional)
5. Submission deadline and time zone

FORMAT: Present as a numbered checklist with specific citations to guideline 
sections where possible.

TARGET AUDIENCE: This information will be used for proposal compliance review 
before submission.

IMPORTANT: After providing this information, please include a disclaimer 
reminding me to verify all information against the current official sponsor 
guidelines.
```

**Expected Output Example:**

```
Based on NSF PAPPG requirements, here is the information requested:

1. PI ELIGIBILITY REQUIREMENTS:
   - Must have PhD or equivalent
   - Must be affiliated with eligible institution (universities, non-profits)
   - No citizenship restrictions for PI
   - Reference: NSF PAPPG Chapter I.E

2. PAGE LIMITS:
   - Project Description: 15 pages maximum
   - Project Summary: 1 page maximum
   - References Cited: No page limit
   - Biographical Sketch: 3 pages per person (current format)
   - Reference: NSF PAPPG Chapter II.C

[Continues with remaining items...]

VERIFICATION REMINDER: This information is based on my training data. Please 
verify all requirements against the current NSF PAPPG available at nsf.gov and 
the specific program solicitation, as guidelines may have been updated.
```

**Caveats:**
- ⚠️ **Accuracy Risk:** AI may reference outdated guideline versions
- ⚠️ **Citation Errors:** Cited sections may not exist or may be incorrect
- ⚠️ **Program Variations:** Generic sponsor guidelines may differ from specific program solicitations

**Validation Checklist:**
- [ ] Cross-reference ALL information with current sponsor website
- [ ] Verify page limits match current guidance (these change frequently)
- [ ] Check program-specific solicitation for deviations from standard guidelines
- [ ] Confirm eligibility requirements haven't changed
- [ ] Note the effective date of guidelines being referenced

---

### PROMPT 1B: Google Gemini - Regulatory Citation Lookup

**Intent:** Retrieve specific federal regulations and their content for cost allowability determinations, compliance questions, or policy development.

**When to Use:** When a PI asks about cost allowability, when reviewing budgets, or when you need to cite specific regulations in documentation.

**Prompt Template:**

```
CONTEXT: I am a research administrator at a public university working on federal 
grant budget review. I need to locate and retrieve specific federal cost 
accounting regulations.

ROLE: You are a federal grants compliance expert familiar with 2 CFR 200 
(Uniform Guidance) and federal cost principles.

ACTION: Please provide the following information for [REGULATION CITATION - 
e.g., "2 CFR 200.430 regarding compensation for personal services"]:
1. The complete text of the regulation
2. A plain-language explanation of what it means
3. Key requirements or restrictions
4. Common applications in research administration
5. Related sections I should also review

FORMAT: Structured with clear headers for each component. Use plain language 
in explanations while maintaining regulatory precision.

TARGET AUDIENCE: Research administrators and principal investigators who need 
to understand regulatory requirements.

CRITICAL REQUIREMENT: You must explicitly state that I need to verify this 
information against the official eCFR (Electronic Code of Federal Regulations) 
database, as regulations can be amended.
```

**Expected Output Example:**

```
REGULATION: 2 CFR 200.430 - Compensation - Personal Services

COMPLETE TEXT:
"Compensation for personal services includes all remuneration, paid currently 
or accrued, for services of employees rendered during the period of performance 
under the Federal award, including but not necessarily limited to wages and 
salaries..."
[Full regulatory text]

PLAIN LANGUAGE EXPLANATION:
This regulation governs how personnel costs can be charged to federal grants. 
It requires that salary charges be:
- Based on records that accurately reflect work performed
- Supported by a system of internal controls
- Incorporated into official university records
- Reasonably reflect total activity for which employee is compensated

KEY REQUIREMENTS:
1. Time and effort reporting must be maintained
2. Charges must reflect actual work performed on the project
3. Documentation must be created during the time period (not retroactively)
4. Budget estimates must be revised when significant changes occur

[Continues...]

⚠️ VERIFICATION REQUIRED: This information should be verified against the 
official eCFR at ecfr.gov. Regulations can be amended, and you should always 
confirm you're working with the current version. Last regulatory update I'm 
aware of: [date based on training cutoff]
```

**Caveats:**
- ⚠️ **Regulatory Changes:** Federal regulations are periodically amended
- ⚠️ **Interpretation Limitations:** AI provides general interpretation, not legal advice
- ⚠️ **Context Matters:** Application may vary based on specific circumstances
- ⚠️ **Institutional Policy:** University policies may be more restrictive than federal regulations

**Validation Checklist:**
- [ ] Access eCFR.gov and verify exact regulatory text
- [ ] Check for recent amendments or clarifications
- [ ] Consult institutional policy to ensure no additional restrictions
- [ ] For complex situations, consult with compliance officer or general counsel
- [ ] Document the regulation version and date accessed

---

# BLOOM'S TAXONOMY LEVEL 2: UNDERSTAND
## (Comprehension and Interpretation)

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

# BLOOM'S TAXONOMY LEVEL 3: APPLY
## (Implementation and Practical Use)

### PROMPT 3A: Microsoft Copilot - Budget Justification Generation

**Intent:** Create a comprehensive budget justification that links proposed costs to project aims and methodology while demonstrating reasonableness.

**When to Use:** During proposal development when PI has provided budget spreadsheet and project aims but needs well-written justification narratives.

**Prompt Template:**

```
CONTEXT: I am assisting a Principal Investigator with developing a budget 
justification for a [SPONSOR - e.g., "NIH R01"] proposal. The PI has provided 
a budget spreadsheet and project aims, but needs help articulating clear 
justification for each cost that will satisfy sponsor review criteria.

ROLE: You are an expert grant writer specializing in budget justifications for 
federal research proposals. You understand how to link costs to scientific aims 
and demonstrate cost reasonableness.

PROJECT INFORMATION:
- Sponsor: [e.g., "National Institutes of Health"]
- Mechanism: [e.g., "R01 Research Project Grant"]
- Project Title: [Insert title]
- Budget Period: [e.g., "Year 1 of 5"]
- Direct Costs This Period: $[amount]

PROJECT AIMS (Brief Summary):
[Insert 2-3 sentence summary of what the project will accomplish]

METHODOLOGY (Brief Summary):
[Insert 2-3 sentence summary of approach]

BUDGET LINE ITEM REQUIRING JUSTIFICATION:
Category: [e.g., "Personnel"]
Position: [e.g., "Postdoctoral Fellow"]
Effort: [e.g., "75% FTE (9 person-months)"]
Salary: $[amount]
Fringe Benefits: $[amount]
Total: $[amount]

Specific responsibilities: [e.g., "Will conduct all cell culture experiments, 
perform flow cytometry analysis, analyze data, and prepare manuscripts for Aims 
1 and 2"]

ACTION: Draft a budget justification paragraph (150-200 words) that:
1. Explains WHY this position is necessary for project success
2. Links the position DIRECTLY to specific aims and methodology
3. Justifies the EFFORT LEVEL as reasonable for described responsibilities
4. Addresses COST REASONABLENESS (why this salary level is appropriate)
5. Demonstrates this is an EFFICIENT use of sponsor funds

FORMAT: Single comprehensive paragraph suitable for direct inclusion in budget 
justification section. Use professional, persuasive tone appropriate for 
federal grant reviewers.

TONE: Professional, specific, persuasive but not defensive. Focus on scientific 
necessity and efficient resource use.

TARGET AUDIENCE: Federal grant reviewers who will evaluate whether costs are 
reasonable, necessary, and allocable to the project.

CRITICAL REQUIREMENTS:
- Do not make up technical details not provided
- Use placeholder [PI TO VERIFY] if technical details are needed
- Remind me that PI must review for technical accuracy
```

**Expected Output Example:**

```
BUDGET JUSTIFICATION - Postdoctoral Fellow (Year 1):

A full-time Postdoctoral Fellow (75% effort, 9 person-months, $54,375 salary + 
$16,312 fringe) is essential for successful completion of Aims 1 and 2, which 
focus on characterizing cellular signaling pathways through flow cytometry and 
gene expression analysis. This individual will be responsible for all cell 
culture maintenance, executing the flow cytometry experiments outlined in Aim 1 
(estimated 200+ experiments over the project period), performing RNA extraction 
and qPCR analysis for Aim 2, and conducting statistical analysis of resulting 
datasets. The 75% effort level is justified given the labor-intensive nature of 
cell culture work, which requires daily monitoring and maintenance, and the 
high-throughput experimental design requiring parallel sample processing. The 
requested salary ($72,500 annually) is consistent with NIH Ruth L. Kirschstein 
NRSA stipend levels for postdoctoral researchers and competitive with our 
institution's postdoctoral salary scale, ensuring our ability to recruit a 
qualified candidate with the specialized expertise in flow cytometry and 
molecular biology essential for this project. This position represents the most 
cost-effective approach to achieving project aims, as the concentrated effort 
enables efficient workflow and continuity across the interconnected experimental 
phases of Aims 1 and 2.

---

⚠️ PI REVIEW REQUIRED: This draft justification is based on the information you 
provided. Please review carefully to ensure:
- Technical accuracy of experimental descriptions
- Accuracy of effort estimate for described work
- Appropriateness of required expertise level
- Any institution-specific salary policy compliance

SUGGESTED EDITS:
- Replace "[PI TO VERIFY]" placeholders with specific details
- Adjust technical terminology to match your exact methodology
- Modify effort justification if responsibilities have changed
- Add any critical qualifications this person must possess
```

**Caveats:**
- ⚠️ **Technical Accuracy:** AI cannot verify scientific/technical claims—PI must validate
- ⚠️ **Institutional Policy:** Salary levels must align with university pay scales
- ⚠️ **Sponsor-Specific Rules:** Different sponsors have different budget format requirements
- ⚠️ **Effort Justification:** Must align with actual project demands, not just generic descriptions
- ⚠️ **Cost Sharing:** If any cost sharing involved, must be explicitly addressed

**Validation Checklist:**
- [ ] PI reviews and confirms technical accuracy
- [ ] Effort percentage aligns with project complexity and timeline
- [ ] Salary level consistent with institutional pay scales and sponsor allowances
- [ ] Justification links explicitly to specific aims (not generic)
- [ ] Language appropriate for sponsor's review criteria
- [ ] Cross-check against sponsor's budget preparation guidelines
- [ ] Ensure no prohibited costs included (e.g., entertainment, lobbying)

---

### PROMPT 3B: Google Gemini - Meeting Action Items and Follow-Up Email

**Intent:** Convert meeting notes into clear action items with accountability and follow-up communications.

**When to Use:** After proposal planning meetings, negotiation discussions, or project team meetings that require documented decisions and assignments.

**Prompt Template:**

```
CONTEXT: I just completed a [TYPE OF MEETING - e.g., "proposal planning meeting" 
or "contract negotiation strategy session"] with [PARTICIPANTS - e.g., "PI, 
department administrator, and graduate student"]. I need to document decisions, 
create clear action items with accountability, and send a professional follow-up 
email to all participants.

ROLE: You are an efficient research administrator who creates clear, actionable 
meeting documentation that ensures accountability and progress.

MEETING NOTES:
[PASTE YOUR ROUGH MEETING NOTES - can be informal, bullet points, etc.]

Example:
"Meeting with Dr. Smith about NIH R01 resubmission. Discussed reviewer comments. 
Need to revise significance section emphasizing public health impact. Also need 
to add preliminary data from recent experiments. Budget is fine but need to 
update biosketches. Deadline is 60 days. Dr. Smith will work on significance. 
Grad student (Jamie) will compile new data figures. I will update biosketches 
and submit. Need to send draft to external reviewer by day 45. Dr. Smith will 
identify reviewer. Follow-up meeting in 3 weeks to review progress."

ACTION: Create two outputs:

OUTPUT 1: STRUCTURED MEETING SUMMARY
Create a professional meeting summary that includes:
1. DATE AND ATTENDEES: [Use information provided or mark as [INSERT]]
2. PURPOSE: Brief statement of meeting objective
3. KEY DECISIONS MADE: Bullet list of conclusions reached
4. ACTION ITEMS TABLE:
   | Action Item | Responsible Party | Deadline | Dependencies |
   [Create table with all action items clearly identified]
5. UNRESOLVED ISSUES: Items requiring future discussion
6. NEXT MEETING: Date/time if scheduled

OUTPUT 2: FOLLOW-UP EMAIL
Draft professional email to participants that:
- Thanks participants for their time
- Summarizes key decisions
- Presents action items clearly
- Requests confirmation or corrections
- Provides next steps

FORMAT: Output 1 should be a structured document suitable for project files. 
Output 2 should be a complete email ready to send with minimal editing.

TONE: Professional, clear, action-oriented. Friendly but organized. Sets clear 
expectations while maintaining collaborative spirit.

TARGET AUDIENCE: Faculty PI and other meeting participants who need clear 
direction and accountability.

SPECIAL REQUIREMENT: If any action items lack clear assignments or deadlines in 
my notes, please flag these with [ASSIGNMENT NEEDED] or [DEADLINE NEEDED] so I 
can clarify before sending.
```

**Expected Output Example:**

```
================================================================================
OUTPUT 1: MEETING SUMMARY DOCUMENT
================================================================================

MEETING SUMMARY: NIH R01 Resubmission Planning
DATE: [INSERT DATE]
TIME: [INSERT TIME]
ATTENDEES: 
- Dr. Sarah Smith (PI)
- Jamie Chen (Graduate Student)
- [Your Name] (Research Administrator)
LOCATION: [INSERT] / Virtual

PURPOSE:
Review NIH summary statement for declined R01 proposal and develop action plan 
for resubmission to address reviewer concerns and strengthen competitive 
position.

KEY DECISIONS MADE:
• Proceed with resubmission for [INSERT NEXT DEADLINE - check NIH calendar]
• Major revisions needed: Significance section to emphasize public health 
  impact; add recent preliminary data
• Budget structure remains unchanged (no modifications required)
• Engage external reviewer for pre-submission critique
• Timeline: Complete draft for external review by Day 45; final submission Day 60

DETAILED ACTION ITEMS:

| Action Item | Responsible | Deadline | Dependencies | Notes |
|-------------|-------------|----------|--------------|-------|
| Revise Significance section emphasizing public health relevance | Dr. Smith | Day 30 | None | Address Reviewer 2's comments specifically |
| Compile new preliminary data figures from recent experiments | Jamie Chen | Day 25 | None | Include flow cytometry results from Dec 2025 |
| Update biographical sketches for all key personnel | [Your Name] | Day 35 | None | Use current NIH format |
| Identify and contact external reviewer | Dr. Smith | Day 15 | None | Seek expertise in [relevant area] |
| Send complete draft to external reviewer | [Your Name] | Day 45 | Items 1-3 complete | Allow 1 week for review |
| Incorporate external reviewer feedback | Dr. Smith + Jamie | Day 53 | External review received | Final revisions |
| Final institutional compliance review | [Your Name] | Day 55 | Item 6 complete | Standard pre-submission process |
| Submit proposal through Grants.gov | [Your Name] | Day 60 | Item 7 complete | Submit 2 days before deadline (buffer) |
| Schedule mid-point progress check meeting | [Your Name] | ASAP | None | Target: 3 weeks from today |

UNRESOLVED ISSUES REQUIRING FOLLOW-UP:
• [None identified - all issues resolved with action items]

NEXT MEETING:
Date: [INSERT DATE - 3 weeks from meeting]
Time: [ASSIGNMENT NEEDED]
Purpose: Review draft revisions and assess progress toward Day 45 target
Format: [Virtual/In-person - TO BE DETERMINED]

NOTES:
- All deadlines counted from anticipated resubmission deadline of [INSERT DATE 
  - verify with NIH]
- External reviewer should be confirmed by Day 15 to ensure adequate time for 
  their review
- Budget requires no changes, but biosketches must include publications from 
  past 12 months

Document prepared by: [Your Name]
Date: [Date]

================================================================================
OUTPUT 2: FOLLOW-UP EMAIL
================================================================================

SUBJECT: Action Items - NIH R01 Resubmission Planning Meeting [DATE]

Dear Dr. Smith and Jamie,

Thank you for the productive meeting today regarding the NIH R01 resubmission 
strategy. I wanted to send a summary of our discussion and confirm our action 
plan moving forward.

KEY DECISIONS:
We agreed to proceed with resubmission addressing the reviewer feedback with 
focus on:
- Strengthening the significance section to emphasize public health impact
- Incorporating recent preliminary data
- Engaging an external reviewer for pre-submission critique

ACTION ITEMS AND DEADLINES:
To ensure we meet our 60-day timeline, here are the specific responsibilities:

Dr. Smith:
• [By Day 15] Identify and contact external reviewer with expertise in [relevant 
  area]
• [By Day 30] Complete revised Significance section addressing Reviewer 2's 
  concerns
• [By Day 53] Incorporate external reviewer feedback (with Jamie)

Jamie:
• [By Day 25] Compile new preliminary data figures from recent flow cytometry 
  experiments
• [By Day 53] Work with Dr. Smith to incorporate external reviewer feedback

[Your Name]:
• [By Day 35] Update all biographical sketches to current NIH format
• [By Day 45] Coordinate submission of complete draft to external reviewer
• [By Day 55] Complete institutional compliance review
• [By Day 60] Submit final proposal through Grants.gov
• [This week] Schedule our 3-week progress check meeting

NEXT MEETING:
I will send a calendar invitation for our mid-point check-in meeting in 3 weeks 
to assess progress toward the Day 45 external reviewer target. [Dr. Smith - 
please let me know your preferred date/time options for that week.]

Please review this summary and let me know if I've missed anything or if you'd 
like to modify any assignments or deadlines. I want to ensure we're all aligned 
before moving forward.

Looking forward to a successful resubmission!

Best regards,
[Your Name]
Research Administrator
Sponsored Projects Services
University of Arizona
[Contact information]

---

⚠️ ITEMS REQUIRING YOUR INPUT BEFORE SENDING:
• Insert actual meeting date, time, and location
• Verify the 60-day resubmission timeline (check current NIH deadlines)
• Convert "Day X" references to actual calendar dates
• Confirm spelling of all attendee names
• Add any meeting-specific details I may have missed
• Verify external reviewer area of expertise
```

**Caveats:**
- ⚠️ **Accuracy Risk:** AI may misinterpret ambiguous meeting notes
- ⚠️ **Missing Context:** AI doesn't know institutional processes or participant relationships
- ⚠️ **Deadline Assumptions:** AI may suggest deadlines that aren't realistic
- ⚠️ **Assignment Clarity:** May assign items to wrong people if notes are unclear
- ⚠️ **Tone Calibration:** May not match existing relationship dynamics with participants

**Validation Checklist:**
- [ ] Verify all decisions accurately captured from notes
- [ ] Confirm action item assignments match what was actually agreed
- [ ] Check deadline feasibility given workload and complexity
- [ ] Ensure dependencies between tasks are correctly identified
- [ ] Verify tone is appropriate for your relationship with participants
- [ ] Add any institutional-specific requirements (e.g., forms, approvals)
- [ ] Confirm email recipient list is complete
- [ ] Consider whether anyone should be CC'd (supervisors, department staff)

---

# BLOOM'S TAXONOMY LEVEL 4: ANALYZE
## (Examination and Pattern Recognition)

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

# BLOOM'S TAXONOMY LEVEL 5: EVALUATE
## (Judgment, Assessment, and Decision-Making)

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

## END OF BEST PRACTICES PROMPT LIBRARY

**Document Version:** 1.0  
**Last Updated:** [Date]  
**Next Review:** Quarterly review recommended to incorporate new AI capabilities and evolving research administration needs  

**Feedback:** Please share your experiences using these prompts with [contact information] to inform continuous improvement of this library.
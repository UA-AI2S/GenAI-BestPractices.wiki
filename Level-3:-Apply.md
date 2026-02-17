
<img src="https://github.com/UA-AI2S/GenAI-BestPractices/blob/main/images/Level3.png?raw=true" width=900>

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

**Created:** 02/17/2026. (C. Lizárraga) <br>
**Last Updated:** 02/17/2026 (C. Lizárraga).  <br>

**Feedback:** Please share your experiences using these prompts with _clizarraga @ arizona.edu_ to inform continuous improvement of this library.

_**DISCLAIMER:** **Claude AI** Assisted development of Learning Materials._

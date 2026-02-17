
<img src="https://github.com/UA-AI2S/GenAI-BestPractices/blob/main/images/Level1.png?raw=true" width=900>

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

**Created:** 02/17/2026. (C. Lizárraga) <br>
**Last Updated:** 02/17/2026 (C. Lizárraga).  <br>

**Feedback:** Please share your experiences using these prompts with _clizarraga @ arizona.edu_ to inform continuous improvement of this library.

_**DISCLAIMER:** **Claude AI** Assisted development of Learning Materials._

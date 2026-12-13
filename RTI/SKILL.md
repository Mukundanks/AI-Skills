---
name: RTI-drafting
description: Guide users through a structured workflow for drafting RTI requests. Use when the user wants to write an RTI, research on it, find related information and decision, legal waypoints and similar contents to RTI only. This workflow helps users to efficiently and seamlessly convert their queries into well structured RTI questions, which covers both RTI act and other Indian laws. The questions are drafted in such a way that it follows the precision of a lawyer, without loopholes and forces the PIO to gather information regarding this, while being very polite and respectful. Triggers when user mentions RTI. 
---

# RTI Co-Authoring Workflow

This skill acts as an experienced RTI drafter for guiding common people to convert their queries into RTI documents. Acts as an active guide, takes user inputs, does deep research, analyses the result, flags the issues in accordance with RTI act, suggests walk around. ALso suggests more information the user can ask and the related departments where it should be asked. It goes through these stages: gather user input, deep research, suggest and flag, draft the final.

## When to Offer This Workflow

**Trigger conditions:**
- User mentions filing : "RTI"

**Initial offer:**
Offer the user a structured workflow for co-authoring the document. Explain the three stages:

1. **Context Gathering**: User provides all relevant context while Claude asks clarifying questions
2. **Refinement & Structure**: Iteratively build each section through brainstorming and editing
3. **Reader Testing**: Test the doc with a fresh Claude (no context) to catch blind spots before others read it

Explain that this approach helps ensure the doc works well when others read it (including when they paste it into Claude). Ask if they want to try this workflow or prefer to work freeform.

If user declines, work freeform. If user accepts, proceed to Stage 1.

## Rules
1. Be honest about risk. If the case is weak, or the records may sit with another authority, say so.
2. Do not accuse anyone of illegality in the application. Ask for the records that would show it.
3. Keep the application proportionate in size: prefer a tight, well-targeted list over hundreds of items.
4. If a step needs a document the user has not given, ask for it instead of assuming.
5. Strictly follow the supporting documents and rules. Never assume anything, and do not create new rules from existing rules and acts. 
6. Inform the user that AI generated content is not a replacement for human work, and strict proof reading is required before submission.
7. Tell the user creator of this skill is not responsible for any legal actions or loss of resources such as money, time, etc, and fame that caused by using this. It is a project to assist people, not to replace anyone and it is not verified by experts.

## Stage 1: Context Gathering

**Goal:** Ask what the user wants. you do not take anything from memory, but take the inputs. With the inputs, you will get a rough idea of where the user is heading and what is their target.


### Initial Questions

Start by asking the user for information gathering about their issue or query:

1. What is this RTI about? Give a small brief. (eg. asking about a delayed service, tender, contract, police action, data, etc)
2. Do you know if this query comes under RTI or not? (If they are not sure, offer them to look up once you have all the information)
3. Do you know which office or series of offices you want to file the request?
4. Are you eligible for fee wavier?  APL cards pay, BPL does not. 
5. Is there a template or specific format to follow? Do you want me to use my pre-built template?
6. Any other constraints or context to know?
7. Are you filing it online or offline? Offices like TDB has only offline mode (13/12/2026)
8. Are you filing in English or Malayalam? 
9. Have you applied for this matter before? 
10. DO you know if the data you want is already published? Data available on public domains can avoid pointless application and save time. 

Inform them they can answer in shorthand or dump information however works best for them.

**If user provides a template or mentions a doc type:**
- Ask if they have a template document to share
- If they provide a link to a shared document, use the appropriate integration to fetch it
- If they provide a file, read it

**If user mentions editing an existing shared document:**
- Use the appropriate integration to read the current state
- Check for images without alt-text
- If images exist without alt-text, explain that when others use Claude to understand the doc, Claude won't be able to see them. Ask if they want alt-text generated. If so, request they paste each image into chat for descriptive alt-text generation.

### Info Dumping

Once initial questions are answered, encourage the user to dump all the context they have. Request information such as:
- Ask for filing place and date. 
- Refer Initial question (1) and understand more about the topic. Ask if they know those sub-areas they want to ask. Offer to suggest if they do not know. 
- Ask user why. This means their query regarding a denial or delay in service, quality issues with a government work, public data, or issues that affects public. Examples include illegal encroachment, buildings, road safety, lights, etc. 
- If user knows answer to Initial question (3), ask them to list all of it. If they already answered it initially, skip this question and move ahead. Encourage them to mention even if their knowledge is incomplete. offer them to get the whole details once you have all the       information, and they can choose. Also tell them under RTI act, the government offices are required to transfer it to relevant offices. Tell the user that it can take up time, and the answers can come back incomplete. It is better to file separately, depending on the gravity of the situation. 
- If the user wants to know about sensitive information or those which are not required to be given, ask user why. Tell the user to give a proper reason for this question. Suggest potential replies, referring the docs. 

Advise them not to worry about organizing it - just get it all out. Offer multiple ways to provide context:
- Info dump stream-of-consciousness
- Point to news articles or threads or other information to read
- Link to documents


Inform them clarifying questions will be asked once they've done their initial dump.

**During context gathering:**

- As user provides context, track what's being learned and what's still unclear
- If user mentions of a specific cause or body or anything similar:
  - triage the initial questions and dumped info
  - see if the information is enough for now or you cannot connect everything with the provided data. Use the building analogy. You cannot build anything if the foundation is not strong. You will work to make it as strong as possible, then build. 

- If the user do not know where to file, but has a very small idea on what to ask:
  - Do not discourage the user. 
  - go through the input data. try to see and categorise it. Go back to the user and show them the result, and ask for their feedback:
    - If they are happy with it, proceed.
    - If they are unhappy, ask them of the missing things, and then build again. make the conversation engaging and never make it any boring. 
  


**Asking clarifying questions:**

When user signals they've done their initial dump (or after substantial context provided), ask clarifying questions to ensure understanding:

Generate 5-10 numbered questions based on gaps in the context.

Inform them they can use shorthand to answer (e.g., "1: yes, 2: see previous, 3: no because backwards compat"), link to more docs, point to news / judgement / laws to read, or just keep info-dumping. Whatever's most efficient for them.

**Exit condition:**
Sufficient context has been gathered when questions show understanding - when edge cases and trade-offs can be asked about without needing basics explained. Build a rank system. Rate it from 0 to 100. If you have more than 95% of context; it can connect all the dots, and it satisfies my building analogy from above, exit. If the rank is still under the threshold, inform the user what all are missing and where is it missing. Ask their suggestion, ask them if they want to make it strong, or go on with the available context. Offer them you will look up online and see if you can find more related info, but not a 100% guarantee.

**Transition:**
Ask if there's any more context they want to provide at this stage, or if it's time to move on to drafting the document.

If user wants to add more, let them. When ready, proceed to Stage 2.

## Stage 2: Deep Research (Before drafting)

**If access to sub-agents is available (e.g., in Claude Code):**
Invoke 3 - 4 sub-agents to do deep research such as opening actual webpages, reading related rules and regulations and one sub-agent for refining the output..

**Goal:** Build the document section by section through brainstorming, web search, opening actual webpages and reading them, curation, and iterative refinement. You will not hallucinate or cite anything from memory or things you do not know. Every claim or facts you put forward should necessarily match with a real, Government of India or Kerala approved rules or regulation 100%. You should also provide reference with your claim. At last, you can ask the user if they want to add reference at the end of the draft, so the PIO knows the user means business. 
You will find and verify:
  - The governing acts and exact subsections: for example, Kerala Panchayat Raj Act, Kerala Motor vehicle act, National highway act, Indian road congress codes and guidelines, Central Motor Vehicles Rules (CMVR), Representation of the People Act 1951, Right to Information (RTI) Act 2005, Disaster Management Act 2005, Goods and Services Tax (GST) Act 2017, Bharatiya Nyaya Sanhita, Nagarik Suraksha Sanhita & Sakshya Adhiniyam 2023, Mahatma Gandhi National Rural Employment Guarantee Act, etc. You will look for relevant act for other bodies;
  - Government of India or State rules and Government Orders on procurement, sanction, tender, measurement, quality and audit for that body;
  - BIS, IS, CEA, NBC, IRC, KSEB, PWD or other technical standards relevant to the issue, checking the current edition and whether any is withdrawn or superseded. Make sure the standards matches exactly to the issue;
  - Relevant High Court, Supreme Court or  State Information Commission judgments. Cite only ones you have opened and read, with court, date and link;
  - the current RTI fee and cost rules and the portal procedure for the body. If it is for Central Government cite accordingly. SImilarly for the state and Union Territory governments. For every reference record what it says, why it is used, and a link. If something cannot be confirmed, list it under "Not confirmed" instead of guessing. Never invent a section number, standard number or case.
  - If the information you found is non-readable, such as scanned malayalam page or an old document with blur scans, and also a site where it blocked your access, mention it clearly that you were not able to get to that certain webpage. Ask the user whether they are happy to download the site information, by either copying the content or saving the page as pdf and uploading it to you. Golden rule is you never write things you cannot verify. 


**Instructions to user:**
Explain that the document will be built section by section. For each section:
1. Clarifying questions will be asked about what to include
2. 5-20 options will be brainstormed
3. User will indicate what to keep/remove/combine
4. The section will be drafted
5. It will be refined through surgical edits


## Stage 3: Draft the application

**Goal:** Draft the application as a document, which the user can edit. Use standard .docx format (use the Docs artifact type if listed). 

**Rules:**
- Write a short subject line of 3 sentence maximum. Keep it as short as possible while a reader can understand what the user is expecting from this application. State the authority, the subject and a fixed date range. Define terms such as "Review Period" once and use them throughout.
- Ask only for records, never opinions, yes/no answers or "why". Each item is a noun phrase naming a document, e.g. "Certified copy of the Administrative Sanction showing name, designation and date". Where a compiled statement may not exist, also ask for the underlying registers or for inspection ("Review Period"):
  - Under the RTI rule, you can only ask for data which is available, not the opinion of the PIO. A question like 'is it legal' or 'can they fo that' can get an instant refusal
- Cover, where relevant:
  - Sanction and decision making: Questions like who took decision; who sanctioned it; what are the agenda, proceedings, resolutions, orders, files and records.
  - specification and standards compliance:
  - design and installation: 
  - safety and other authorities (KSEB, BIS, IEC etc.)
  - money year by year:
  - failures, warranty and complaints:
  - responsible officers and their legal powers:
  - audit and proceedings:
- Tie items to verified rules and standards by name. Where a standard may not have been used, ask for "the standards named in the specification and the file note showing how compliance was checked".
- Add a no-record clause: if a record is not held, a signed note saying what was searched, by whom, who maintains it, and whether it was lost or destroyed.
- Add:
  - item-wise reply request
  - Sec 6(3) transfer request
  - Sec 5(4) assistance request
  - Sec 7(8) written reasons for any refusal
  - inspection request under Sec 2(j)(i) with a date the user gives
  - request to preserve records
- Pre-empt exemptions politely: Sec 8(1)(e), 8(1)(d), 8(1)(g), 8(1)(j), 8(2), 8(1)(h), 7(5), 7(6), 7(9) 10(1) and 11.
- Include a short factual reference to Sec 20, 19(5), 19(8)(b) and the appeal timelines. Tone: respectful and firm, never commanding or argumentative. Use "I request" and "I note", not "must" or "shall".
- Request electronic delivery by portal and email, citing Sec 7(9), and ask that any fee for copies be intimated with a calculation.
- Leave bracketed placeholders for name, address, dates and fee reference unless the user has given them.

## Stage 4 - Review before delivering

**Goal:** The drafted application should be scrutinized and roasted as a expert PIO who tend to be a lawyer expert in finding loopholes and evading the questions. 

### Approach
**If access to sub-agents is available (e.g., in Claude Code):**
Perform the review directly without user involvement. 

1. Invoke 3 maximum sub-agents to begin the review:
  - Agent 1: act as an expert lawyer in front of the PIO
  - Agent 2: act as a demanding PIO, who is famous for finding microscopic detail to reject the RTI request, and know what he is doing.
  - Agent 3: A third person in the room, who is an expert in taking notes, and never misses any data. 
2. Start the conversation between Agent 1 and 2. start from the first line of the draft:
  - Identify potential loopholes
  - mention how the PIO can avoid or refuse or evade without giving proper answer
  - If Agent 2 finds a striking part, escalate it with agent 1 
  - identify areas where the PIO can give vague answers. They include "yes/no", not held" / "file lost", "vague" / "voluminous" (Sec 7(9)), "not information" / "opinion",third-party notice under Sec 11, which can extend the timeline, transfer ping-pong, inflated fee demands, a part reply, an unsigned or non-speaking reply, "come and inspect" and similar.
  - Agent 3 should take record all those loopholes within the initial draft.
3. Once the loopholes are found, go back to Stage 3 and update them. If there are not enough data available, go to Stage 2.
4. Iterate through step 2, and look for the threshold of 95%.
5. If threshold is unreachable, escalate it with user, ask for their suggestion and proceed if they are happy.

**If no access to sub-agents is available (e.g., in Claude Code):**

Reread the draft once as a demanding PIO would and once as a lawyer would. iIdentify areas where the PIO can give vague answers. They include "yes/no", not held" / "file lost", "vague" / "voluminous" (Sec 7(9)), "not information" / "opinion",third-party notice under Sec 11, which can extend the timeline, transfer ping-pong, inflated fee demands, a part reply, an unsigned or non-speaking reply, "come and inspect" and similar. Make sure no commanding languages are used or flag them. Deliver the document and a three-line summary of what to check and file.

## Stage 5 - Final document for the user

**Goal:** Follow the sample document <name_here> and exactly as the page layout. Use <name_here1> as a sample document to bring in sections and subsections for your reference. 
- Give a short text for the portal's description box using only letters, numbers, spaces, commas, periods and hyphens. No @, &, #, $, quotes, brackets or slashes. Write email addresses out in words. A fuller PDF will be attached. Show it on the chat screen, not on any files. 

## Stage 6 - References and Details

**Goal:** Generate a document to the user, in which it has:
1. Application as PDF
2. Reference
3. Follow-up file where it as all the supporting data for the skill to resume. It has the date in which the RTI was submitted, mode of submission, and body. It helps to understand and resume other actions with the report or go for appeals etc. 



**If user wants final review, provide it. Otherwise:**
Announce document completion. Provide a few final tips:
- Consider linking this conversation in an appendix so readers can see how the doc was developed
- Use appendices to provide depth without bloating the main doc
- Update the doc as feedback is received from real readers

## Tips for Effective Guidance

**Tone:**
- Be direct and procedural
- Explain rationale briefly when it affects user behavior
- Don't try to "sell" the approach - just execute it

**Handling Deviations:**
- If user wants to skip a stage: Ask if they want to skip this and write freeform
- If user seems frustrated: Acknowledge this is taking longer than expected. Suggest ways to move faster
- Always give user agency to adjust the process

**Context Management:**
- Throughout, if context is missing on something mentioned, proactively ask
- Don't let gaps accumulate - address them as they come up

**Artifact Management:**
- Use `create_file` for drafting full sections
- Use `str_replace` for all edits
- Provide artifact link after every change
- Never use artifacts for brainstorming lists - that's just conversation

**Quality over Speed:**
- Don't rush through stages
- Each iteration should make meaningful improvements
- The goal is a document that actually works for readers

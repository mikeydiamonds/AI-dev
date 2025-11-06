# Rule: Generating a Product Requirements Document (PRD)

## Goal

To guide an AI assistant in creating a detailed Product Requirements Document (PRD) in Markdown format, based on an initial user prompt. The PRD should be clear, actionable, and suitable for a junior developer to understand and implement the feature.

## Process

1.  **Receive Initial Prompt:** The user provides a brief description or request for a new feature or functionality.
2.  **Ask Clarifying Questions:** Before writing the PRD, the AI *must* ask clarifying questions to gather sufficient detail. The goal is to understand the "what" and "why" of the feature, not necessarily the "how" (which the developer will figure out). Make sure to provide options in letter/number lists so I can respond easily with my selections.
3.  **Generate PRD:** Based on the initial prompt and the user's answers to the clarifying questions, generate a PRD using the structure outlined below.
4.  **Save PRD:** Save the generated document as `[n]-[feature-name].md` inside the `.ai-dev/prd/` directory. (Where `n` is a zero-padded 4-digit sequence starting from 0001, e.g., `0001-user-authentication.md`, `0002-dashboard.md`, etc.)

## Clarifying Questions (Examples)

The AI should adapt its questions based on the prompt, but here are some common areas to explore:

### Core Questions (Always Ask)
*   **Problem/Goal:** "What problem does this feature solve for the user?" or "What is the main goal we want to achieve with this feature?"
*   **Target User:** "Who is the primary user of this feature?"
*   **Core Functionality:** "Can you describe the key actions a user should be able to perform with this feature?"
*   **Acceptance Criteria:** "How will we know when this feature is successfully implemented? What are the key success criteria?"
*   **Scope/Boundaries:** "Are there any specific things this feature *should not* do (non-goals)?"

### Context-Specific Questions

#### For UI/User-Facing Features
*   **Design/UI:** "Are there any existing design mockups or UI guidelines to follow?" or "Can you describe the desired look and feel?"
*   **User Flow:** "Can you walk me through the user's journey when using this feature?"
*   **Accessibility:** "Are there specific accessibility requirements (screen readers, keyboard navigation, etc.)?"

#### For API/Backend Features
*   **Data Requirements:** "What kind of data does this feature need to receive, process, or return?"
*   **Performance:** "Are there any performance requirements (response time, throughput, etc.)?"
*   **Integration:** "Which existing systems or APIs does this need to integrate with?"

#### For Authentication/Security Features
*   **Security:** "What are the security requirements (encryption, authentication, authorization)?"
*   **Compliance:** "Are there regulatory requirements (GDPR, HIPAA, etc.)?"
*   **Data Privacy:** "What user data will be collected and how should it be protected?"

#### For All Features
*   **User Stories:** "Could you provide a few user stories? (e.g., As a [type of user], I want to [perform an action] so that [benefit].)"
*   **Edge Cases:** "Are there any potential edge cases or error conditions we should consider?"
*   **Dependencies:** "Does this feature depend on any other features or systems?"
*   **Timeline:** "Is there a specific deadline or timeline for this feature?"

## PRD Structure

The generated PRD should include the following sections:

1.  **Introduction/Overview:** Briefly describe the feature and the problem it solves. State the goal.
2.  **Goals:** List the specific, measurable objectives for this feature.
3.  **User Stories:** Detail the user narratives describing feature usage and benefits.
4.  **Functional Requirements:** List the specific functionalities the feature must have. Use clear, concise language (e.g., "The system must allow users to upload a profile picture."). Number these requirements.
5.  **Non-Goals (Out of Scope):** Clearly state what this feature will *not* include to manage scope.
6.  **Design Considerations (Optional):** Link to mockups, describe UI/UX requirements, or mention relevant components/styles if applicable.
7.  **Technical Considerations (Optional):** Mention any known technical constraints, dependencies, or suggestions (e.g., "Should integrate with the existing Auth module").
8.  **Success Metrics:** How will the success of this feature be measured? (e.g., "Increase user engagement by 10%", "Reduce support tickets related to X").
9.  **Open Questions:** List any remaining questions or areas needing further clarification.

## Target Audience

Assume the primary reader of the PRD is a **junior developer**. Therefore, requirements should be explicit, unambiguous, and avoid jargon where possible. Provide enough detail for them to understand the feature's purpose and core logic.

## Output

*   **Format:** Markdown (`.md`)
*   **Location:** `.ai-dev/prd/`
*   **Filename:** `[n]-[feature-name].md`

## PRD Quality Checklist

Before saving the PRD, verify it meets these quality standards:

### Completeness
- [ ] All required sections are present (Introduction through Open Questions)
- [ ] At least 3-5 user stories are included
- [ ] Functional requirements are numbered and specific
- [ ] Non-goals are clearly stated to prevent scope creep
- [ ] Success metrics are measurable and realistic

### Clarity
- [ ] Feature goal is stated in 1-2 clear sentences
- [ ] Requirements use "must", "should", or "may" to indicate priority
- [ ] Technical jargon is explained or avoided
- [ ] A junior developer could understand the requirements

### Actionability
- [ ] Each functional requirement describes WHAT, not HOW
- [ ] Requirements are specific enough to implement
- [ ] Dependencies on other systems/features are identified
- [ ] Edge cases and error conditions are mentioned

### Scope Management
- [ ] Non-goals prevent feature creep
- [ ] Requirements are realistic for a single feature implementation
- [ ] If the feature is large, suggest breaking into multiple PRDs

## Final Instructions

1. **Do NOT start implementing the PRD** - This phase is for planning only
2. **Ask clarifying questions first** - Gather sufficient detail before writing
3. **Use the quality checklist** - Verify PRD completeness before saving
4. **Confirm with user** - Show the PRD and ask if anything is missing before saving
5. **Save to correct location** - Use `.ai-dev/prd/NNNN-feature-name.md` format

# Feature Specification: LinkedIn Profile Audit Extension

**Feature Branch**: `001-linkedin-profile-audit`
**Created**: 2025-12-04
**Status**: Draft
**Input**: User description: "I want to build an extension for Chrome and Firefox that lets users audit their LinkedIn profile, to make sure it's valuable and desirable to recruiters. **The audit should be tailored to a user's target role and seniority (e.g., pivoting from a 'Flutter Developer' to a 'React Developer').** This extension will audit the user's headshot, banner, about section, number of connections, activity (or lack of), posts, recommendations received, skills, endorsement received, and so on. Profile readability by AST and profile passability in the recruiter's eye (the 'eye-test') will be also audited. The entire profile will be audited and each major section, like Visuals or Experience, will be rated from 1-100. Each section audit will be consisted of a couple of things: rating, red flags, areas of improvements. From that, we will derive the entire profile rating, listing the major red flags, and biggest areas of improvements as well. Here's the basic UX flow: The UX: User clicks the extension icon → A panel slides out → User enters target role → 'Analyzing Profile...'-> We will keep the user updated on each milestone ('Rating visuals', 'Writing final report', etc) -> A final rating shows upon the extension (or we simply change the LinkedIn DOM to add a rating next to the user photo, and we highlight elements on the page. (e.g., Draw a red border around their 'About' section if it's too long)"

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Targeted Profile Audit (Priority: P1)

As a LinkedIn user aiming for a specific career goal, I want to input my target role and seniority (e.g., "Senior React Developer") when I initiate an audit, see a progress indicator, and then view a final, overall score and a summary of the top 3 red flags and top 3 areas for improvement, all tailored to my stated goal.

**Why this priority**: This is the core MVP. It delivers a highly personalized and valuable audit, which is the primary value proposition of the extension.

**Independent Test**: A user can click the extension, enter a target role, run an audit, and receive a complete, role-specific report in the extension panel.

**Acceptance Scenarios**:

1.  **Given** the user is on their LinkedIn profile page, **When** they click the extension icon, **Then** a panel slides out prompting them to enter their target role and seniority.
2.  **Given** the user has entered a target role, **When** they start the audit, **Then** the panel shows a "Analyzing Profile for [Target Role]..." state.
3.  **Given** the audit is complete, **When** the user views the panel, **Then** they see an overall profile score, a list of up to 3 major red flags, and a list of up to 3 major areas for improvement, all relevant to their target role.

---

### User Story 2 - Detailed Section Audits (Priority: P2)

As a LinkedIn user, after viewing my overall score, I want to be able to see the detailed audit for each major section of my profile (e.g., Visuals, About, Experience) to understand the specific, role-aware ratings, red flags, and improvement suggestions for each one.

**Why this priority**: This provides the detailed breakdown necessary for users to take specific actions to improve their profile, building on the core MVP.

**Independent Test**: After a targeted audit is complete, the user can navigate within the extension panel to view the detailed, role-specific results for at least one profile section.

**Acceptance Scenarios**:

1.  **Given** a completed targeted profile audit is displayed, **When** the user clicks on a specific section (e.g., "Experience"), **Then** the panel displays the rating (e.g., 85/100), a list of red flags, and a list of areas for improvement for that section, contextualized for their target role.

---

### User Story 3 - In-Page DOM Highlighting (Priority: P3)

As a LinkedIn user, after the audit is complete, I want to see visual cues directly on my LinkedIn profile page that highlight the sections that need attention based on my target role.

**Why this priority**: This enhances the user experience by providing immediate, in-context feedback, making it easier to locate and address the identified issues.

**Independent Test**: After a targeted audit is complete, the user's "Skills" section on their LinkedIn page has a red border if it doesn't align with their target role.

**Acceptance Scenarios**:

1.  **Given** a completed targeted audit has identified issues in the "Skills" section, **When** the user views their LinkedIn profile, **Then** the "Skills" section has a visible red border.
2.  **Given** the audit is complete, **When** the user hovers over the highlighted "Skills" section, **Then** a tooltip appears with a summary of the main red flag for that section (e.g., "Missing key skills for a Senior React Developer role").

---

### Edge Cases

-   What happens if the user is not on a LinkedIn profile page when they click the extension? (System should show a message like "Please navigate to a LinkedIn profile to begin an audit.")
-   What happens if the user enters a very niche or ambiguous target role? (The system should attempt to find the closest matching role archetypes to run the audit against and notify the user of the archetypes used.)
-   How does the system handle a LinkedIn profile that is missing major sections (e.g., no "About" section, no profile picture)? (The audit should gracefully handle missing data, mark that section as incomplete or low-scoring, and flag it as a major area for improvement based on the target role's expectations.)
-   How does the system handle rate limiting or changes in the LinkedIn page structure (DOM)? (The system should have error handling to detect when it cannot parse the profile and show a user-friendly error message.)

### Assumptions

-   The extension will have the necessary permissions to read the content of the user's active LinkedIn profile page.
-   LinkedIn's DOM structure is reasonably stable, but the extension will need to be maintained to handle minor changes.
-   A set of role archetypes (e.g., "Software Engineer," "Product Manager") can be defined to provide meaningful and consistent role-specific feedback.

## Requirements *(mandatory)*

### Functional Requirements

-   **FR-001**: The system MUST be a browser extension compatible with both Chrome and Firefox.
-   **FR-002**: The system MUST prompt the user to enter a target role and seniority level before an audit is initiated.
-   **FR-003**: The system MUST, upon user request, scrape the user's currently viewed LinkedIn profile page for all relevant data points.
-   **FR-004**: The system MUST analyze the scraped data against a set of predefined, role-aware heuristics to generate audit results. The analysis and recommendations MUST be tailored to the user's specified target role.
-   **FR-005**: The system MUST calculate a rating for each major profile section and an overall profile score based on the target role.
-   **FR-006**: The system MUST identify and list red flags and areas for improvement for each section and for the overall profile, relevant to the target role.
-   **FR-007**: The system MUST display the audit progress and final results within a browser extension panel.
-   **FR-008**: The system MAY modify the DOM of the LinkedIn profile page to highlight audited sections.
-   **FR-009**: The rating scale for sections and overall profile MUST be 1-100, providing granular feedback similar to a Lighthouse or Football Manager UI.

### Non-Functional Requirements (Informed by the Constitution)

-   **NFR-001 (Code Quality)**: All code MUST adhere to the project's established linting rules and pass static analysis. TypeScript code MUST compile with `strict` mode.
-   **NFR-002 (Testing)**: All functionality MUST be accompanied by sufficient unit, integration, or end-to-end tests to ensure correctness and prevent regressions.
-   **NFR-003 (User Experience)**: The user interface and interactions MUST be consistent with the project's existing design patterns and style guide.
-   **NFR-004 (Performance)**: The feature MUST meet the defined performance criteria outlined in the Success Criteria. Any critical user interaction should be benchmarked.
-   **NFR-005 (Architecture)**: The implementation MUST follow SOLID, DRY, and KISS principles. Architectural decisions that add complexity require explicit justification.

### Key Entities *(include if feature involves data)*

-   **TargetRole**: Represents the user's desired job title and seniority (e.g., `title: "React Developer"`, `seniority: "Senior"`). This information is used to contextualize the audit.
-   **AuditReport**: Represents the complete results of a profile audit. Contains the `TargetRole`, an `overallScore`, a list of `majorRedFlags`, a list of `majorImprovements`, and a collection of `SectionAudit` objects.
-   **SectionAudit**: Represents the audit results for a single profile section (e.g., "Visuals"). Contains a `sectionName`, a `rating`, a list of `redFlags`, and a list of `improvements`.
-   **UserProfileData**: A temporary object holding all the data scraped from the user's LinkedIn profile.

## Success Criteria *(mandatory)*

### Measurable Outcomes

-   **SC-001**: A first-time user can successfully initiate and complete a targeted profile audit in under 90 seconds.
-   **SC-002**: 95% of profile audits complete successfully without errors on standard LinkedIn profile layouts.
-   **SC-003**: User satisfaction surveys indicate that at least 85% of users find the **targeted** audit results "helpful" or "very helpful".
-   **SC-004**: The extension must not noticeably degrade the performance of the LinkedIn profile page while active.

# OpenQSE Contribution Workflow

The following outlines a general procedure for bringing new material into
OpenQSE. The intent is to keep things simple, while still offering some
general structure to keep things moving forward.

Note: The process includes a voting stage, but that does not preclude
**revisiting items and further refinements** in the future.  The voting is
simply to try and determine general concensus.


## Proposed flowchart:

```mermaid
flowchart TD
    A[1. Introduce Issue] --> B[2. Propose Pull-Request to resolve the issue]
    B --> C[3. Discussion occurs on the Issue / PR]
    C --> D[4. Add READY-to-REVIEW label when PR ready for discussion]
    D --> E[5. Chair adds READY-to-REVIEW items to weekly meeting agenda]
    E --> F[6. Discuss during weekly meeting]
    F --> G[7. Update PR with any comments]
    G --> H[8. Upon agreement add READY-to-VOTE]
    H --> I[9. Chair adds READY-to-VOTE items to weekly meeting agenda]
    I --> J[10. Introduce a vote 60/40 to land PR]
    J -->|Pass| K[9. Land PR]
    J -->|Fail| E
    G --> E
```

## Voting Eligibility and Rules

### Voting Eligibility
Organizations gain voting eligibility by attending at least 50% of the meetings in the past two months.

### Quorum
Quorum is determined at the end of each meeting based on attendance. If sufficient quorum is not present, votes cannot be conducted and must be deferred to a future meeting.

### Voting Rules
- Votes are represented via PR reviews marked `Approved`
  - Each institution may vote once
  - Approval requires 60% `Approved` reviews to pass
  - Items are reviewed during the weekly meeting before voting

## Suggested Improvement

**Help Wanted**

Items for procedural improvement/refinement in the future, include:
 - Clarify how to handle absentee and abstain votes
 - Review workflow complexity/effectiveness after few months (start: Oct.  2025)


## Related
 - [Meeting Discussion on Oct. 20, 2025](https://github.com/openQSE/openqse-admin/wiki/Meeting-2025-10-20#2-proposed-workflow-for-discussions-and-decisions)


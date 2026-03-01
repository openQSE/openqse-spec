# Governance of the OpenQSE Project

All information in this document is pursuant to the OpenQSE Technical
Charter. In case of any conflict or difference in language, the OpenQSE
Technical Charter takes priority over this document.

---

## Technical Steering Committee

### Role

The role of the Technical Steering Committee (TSC) is to provide technical
direction to the project. The TSC will vote on any matters on which the
community is unable to reach consensus.

---

### Membership

Members can be added to the TSC by a majority vote of the TSC. Members may
be removed from the TSC by a two-thirds (2/3) vote of the TSC. If a TSC
member has been inactive for over six (6) months, the TSC must hold a vote
on whether to remove that member from the TSC.

#### Current Membership

- Travis Humble (@travishumble), ORNL
- Mitsuhisa Sato (@), RIKEN
- Miwako Tsuji (@miwakotsuji), RIKEN
- Ermal Rrapaj (@ermalrrapaj), LBL
- Katie Klymko (@kklymko), LBL
- Laura Schulz (@), ANL
- Martin Schulz (@schulzm), TUM

---

### TSC Chair

The TSC will elect a chair. The TSC chair runs TSC meetings and may make
interim decisions on urgent matters on behalf of the TSC, which may be
reviewed by the TSC at its next meeting.

#### Current Chair

- Amir Shehata (@amirshehataornl), ORNL

---

### Meetings and Notes

The TSC meets at 9:00 AM Pacific Time on the first Thursday of every
month. These meetings are open to the public and are held virtually.

Meeting notes can be found in the `tsc-meeting-notes` directory in this
repository.

---

## Other Public OpenQSE Fora

### Weekly Meetings

Public OpenQSE community meetings are held every Monday, alternating
between 9:00 AM Pacific Time and 4:00 PM Pacific Time. These meetings are
held virtually over Microsoft Teams.

---

### OpenQSE Slack

The OpenQSE project uses Slack for day-to-day communication. Invitations
to the Slack instance are publicly available at:

- https://slack.openqse.io

---

### OpenQSE GitHub

OpenQSE issues, pull requests, and long-term discussions are tracked on
the OpenQSE GitHub organization. Upcoming high-impact changes have their
own pinned discussions.

---

### Announcements

The OpenQSE mailing list is an announcements-only list. OpenQSE is
planning to create a linkedin account:

- https://github.com/OpenQSE

---

## Sub-Working Groups

Sub-Working Groups (sub-WGs) are focused, community-driven bodies tasked with
developing specification content for a particular software layer or technical
area. They operate under the authority of the TSC and report their progress to
the broader community.

This model is inspired by the [MPI Forum](https://www.mpi-forum.org), which
organizes its standardization work into topic-scoped working groups with named
leads and open participation.

---

### Formation

Any community member may propose a sub-WG by opening a GitHub issue in this
repository describing:

- The proposed name and technical scope
- The initial leads (one or two named individuals)
- The expected deliverable (e.g., a draft specification section, a set of terms,
  a sequence diagram)

The TSC will review the proposal at its next regular meeting. Formation requires
a majority vote of the TSC.

---

### Leadership

Each sub-WG is led by one or two **leads** who are responsible for:

- Organizing and facilitating sub-WG meetings
- Keeping notes and ensuring outputs are tracked in GitHub
- Reporting progress to the TSC and the weekly community meeting as needed

Leads are identified in the formation proposal and confirmed by the TSC. Any
community member may volunteer to become a lead; changes to leadership require
TSC notification. Active leads are tracked in the **wg-leads** GitHub team (see
[Teams in the OpenQSE Organization](#teams-in-the-openqse-organization)).

---

### Membership

Sub-WG participation is open to all community members. There are no formal
membership requirements. Voting eligibility within a sub-WG follows the same
rule as the main group: attendance at 50% or more of sub-WG meetings in the past
two months.

---

### Operation

Sub-WGs set their own meeting cadence and communication channels. Leads are
expected to:

- Maintain a publicly accessible record of meetings and decisions (e.g., notes
  in a GitHub directory or wiki)
- Follow the [OpenQSE Contribution
  Workflow](../procedures/contribution_workflow.md) when submitting deliverables
  for community review and vote

Sub-WGs do not have independent authority to ratify specification content.
Outputs must go through the standard contribution workflow (PR, discussion,
vote) at the main community level.

---

### Lifecycle

A sub-WG may be in one of three states:

- **Active**: meeting regularly and producing work
- **On Hold**: paused but available for future reactivation (inspired by MPI
  Forum practice); leads notify the TSC when a sub-WG moves to this state
- **Dissolved**: formally closed by a TSC majority vote, typically when the
  scope is complete or the sub-WG has been inactive for more than six months
  with no plan to resume

A sub-WG transitions from Active to On Hold by notifying the TSC. Reactivation
from On Hold requires only a notification to the TSC (no new vote needed).
Dissolution is permanent and requires a TSC vote.

---

### Current Sub-Working Groups

*No sub-working groups have been formed yet. This section will be updated as
sub-WGs are established.*

---

## Teams in the OpenQSE Organization

### Administrative Access to the GitHub Repository

Only members of the TSC may have administrative access to the OpenQSE
repository. TSC members will be given access as needed. This list is not
generally published for operational security reasons.

---

### Other Teams within the OpenQSE Organization

There are other teams within the OpenQSE GitHub organization that control
access to various permissions on the repository. These teams include:

- **tsc**: See above
- **openqse-releasers**: Can create a new release of OpenQSE
- **merge-to-develop**: Can merge an approved pull request to OpenQSE
- **triage**: Can triage pull requests and issues in the OpenQSE repository
- **maintainers**: Any user registered to be the maintainer for a package in
  OpenQSE
- **wg-leads**: Leadership of an active sub-working group

See the relevant teams in the OpenQSE GitHub repository for membership of
these teams. Membership in these teams is controlled by the TSC.

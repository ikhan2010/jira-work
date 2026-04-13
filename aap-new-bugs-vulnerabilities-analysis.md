# AAP New Bugs & Vulnerabilities Analysis

**Date:** 2026-04-13  
**Source:** [Jira Filter #13362](https://redhat.atlassian.net/issues/?filter=13362)  
**JQL:** `project = AAP AND issueType in (Bug, Weakness, Vulnerability) AND Status = New AND priority = Undefined`

---

## Summary

50 tickets currently sit in **New** status with **Undefined** priority in the AAP project. This analysis breaks down the composition, patterns, and risks in this backlog.

| Metric | Value |
|--------|-------|
| Total tickets | 50 |
| CVE/Vulnerability tickets | 46 (92%) |
| Functional bug tickets | 4 (8%) |
| Assigned | 0 |
| Triaged (priority set) | 0 |
| Components tagged | 0 |

---

## Key Insights

### 1. Overwhelmingly CVE/Vulnerability-Driven (92% of tickets)

46 out of 50 tickets are CVE-related vulnerabilities. Only 4 are functional bugs. This filter is essentially a **security triage backlog**.

### 2. Three CVEs Dominate, Two Are Critical

| CVE | Tickets | Vulnerability |
|-----|---------|---------------|
| **CVE-2026-32280** | 22 | Go: DoS via certificate chain building |
| **CVE-2026-32283** | 22 | Go crypto/tls: DoS via TLS 1.3 key update messages |
| **CVE-2025-62718** | 2 | Axios: SSRF and proxy bypass via hostname normalization |

The two Go CVEs (32280, 32283) account for **44 of 50 tickets** and affect the exact same set of components -- this is a single Go runtime vulnerability wave hitting every Go-dependent component across AAP 2.4, 2.5, and 2.6.

### 3. Massive Ticket Duplication / Explosion

Each CVE is filed separately per **component x version** combination, creating a 1-to-many fan-out:

| Component | CVE Tickets |
|-----------|-------------|
| receptor | 6 |
| python3.12-grpcio | 6 |
| python3.11-grpcio | 6 |
| automation-gateway-proxy (incl. openssl variants) | 8 |
| galaxy-ng (python3.11 + 3.12) | 8 |
| platform-operator-bundle | 4 |

This suggests the CVE filing process creates per-component tickets rather than consolidated tracking, which inflates the "New" backlog significantly.

### 4. All 50 Tickets Are Unassigned + Undefined Priority

Every single ticket has:

- **Status:** New -- no triage has happened
- **Priority:** Undefined -- no severity assessment
- **Assignee:** Unassigned -- no one is working them
- **Components:** None -- no component tagging beyond the summary text
- **Labels:** None -- no labels applied

This points to a **triage gap** -- these tickets appear to be auto-generated (likely by a vulnerability scanner) and are sitting in the backlog untouched.

### 5. The 4 Functional Bugs Are All Related

The non-CVE bugs form a coherent cluster:

| Key | Summary |
|-----|---------|
| AAP-71671 | Upgrade 2.4 to 2.6 breaks hub (galaxy-ng package version mismatch) |
| AAP-71571 | Workflow Visualizer doesn't show overridden values set to 0/blank |
| AAP-71570 | WFJT node limit not respected when removed and JT has a pre-filled one |
| AAP-71569 | WFJT node not properly inheriting JT values in specific cases |

Three of these (71571, 71570, 71569) are clearly related **WFJT parameter inheritance/override bugs** -- likely sharing the same root cause.

### 6. Spans Three AAP Major Versions

The CVEs affect **AAP 2.4, 2.5, and 2.6**, meaning fixes need to be backported or coordinated across all supported versions.

---

## Full Ticket List

### CVE-2026-32280 -- Go DoS via Certificate Chain Building (22 tickets)

| Key | Affected Component |
|-----|--------------------|
| AAP-71635 | receptor |
| AAP-71634 | python3.12-grpcio |
| AAP-71633 | python3.12-galaxy-ng |
| AAP-71632 | python3.11-grpcio |
| AAP-71631 | python3.11-galaxy-ng |
| AAP-71630 | automation-gateway-proxy-openssl32 |
| AAP-71629 | automation-gateway-proxy-openssl30 |
| AAP-71628 | automation-gateway-proxy |
| AAP-71627 | receptor |
| AAP-71626 | python3x-grpcio |
| AAP-71625 | python3.12-grpcio |
| AAP-71624 | python3.11-grpcio |
| AAP-71623 | python-grpcio |
| AAP-71621 | ansible-automation-platform-26/receptor-rhel9 |
| AAP-71620 | ansible-automation-platform/platform-operator-bundle |
| AAP-71619 | ansible-automation-platform/platform-operator-bundle |
| AAP-71618 | receptor |
| AAP-71617 | python3.12-grpcio |
| AAP-71616 | python3.12-galaxy-ng |
| AAP-71615 | python3.11-grpcio |
| AAP-71614 | python3.11-galaxy-ng |
| AAP-71613 | automation-gateway-proxy |

### CVE-2026-32283 -- Go crypto/tls DoS via TLS 1.3 Key Updates (22 tickets)

| Key | Affected Component |
|-----|--------------------|
| AAP-71658 | ansible-automation-platform-26/receptor-rhel9 |
| AAP-71657 | ansible-automation-platform/platform-operator-bundle |
| AAP-71656 | ansible-automation-platform/platform-operator-bundle |
| AAP-71654 | receptor |
| AAP-71653 | python3.12-grpcio |
| AAP-71652 | python3.12-galaxy-ng |
| AAP-71651 | python3.11-grpcio |
| AAP-71650 | python3.11-galaxy-ng |
| AAP-71649 | automation-gateway-proxy |
| AAP-71648 | receptor |
| AAP-71647 | python3.12-grpcio |
| AAP-71646 | python3.12-galaxy-ng |
| AAP-71645 | python3.11-grpcio |
| AAP-71644 | python3.11-galaxy-ng |
| AAP-71643 | automation-gateway-proxy-openssl32 |
| AAP-71642 | automation-gateway-proxy-openssl30 |
| AAP-71641 | automation-gateway-proxy |
| AAP-71640 | receptor |
| AAP-71639 | python3x-grpcio |
| AAP-71638 | python3.12-grpcio |
| AAP-71637 | python3.11-grpcio |
| AAP-71636 | python-grpcio |

### CVE-2025-62718 -- Axios SSRF (2 tickets)

| Key | Affected Component |
|-----|--------------------|
| AAP-71558 | pdf-generator |
| AAP-71557 | cloudservices/insights-automation-analytics-frontend |

### Functional Bugs (4 tickets)

| Key | Summary |
|-----|---------|
| AAP-71671 | Upgrade from 2.4 to 2.6 have hub missing expected package python3.12-galaxy-ng |
| AAP-71571 | Workflow Visualizer not detailing overridden values that are set to 0/blank |
| AAP-71570 | Limit from WFJT node is not respected when it's removed and the JT has one pre-filled |
| AAP-71569 | WFJT node is not properly inheriting the values from the JT in specific cases |

---

## Recommendations

1. **Consolidate the Go CVEs** -- The 44 tickets for CVE-2026-32280 and CVE-2026-32283 could be reduced to 2-3 parent tickets with sub-tasks, since the fix is a Go runtime/dependency bump across all affected components.

2. **Prioritize and assign** -- None of these have priority or assignees. The two Go DoS CVEs and the Axios SSRF should be triaged for severity immediately.

3. **Group the WFJT bugs** -- The three WFJT bugs (71569-71571) should be linked and investigated together as they likely share a root cause in the workflow node parameter resolution logic.

4. **Review the auto-filing process** -- The per-component-per-version ticket creation is generating significant noise. Consider whether a consolidated approach would improve triage velocity.

5. **Address the upgrade bug** -- AAP-71671 (2.4 to 2.6 upgrade failure) is a customer-impacting issue that should be prioritized separately from the CVE wave.

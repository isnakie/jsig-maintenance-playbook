# MRC-OPS-001 — AD replication health check (repadmin /replsummary, /showrepl)

> **Guide status** First modification from Forking

## 1. Identification

| Field | Value |
|---|---|
| MRC Number | MRC-OPS-001 |
| Operational Calendar Task # | [1](../../OPERATIONAL-TASKING.md#calendar) |
| System | Active Directory / Domain Controllers |
| Periodicity / Frequency | **Daily** |
| Primary Tool(s) | Windows Server / Active Directory — `repadmin.exe` (built into every Windows Server domain controller; also available via RSAT: Active Directory Domain Services and Lightweight Directory Tools on a management workstation) |

## 2. References

**JSIG relationship:** N/A — Operational Only

## 3. Personnel / RACI

| Responsible (executes) | Accountable | Consulted | Informed |
|---|---|---|---|
| System Administrator | **SysAdmin Lead** | ISSO | ISSM |

## 4. Safety / Handling Precautions

No physical hazard is inherent to this task. `repadmin.exe /replsummary` and `/showrepl` (run without any state-changing switch, as specified below — never `/replicate`, `/removelingeringobjects`, `/removeref`, or `/options`) are read-only against Active Directory replication metadata; they do not modify configuration or force replication. Running them against a production domain controller does not require a change-control window on its own, but if a failure is found and remediation is attempted afterward, that remediation follows the organization's standard change-control/maintenance-window process. Do not export diagnostic output (which can include hostnames and internal site topology) to unauthorized media or systems. If using the companion PowerShell script (Section 5.1), review it and test in a non-production environment first — see the disclaimer in [`scripts/README.md`](../scripts/README.md) and the script's own `.NOTES` block.

## 5. Procedure

This card assumes access to a Windows Server domain controller, or a management workstation with RSAT (Active Directory Domain Services and Lightweight Directory Tools) installed, and an account permitted to run `repadmin.exe` against the domain's DCs (local Administrators on a DC, or an equivalent delegated read-level account per organizational RBAC — `repadmin`'s read-only summary/show commands do not require Domain Admin rights).

### 5.1 Automated path (recommended)

1. On a domain-joined management workstation or a DC itself, open an elevated PowerShell session.
2. Obtain [`execution-plan/mrc-cards/scripts/MRC-OPS-001.ps1`](../scripts/MRC-OPS-001.ps1) from this repository (copy it locally if the repository is not directly reachable from the management host).
3. Run:
   ```powershell
   .\MRC-OPS-001.ps1
   ```
   — Expected result: the script runs `repadmin /replsummary` on all DCs, parses each DC's outbound ("Source DSA") and inbound ("Destination DSA") rows, and pipes any errors to Review_Errors/DC_Repl_Failures.csv. 
4. Read the script's console summary line (`Repadmin replication check complete. X passed / Y failed / Z warning(s).`) and check `$LASTEXITCODE` (`0` = every row passed with no staleness warnings; `1` = at least one replication failure, one stale link, or an unreachable scope). — Expected result: exit code `0`. — Capture: console output. — Stop/continue: if exit code is `1`, proceed to step 5.
5. Review the Repl_Failures if any. Document next steps, including research into root cause of error.  

### 5.2 Manual path (fallback / spot-check verification)

1. On a DC or RSAT-enabled workstation, open an elevated Command Prompt or PowerShell session and run on each DC:
   ```
   repadmin /replsummary 
   ```
2. Review every row. A row is a finding if its `fails/total` column shows any failures, or if its largest-delta value looks abnormally high for local policy.
3. For any DC with a nonzero fail count, get verbose per-partner detail:
   ```
   repadmin /showrepl <DCName> > showrepl_<DCName>_<yyyy-MM-dd>.txt
   ```

### 5.3 Common failure signatures (triage reference, not exhaustive)

| Repadmin error code / text | Typical meaning | Immediate action |
|---|---|---|
| `8524` — The DSA operation is unable to proceed because of a DNS lookup failure | The source or destination DC cannot resolve its replication partner's name — usually a DNS health issue | **Escalate immediately**; also consider running [MRC-OPS-003](MRC-OPS-003.md) (DNS zone health review) out of cycle |
| `1256` / `1256` "The remote system is not available" | Destination DC is unreachable (offline, network segmented, or powered down) | **Escalate immediately**; confirm whether the DC is a planned outage before treating as an incident |
| `-2146893022` (Kerberos: target principal name is incorrect) or other Kerberos-auth failures | Usually a time-skew issue between DCs, or a broken secure channel/computer-account password mismatch | **Escalate immediately**; check time sync (`w32tm /query /status`) as a first troubleshooting step |

## 6. Validation, Evidence, Findings, Escalation, Closure

| Field | Value |
|---|---|
| Reviewed By (Validation) | ISSM |
| Repository Path (Evidence Package) | Automated-path report file(s) from `.\reports\MRC-OPS-001_<timestamp>.txt` (or manual-path `repsummary_<date>.txt` / `showrepl_<DCName>_<date>.txt` files) filed to the local ticketing/GRC system or file share used for this cycle — _fill in the exact path/system used at this organization_ |
| Findings | Any row with a nonzero fail count is a finding for this cycle, even if resolved same-day. Use the Section 5.3 triage table to set severity: RPC/DNS/network-path/Kerberos failures are availability-impacting findings; a staleness-only Warning with zero failures is a routine finding |
| Escalation Routing | An availability-impacting finding (Section 5.3) is routed as a priority IT operations incident per the organization's standard process; if a finding also has JSIG/security-relevant implications (e.g., a lingering-object condition tied to an unauthorized restore), additionally route it through [`ESCALATION-MATRIX.md`](../../templates/ESCALATION-MATRIX.md)'s CAT tiers. A purely operational/availability issue with no security implication does not require CAT-tier routing |
| Next Due Date (Closure) | This task's frequency (**Daily**) advanced one cycle from the Actual Completion Date below |

## 7. Sign-Off

| Role | Name | Signature | Date |
|---|---|---|---|
| Preparer (System Administrator) | | | |
| Reviewer/Approver (ISSM) | | | |

| Cycle Metadata | Value |
|---|---|
| Actual Completion Date | |
| Findings This Cycle (Y/N, count) | |
| Tracking/Ticket ID(s), if any | |

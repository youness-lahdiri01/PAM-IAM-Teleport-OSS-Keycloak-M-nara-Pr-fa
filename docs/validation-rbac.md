# Validate the Teleport lab roles

The six [role manifests](../roles/) reconstruct the access matrix described in the project README for a disposable lab. The table gives expected outcomes for these examples. Live verification on a Teleport cluster is pending.

The [internship report](../Rapport_PFA_LAHDIRI_PAM_Teleport_MenaraPrefa.pdf), section 5.6.1, figures 5.24 and 5.25 (printed pages 48–49), shows the resources visible in the original portal. The helpdesk identity saw only the Windows desktop, and the DevOps identity saw only Linux SSH hosts. These screenshots document resource visibility. Successful logins and denied connections for the reconstructed manifests require the checks below.

## Prepare the lab

1. Use an enrolled Linux node with the relevant labels and existing OS accounts (`webadmin`, `dbadmin`, `ftpadmin`, `ubuntu`). Set `platform=linux` on Linux test nodes. Assign `apache=true`, `database=true` or `ftp=true` according to each node's workload. The YAML quotes represent string-valued labels.
2. Enrol a Windows desktop through the Windows Desktop Service and give the **desktop resource** the label `role=windows`. Give the helpdesk test identity a single `windows_logins` trait for its own existing, non-administrator Windows account. For example, an operator can create the Teleport identity with `tctl users add helpdesk-test --roles=helpdesk --windows-logins=labhelpdesk`. The Windows account `labhelpdesk` must already have permission to open a remote session. [Teleport desktop RBAC](https://goteleport.com/docs/enroll-resources/desktop-access/rbac/)
3. Apply the manifests on a fresh test cluster using a lab administrator. Use a separate test identity with exactly one of the six roles per row. Log in again after changing roles or traits and check the identity and effective roles with `tsh status`. Additional roles can expand effective access. [Teleport role reference](https://goteleport.com/docs/reference/access-controls/roles/)

## Expected results

| Only assigned role | Should succeed | Should be denied by Teleport |
| --- | --- | --- |
| `web-admin` | SSH as `webadmin` to a node labeled `apache=true` | SSH as `ubuntu` to the same node |
| `db-admin` | SSH as `dbadmin` to a node labeled `database=true` | SSH as `dbadmin` to a node without the database label |
| `db-admin` | Connect to the registered PostgreSQL resource labeled `database=true` as `lab_reader` on `inventory_lab` | Use another database user or database name on that resource |
| `ftp-admin` | SSH as `ftpadmin` to a node labeled `ftp=true` | SSH as `ftpadmin` to a node without the FTP label |
| `devops` | SSH as `ubuntu` to a node labeled `platform=linux` | Open the lab Windows desktop |
| `helpdesk` | Open the lab Windows desktop as the assigned Windows login | SSH to the registered Linux test node as `ubuntu` |
| `security-admin` | List roles, read a lab audit event and view a recorded lab session | SSH to the registered Linux node or open the lab Windows desktop |

For the helpdesk row, first verify in the Teleport Web UI that the desktop session opens. With the same identity, try `tsh ssh ubuntu@linux-lab` using the actual registered lab node name. Record the access outcome with the UTC time, role, requested login and a redacted audit event ID when available. A timeout or an unreachable node is inconclusive. Verify connectivity and the target login separately with the appropriate lab role before attributing a refusal to RBAC.

## Scope of the examples

- The three service roles grant SSH access to matching hosts. The host OS manages permissions after login. For the PostgreSQL example corresponding to section 6 of the report, `db-admin` also grants database protocol access. Label the registered Teleport database resource `database=true` and provision the `inventory_lab` database and a read-only PostgreSQL account named `lab_reader`. PostgreSQL grants determine which tables the account can read.
- The public `security-admin` example is the audit subset of the broader cluster-administration role described in the internship report. Role updates, user provisioning and join-token management remain with the lab operator. Granting role-editing privileges would allow a user to expand their own access.
- Use synthetic identities and empty lab resources for the checks. Keep the dated results separate from the expected matrix above.

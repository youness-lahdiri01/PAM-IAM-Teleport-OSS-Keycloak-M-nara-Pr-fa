# Keycloak lab realm

This hand-written realm template sets HTTPS, disables self-registration and defines a six-digit TOTP policy. Keycloak generates its realm keys and built-in clients when creating the realm. Supply your own HTTPS-enabled Keycloak instance and administrator account.

## Import into a fresh lab

Copy [realm.example.json](realm.example.json) into the server's `data/import/` directory as `pam-lab-realm.json` and start Keycloak with `--import-realm`. In the official container the path is `/opt/keycloak/data/import/pam-lab-realm.json`. Startup import skips an existing realm of the same name. Select `pam-lab` in the admin console and verify the realm's SSL and OTP settings. [Keycloak realm import guide](https://www.keycloak.org/server/importExport)

## Connect a test directory

The project describes Active Directory federation. After import, add an **LDAP** provider under **User federation** and configure it with your lab values. Provision one read-only directory account and constrain searches to the OU that contains your test users.

| Setting | Example lab value |
| --- | --- |
| Vendor | Active Directory |
| Connection URL | `ldaps://dc.lab.example:636` |
| Users DN | `OU=LabUsers,DC=lab,DC=example` |
| Bind DN | `CN=directory-reader,OU=ServiceAccounts,DC=lab,DC=example` |
| Bind type and credential | Simple bind over LDAPS, using the password from your local secret store |
| Edit mode | `READ_ONLY` |
| Username and UUID LDAP attributes | `sAMAccountName` and `objectGUID` |

Trust the lab directory's issuing CA on the Keycloak server and verify that the directory certificate covers the configured DNS name. Use **Test connection**, then **Test authentication**, and check that a synthetic directory user can sign in. [Keycloak truststore guide](https://www.keycloak.org/server/keycloak-truststore)

The OTP policy defines token parameters. To exercise MFA in Keycloak, assign the **Configure OTP** required action to a test account, complete enrollment and sign in again in a fresh browser session using the standard browser flow. To require enrollment for all relevant users, configure the authentication flow and enrollment actions for that population. This Keycloak realm and the local Teleport users have separate login flows. The template does not map LDAP groups to Teleport roles. [Keycloak server administration guide](https://www.keycloak.org/docs/latest/server_admin/)

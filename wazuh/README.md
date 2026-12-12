# Teleport database access events in Wazuh

These lab rules distinguish a database session start from a denial. Teleport uses the same event name, `db.session.start`, for both outcomes. Its `code` field distinguishes them. The two lines in [the example file](../examples/teleport-db-events.jsonl) are synthetic and contain fictional users. [Teleport database event reference](https://goteleport.com/docs/reference/audit-events/database/#dbsessionstart)

## Test the rules on a Wazuh manager

From the repository root on a lab manager, copy [local_rules.xml](local_rules.xml) to a dedicated rule file. Choose unused rule IDs if your manager already defines `110570` or `110571`. Wazuh's built-in JSON decoder reads one event per line. [Wazuh custom rules](https://documentation.wazuh.com/current/user-manual/ruleset/rules/custom.html) · [JSON decoder](https://documentation.wazuh.com/current/user-manual/ruleset/decoders/json-decoder.html)

```sh
sudo install -m 0640 -o root -g wazuh wazuh/local_rules.xml /var/ossec/etc/rules/teleport_lab_rules.xml
sed -n '1p' examples/teleport-db-events.jsonl | sudo /var/ossec/bin/wazuh-logtest -U 110570:3:json
sed -n '2p' examples/teleport-db-events.jsonl | sudo /var/ossec/bin/wazuh-logtest -U 110571:5:json
```

Each command using `-U` should exit with status 0. The first asserts an informational session start, the second a denied session. To see the decoder and matching rule interactively, run `sudo /var/ossec/bin/wazuh-logtest` and paste either JSON line. [wazuh-logtest reference](https://documentation.wazuh.com/current/user-manual/reference/tools/wazuh-logtest.html)

## Check forwarding from the lab agent

For a forwarding test, create an empty, readable lab input file at `/var/log/teleport-lab.jsonl` on the enrolled Linux agent. Add this block inside `<ossec_config>` in its `/var/ossec/etc/ossec.conf`.

```xml
<localfile>
  <location>/var/log/teleport-lab.jsonl</location>
  <log_format>json</log_format>
</localfile>
```

Restart `wazuh-manager` on the manager to load the saved rules and `wazuh-agent` on the agent to start collection. Append the sample events **after** collection starts. Run this from the repository root on the agent.

```sh
sudo tee -a /var/log/teleport-lab.jsonl < examples/teleport-db-events.jsonl > /dev/null
```

With the manager's JSON alert output enabled and alert threshold at 3, expect entries for rule IDs `110570` and `110571` in `/var/ossec/logs/alerts/alerts.json` on the manager. Match the agent name and the fixture's event UIDs. This checks the forwarding path separately from rule matching. To ingest actual lab traffic, set `location` to the Teleport Auth Service's readable JSON audit event files for the configured storage backend. [Wazuh file collection](https://documentation.wazuh.com/current/user-manual/capabilities/log-data-collection/monitoring-log-files.html) · [Teleport audit storage](https://goteleport.com/docs/reference/deployment/backends/)

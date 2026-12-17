# 04 – Writing and Testing Detections

Custom rules live in [`detections/local_rules.xml`](../detections/local_rules.xml).

## Deploy

```bash
# on the Wazuh server
sudo cp local_rules.xml /var/ossec/etc/rules/local_rules.xml
sudo /var/ossec/bin/wazuh-analysisd -t      # syntax check, should print no errors
sudo systemctl restart wazuh-manager
```

## Test loop (do this for every rule)

1. Run the attack from the playbook and note the time.
2. In the dashboard, filter `rule.id: 1001*` around that time.
3. **Rule fired?** Screenshot the alert and move on to the incident report.
4. **Rule didn't fire?**
   - Find the raw event (turn on `logall_json`, see doc 01) and compare the real field names/values to the rule. Common gotchas: field name casing, `0x17` vs `0x00000017`, the group name appearing differently.
   - Check a built-in rule isn't already handling the event at a higher level.
   - Fix, redeploy, rerun.
5. **Check for false positives.** Do normal admin work for a while (log in, run scripts, install updates) and see if anything noisy fires. Tune with exclusions, and note what you changed and why in the rule comments.

Write down every fix in the matching incident report under **"Detection tuning."** Interviewers love hearing what broke and how you fixed it.

## Rule ID ranges

| Range | Purpose |
|---|---|
| 100100–100199 | Lab AD/Windows detections |
| 100200+ | Future: Linux, cloud |

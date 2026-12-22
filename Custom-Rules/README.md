# Custom Wazuh Detection Rules

This directory contains custom Wazuh detection rules developed and tested as part of my Wazuh SOC Home Lab.

The objective is to extend Wazuh's default detection capabilities by creating rules that identify specific security-related activities.

## Detection Rules

### 1. Windows Guest Account Enabled

**File:** `windows-guest-account-enabled.xml`

| Attribute | Value |
|---|---|
| Rule ID | 100472 |
| Severity Level | 10 |
| Windows Event ID | 4722 |
| Detection | Windows Guest account enabled |
| MITRE ATT&CK | T1098 – Account Manipulation |

**Detection Logic:**

The rule identifies Windows Event ID 4722 when the affected account name matches `Guest`, regardless of capitalization.

**Testing:**

1. Ensure the Windows Guest account is disabled.
2. Configure and deploy the custom rule on the Wazuh manager.
3. Enable the Guest account on the Windows endpoint.
4. Navigate to Wazuh Discover using the Alerts index.
5. Search for `rule.id:100472`.
6. Verify that the custom detection rule generated an alert.

**Expected Result:**

A Wazuh alert with rule ID `100472` and severity level 10.

**Documentation:** [Part 04 – File Integrity Monitoring and Custom Detection Rules](../Documentation/SOC_Home_Lab_Part_04_File_Integrity_Monitoring_and_Custom_Detection_Rules.pdf)

---

*Additional detection rules will be added as the lab develops.*

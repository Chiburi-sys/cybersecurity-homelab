# Wazuh SIEM (lab / host)

**Status:** Lab and host practice with Wazuh. Tuning notes are from this environment, not a customer SOC.

![Wazuh dashboard active agent](../Screenshots/Wazuh/Wazuh_dashboard_active_agent.png)

## Contents

| File | Purpose |
|------|---------|
| [Wazuh setup](../Lab_Setup_Manual/wazuh_setup.md) | Docker deployment |
| [wazuh_detection_engineering.md](wazuh_detection_engineering.md) | Custom rules and alerting notes |
| [wazuh_local_rules.xml](wazuh_local_rules.xml) | Local XML rules on the manager |
| [rootkit_anomaly_detection.md](rootkit_anomaly_detection.md) | Rootcheck investigation notes |
| [vulnerability_assessment.md](vulnerability_assessment.md) | Vulnerability detector notes |
| [wazuh_soar_architecture.md](wazuh_soar_architecture.md) | Lab Discord / Active Response notes |
| [virustotal_integration_walkthrough.md](virustotal_integration_walkthrough.md) | VirusTotal lab enrichment |
| [walkthrough_anomaly_tuning.md](walkthrough_anomaly_tuning.md) | Anomaly review and tuning practice |
| [wazuh_screenshot_guide.md](wazuh_screenshot_guide.md) | How lab screenshots were generated |

Related FIM incident writeup: [003_wazuh_fim_alert.md](../Incident_Reports/003_wazuh_fim_alert.md).

The Discord bot is a lab helper. It is not production SOAR.

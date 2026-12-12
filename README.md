<h1 align="center">Checkmk - Infrastructure Monitoring Console for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2ea44f?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-0a65c2?style=flat" alt="Version v1.0"></p>

<p align="center"><i>Checkmk - infrastructure monitoring, host auto-discovery, alerting rules, Windows server monitoring</i></p>

<p align="center"><img src="./assets/cover.png" alt="Checkmk on Windows, reference page banner" width="100%"></p>

<h2 align="center">🖱️ Windows 10/11 Download</h2>

<p align="center">
  <a href="https://andreyavci.github.io/checkmk/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Checkmk

Checkmk is an IT infrastructure monitoring platform from the Checkmk team (tribe29 GmbH). It discovers hosts and services automatically, evaluates configurable rules, and raises alerts across servers and network devices. The Windows setup runs the monitoring server on a native installer.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 or Windows Server 2022 |
| CPU | 2 cores | 4 or more cores |
| RAM | 4 GB | 8 GB or more |
| Network | 100 Mbit/s LAN link | 1 Gbit/s, static IP for the site |
| Storage | 20 GB free disk | 100 GB SSD for site and RRD data |
| Product | Checkmk Raw Edition | Checkmk Enterprise Edition |

## Recipes

### Recipe 1: Run a host discovery on a new Windows server

Find every service a freshly added host exposes before you start monitoring.

1. Open **Setup > Hosts** and click **Add host**, then assign the Windows agent to the host.
2. Click the host name and choose **Run service discovery** from the action menu.
3. Review the discovered services list and accept, ignore, or disable entries as needed.
4. Click **Fix all** to activate the changes for that host.
​
**Gotcha:** A host stuck on "No services found" usually has the agent firewall port 6556 blocked.

### Recipe 2: Set up an email notification rule

Route alerts to an operator address tied to a specific host group.

1. Open **Setup > Notifications** and click **Add rule**.
2. Select the **Email** notification script and fill in the sender and recipient addresses.
3. Under **Conditions**, restrict the rule to the target host group and to state changes you care about.
4. Save the rule, then run **Activate Changes** to push it to the monitoring site.
​
**Gotcha:** Edited notification rules stay inactive until you run Activate Changes, so test with the **Test** button first.

### Recipe 3: Create a threshold rule for disk usage

Raise a warning before a Windows data volume fills up.

1. Go to **Setup > Service monitoring rules** and search for **Filesystem**.
2. Add a rule and set the warning and critical levels as percentages, for example 85 and 95.
3. Scope the rule to the host or service label you want covered.
4. Activate the changes and confirm the new levels in the service's details view.

**Gotcha:** Per-volume levels inside the rule override the default, so a broad rule can miss a specific mount point.

### Recipe 4: Add a Windows host agent via the bakery

Produce a correctly packaged agent installer for a remote server.

1. Open **Setup > Agents > Windows, Linux, Solaris, AIX** and click **Bake agents**.
2. Choose the agent package and add a rule to register the host with the monitoring site.
3. Click **Bake**, then download the resulting MSI from the bakery page.
4. Install the MSI on the target server and confirm the host turns green in the monitoring view.

**Gotcha:** Baking a new agent does not replace an old installed agent, so reinstall the MSI on each host after re-baking.
​
### Recipe 5: Mute a noisy service during maintenance

Silence repeated alerts while a planned reboot happens.

1. Open the service in the monitoring view and click **Schedule downtime**.
2. Set the start time, duration, and a comment naming the maintenance window.
3. Confirm the entry and check the service shows the downtime icon.
4. When the work ends, verify the downtime has expired before re-enabling notifications.

**Gotcha:** Downtime suppresses notifications but still records state changes, so post-window history stays intact.

### Recipe 6: Build a custom dashboard for the Windows fleet

Put CPU, memory, and disk health for all servers on one screen.

1. Open **Customize > Dashboards** and click **Create dashboard**.
2. Add a **Service statistics** dashlet and filter it by the host tag for your Windows fleet.
3. Add a **Host statistics** dashlet next to it and resize the layout.
4. Save the dashboard and share the URL with the operations team.

**Gotcha:** Dashlets respect the permissions of the viewing user, so another account may see a different set of hosts.

## FAQ

### How does Checkmk handle agent registration over TLS?

The agent controller listens on port 8000 for registration and uses a site certificate. Register a host by ticking the registration box in the bakery rule, then the installed agent pulls a signed certificate.

### Can I monitor non-Windows devices from the same site?

Yes. SNMP checks and special agents cover switches, firewalls, and Linux hosts on the same site. Rules and dashboards apply across all monitored device types.

### What happens to my monitoring data during a Checkmk version upgrade?

Site data lives under the site directory and is migrated by the update process. Run the update command, then open the site and confirm the version number before activating changes.

### Can I script rule creation instead of clicking through the web UI?

Yes. The REST API exposes hosts, rules, and services. Use the API key created under **User > API access** and send requests to the site URL.

## Notes

Checkmk is a trademark of tribe29 GmbH. Windows is a trademark of Microsoft Corporation. Screens, menus, and command names follow the current Checkmk release; confirm against the vendor documentation for your installed version.

<!-- m:1addf114c1 -->

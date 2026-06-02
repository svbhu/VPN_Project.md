# Enterprise IT Case Study: Remote Access & VPN Troubleshooting
**Author:** Technical Support Specialist Portfolio
**Objective:** Isolate, diagnose, and document a Layer 3/4 remote access connection timeout for a remote worker.

---

## 📋 1. Case Overview & Ticket Details
* **Ticket ID:** #98214
* **Priority:** High (Impacts executive asset delivery)
* **User:** Sarah Jenkins (Marketing Director)
* **Problem Statement:** User working remotely cannot establish an encrypted tunnel to the corporate network via the Cisco AnyConnect VPN client.
* **Error Message:** *"The connection was timed out. Please check your internet connection or the server status."*
* **Initial User Context:** User reports "full bars" on home Wi-Fi and can successfully browse public websites (e.g., Google.com).

---

## 🔍 2. Technical Analysis & Engineering Logic

### Layer Isolation (OSI Model Approach)
Because the user can successfully reach public websites, we can verify that **Layer 1 (Physical)** and **Layer 2 (Data Link)** connections to her local home gateway are fully functional. 

However, standard web traffic uses **TCP Ports 80/443**, whereas enterprise VPN environments rely on distinct infrastructure:
* **The Error Signage:** The error states **"Connection timed out"** rather than **"Authentication failed."**
* **The Diagnostic Deduction:** An authentication failure points to Layer 7 (Application) credential or MFA issues. A *timeout* means the outbound connection packets are dropped or unanswered. This isolates our issue specifically to **Layer 3 (Network)** routing or **Layer 4 (Transport)** firewall port blocking.

---

## 🛠️ 3. Command-Line Diagnostic & Remediation Playbook

To thoroughly investigate, we execute the following systematic command-line pipeline:

### Step 1: Verify Base Local IP Configuration
Ensure the local machine has a valid IP address lease from the home router and identify the local DNS servers.
```cmd
ipconfig /all

```

* **What to check:** Ensure her wireless adapter shows a valid private IP (e.g., `192.168.1.X`) and a valid Default Gateway.

### Step 2: Test Public vs. Enterprise Connectivity

Confirm stable connectivity to the open web, then test reachability to the exact corporate VPN gateway server.

```cmd
ping 8.8.8.8
ping <VPN_Server_Address>

```

* **Analysis:** If `ping 8.8.8.8` succeeds but `ping <VPN_Server_Address>` drops 100% of its packets with a "Request timed out" message, the issue is narrowed down to an unroutable server address, an ISP-level block, or a corporate gateway outage.

### Step 3: Resolve Local DNS Cache Stale Records

If the corporate VPN gateway IP address was recently changed or updated on the backend, the user's local operating system might be attempting to connect to a stale, cached IP address.

```cmd
ipconfig /flushdns
nslookup <VPN_Server_Address>

```

* **Remediation:** Flushing the DNS cache forces the system to request a fresh, up-to-date IP address mapping from the DNS server during the next connection attempt.

---

## ⚙️ 4. Application-Level Checklist & Final Resolutions

If network layer diagnostics show the server is reachable but the client still times out, execute client-side application maintenance:

1. **Verify Gateway Target:** Confirm the string entered in the Cisco AnyConnect client address field is completely accurate (e.g., `vpn.company.com`) without typos.
2. **Profile & Client Software Refresh:** Check for corrupted local configuration profiles. Verify the application is fully updated to prevent protocol mismatches with the security gateway.
3. **Local Firewall Check:** Inspect local security software configurations to ensure enterprise VPN traffic (Ports like UDP 500/4500 or specific TCP SSL ports) isn't being caught by an aggressive local firewall rule.

---

## 📈 5. Project Outcomes & Key Takeaways

* **Root Cause Distinction:** Mastered the ability to distinguish between credential issues (Authentication Failed) and network/routing blocks (Connection Timed Out).
* **Command Line Proficiency:** Demonstrated direct application of core Windows CLI utilities (`ipconfig`, `ping`, `nslookup`) to systematically pinpoint network drops.
* **Documentation Value:** Established clean, repeatable IT documentation that decreases Mean Time to Resolution (MTTR) for subsequent remote work infrastructure incidents.

```

```

# Red Team Reconnaissance: Building an Automated Network Change Detection System

In red team operations, success rarely hinges on brute force alone. More often, it’s the result of meticulous preparation, persistent monitoring, and the ability to spot subtle shifts in a target’s infrastructure. Reconnaissance isn’t just the first step — it’s a continuous, strategic advantage.

One powerful yet underutilized technique is **automated network diffing**: regularly scanning a target environment and comparing results over time to detect meaningful changes — like newly exposed services, misconfigured cloud assets, or accidental data leaks. In this guide, we’ll walk through how to build your own lightweight, yet effective, change-detection pipeline using Nmap and basic shell scripting.

> **Important:** Always obtain explicit written authorization before scanning any network. Unauthorized scanning is illegal and unethical.

## Why Continuous Reconnaissance Matters

Traditional penetration tests often treat reconnaissance as a one-time phase. But real-world attack surfaces evolve daily — new servers spin up, firewall rules change, and developers accidentally expose internal tools to the internet.

By implementing ongoing monitoring, red teams (and even proactive defenders) can:

*   Identify newly opened ports or services.
*   Detect misconfigured cloud storage buckets or APIs.
*   Spot leaked credentials or sensitive files.
*   Discover forgotten test environments or shadow IT.

This intelligence doesn’t just support initial access — it fuels lateral movement, persistence, and operational timing.

## Choosing the Right Tool: Nmap Over Masscan for Daily Diffing

You might wonder: Why not use Masscan? After all, it can scan the entire internet in minutes.

While Masscan excels at high-speed, broad-spectrum discovery, it’s less reliable for precision diffing due to:

*   Its custom TCP/IP stack (which bypasses the host OS).
*   Inconsistent port-state reporting across repeated scans.
*   Limited support for service/version detection out of the box.

For daily change detection, **Nmap** remains the gold standard. Its accuracy, scriptability, and integration with tools like `ndiff` make it ideal for tracking incremental changes—even in small or medium-sized networks.

## Step-by-Step: Build a Daily Network Diffing Script

Let’s create a simple Bash script that:

1.  Runs a daily Nmap scan.
2.  Compares today’s results with yesterday’s.
3.  Outputs a clear diff report.

*Assumption: You have Nmap (including `ndiff`) installed on a Linux system with cron access.*

### The Core Script

Create a file named `network-diff.sh`:

```bash
#!/bin/bash

# Configuration
SCAN_DIR="/opt/nmap_diff"
TARGET_CIDR="10.100.100.0/24"  # Replace with your authorized target range

# Setup
mkdir -p "$SCAN_DIR"
today=$(date +%Y-%m-%d)
yesterday=$(date -d yesterday +%Y-%m-%d)

# Run today's scan (XML output for parsing)
nmap -T4 -oX "$SCAN_DIR/scan_$today.xml" "$TARGET_CIDR" >/dev/null 2>&1

# Compare with yesterday (if available)
if [ -f "$SCAN_DIR/scan_$yesterday.xml" ]; then
    ndiff "$SCAN_DIR/scan_$yesterday.xml" "$SCAN_DIR/scan_$today.xml" > "$SCAN_DIR/diff_$today.txt"
fi
```

Make the script executable:

```bash
chmod +x network-diff.sh
```

Schedule it via `cron` to run daily (e.g., at 2 AM):

```bash
# Run daily at 2 AM
0 2 * * * /path/to/network-diff.sh
```

The resulting `diff_*.txt` file will show:
*   New open/closed ports.
*   Changed service banners.
*   Added or removed hosts.

This gives you immediate visibility into infrastructure drift.

## Level Up: Build a Smarter Recon Pipeline

The basic script is a great start — but you can turn it into a full-fledged reconnaissance tool with a few enhancements.

### 1. Scan High-Risk Ports by Default

Nmap’s default top 1,000 ports miss critical services like:
*   Redis (6379, 6380)
*   Elasticsearch (9200)
*   Memcached (11211)
*   MongoDB (27017)

**Fix:** Use a custom port list tailored to modern attack surfaces:

```bash
nmap -p 22,80,443,3389,5900,6379,9200,11211,27017,5432,1433,3306 -oX ...
```

Or maintain a file like `highrisk-ports.txt` and reference it:

```bash
nmap -p $(cat highrisk-ports.txt) ...
```

### 2. Enable Service & Banner Detection

Add `-sV` to grab service versions, or use `--script=banner` for lightweight identification:

```bash
nmap -sV --script=banner -p ... -oX ...
```

This helps distinguish a generic HTTP server from, say, an exposed Jenkins instance.

### 3. Store Historical Data

Instead of just comparing two days, log every scan to a database (SQLite, PostgreSQL, or even JSON files). Over time, you can:

*   Track service version trends.
*   Identify recurring misconfigurations.
*   Build attack surface timelines.

*Example (SQLite via Python or Bash + sqlite3) is left as an exercise—but worth the effort.*

### 4. Add Smart Alerting

Don’t just generate diffs — act on them.

**Email alerts:** Pipe critical changes to `mail` or `sendmail`.

**Slack integration:** Use incoming webhooks to post alerts:

```bash
if grep -q "open\|new" "$SCAN_DIR/diff_$today.txt"; then
  curl -X POST -H 'Content-type: application/json' \
    --data "{\"text\":\"🚨 New change detected in $TARGET_CIDR!\n$(cat $SCAN_DIR/diff_$today.txt | head -10)\"}" \
    "$SLACK_WEBHOOK_URL"
fi
```

Now your team gets real-time notifications — no manual log checking needed.

## Final Thoughts

Automated reconnaissance isn’t about replacing human analysts — it’s about amplifying their effectiveness. By detecting changes the moment they happen, you shift from reactive scanning to anticipatory operations.

This approach works whether you’re on a red team simulating advanced adversaries or a blue team hardening your perimeter. The key is consistency, precision, and turning raw data into actionable intelligence.

Start small. Automate one network. Refine your alerting. And soon, you’ll have a reconnaissance engine that runs while you sleep — quietly uncovering the next big opportunity (or risk).

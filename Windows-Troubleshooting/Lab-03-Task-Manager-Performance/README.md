# Lab 03  Windows Task Manager & Performance Troubleshooting

## Overview
- **Category:** Windows Support
- **Operating System:** Windows 11
- **Tools:** Task Manager
- **Scenario:** Simulated support ticket — user reports that their computer is slow and applications take longer than usual to open.

## Objective
Investigate CPU, memory, disk activity, and startup applications using Windows Task Manager.

## Investigation

### 1. Processes
- Highest CPU usage observed: Microsoft Defender Antimalware
- Highest memory usage observed: Microsoft Edge
- Total RAM usage: approximately 23%

### 2. Disk Performance
- Disk active time: approximately 0–1%
- Disk activity: Mostly quiet

### 3. Startup Applications
- Observed uTorrent and other applications in the startup list.
- These applications had already been disabled during an earlier inspection.
- No startup configuration changes were made during this lab.

## Findings
The system did not show an obvious CPU, memory, or disk bottleneck during the inspection.

Microsoft Defender Antimalware was the highest CPU user, while Microsoft Edge used the most memory. However, overall RAM usage was approximately 23%, and disk activity remained very low.

The reported performance issue was not reproduced during this investigation.

## Recommended Support Approach
If the user continues experiencing slow performance:

1. Ask when the slowdown occurs and whether it affects specific applications.
2. Monitor CPU, memory, and disk usage while the issue is happening.
3. Check whether background scans or updates are running.
4. Review startup applications and identify unnecessary entries.
5. Record findings and escalate if the issue persists.

## Important Notes
- No processes were terminated.
- No startup applications were changed during this lab.
- No root cause was confirmed.
- The support ticket was simulated; resource observations were collected from my own Windows laptop.

## Skills Practised
- Navigating Windows Task Manager
- Monitoring CPU, memory, and disk activity
- Reviewing startup applications
- Interpreting performance indicators
- Recording findings and recommending further troubleshooting

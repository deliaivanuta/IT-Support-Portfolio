# Lab 01: Windows Network Connectivity Investigation

## 1. Overview

**Category:** Windows Troubleshooting / Networking  
**Level:** Beginner  
**Environment:** Windows laptop, Wi-Fi, Command Prompt and PowerShell

### Objective

Practise investigating a network connectivity problem using built-in Windows commands and browser testing.

The simulated support scenario involved a user reporting that their computer was connected to Wi-Fi but could not access websites.

## 2. Tools Used

- `ipconfig`
- `ipconfig /all`
- `ping`
- `nslookup`
- `curl`
- Microsoft Edge
- Google Chrome

## 3. Troubleshooting Steps and Results

| Test | Result |
|---|---|
| `ipconfig /all` | Retrieved network configuration |
| `ping 192.168.0.1` | Successful gateway response |
| `ping 1.1.1.1` | Successful external IP response |
| `nslookup google.com` | DNS resolution successful |
| `curl -I https://www.google.com` | HTTP 200 OK |
| Microsoft Edge | Website loaded successfully |
| Google Chrome | Website loaded successfully |

*Note: The local IP address and gateway shown above are private network addresses. Personal network details should be redacted before publishing screenshots.*

## 4. Findings

All connectivity tests performed on my laptop were successful.

- The laptop could communicate with its local gateway.
- External IP connectivity was available.
- DNS resolution was working.
- HTTPS connectivity was successful.
- Both tested browsers could access websites.

## 5. Conclusion

The original simulated connectivity problem could not be reproduced on my laptop.

No network configuration changes were necessary, and no root cause was confirmed.

This exercise helped me practise a structured troubleshooting process and understand how to test different layers of network connectivity.

## 6. What I Learned

- How to inspect Windows network configuration.
- How to test communication with a default gateway.
- How to test external IP connectivity.
- How to investigate DNS resolution.
- How to check HTTPS connectivity using `curl`.
- Why troubleshooting should be based on test results rather than assumptions.

## 7. Next Steps

Continue practising Windows troubleshooting and investigate simulated scenarios involving DNS failures, browser-specific problems, and incorrect network configuration.

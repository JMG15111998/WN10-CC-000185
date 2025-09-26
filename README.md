# WN10-CC-000185

# WN10-CC-000185 – Default Autorun Behavior Must Prevent Autorun Commands

## 1. Vulnerability Management Workflow

This section outlines the end-to-end vulnerability management lifecycle for STIG ID `WN10-CC-000185`.

### 🔹 1.1 Vulnerability Creation (Lab Simulation)
In a controlled lab environment, simulate a misconfigured system by setting the `NoDriveTypeAutoRun` registry value to `0x91`, which allows autorun on some media types.

### 🔹 1.2 Detection (Tenable Scan)
Run a credentialed compliance scan using **Tenable.sc** or **Nessus** with the **DISA STIG Windows 10 audit file**. The system will be flagged as non-compliant if the registry value is not `0xFF`.

### 🔹 1.3 Risk Prioritization
This vulnerability is classified as **High** severity. Autorun can enable automatic execution of malicious code from removable devices — a major risk for data exfiltration or malware propagation.

### 🔹 1.4 Remediation
Apply the correct registry value (`0xFF`) using PowerShell to disable autorun globally across all drive types.

### 🔹 1.5 Validation
Re-run the scan or manually check the registry to ensure the value is set correctly.

### 🔹 1.6 Closure
Document remediation actions in your vulnerability tracking system and update compliance reporting dashboards.

---

## 2. PowerShell Code to Create the Vulnerability

Use the script below to simulate the insecure autorun configuration:

```powershell
# Simulate non-compliant autorun setting (vulnerable)
Set-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\Explorer" `
    -Name "NoDriveTypeAutoRun" -Value 0x91
```

- `0x91` = Allows autorun on some drives (CD-ROM, unknown, reserved types).
- After this change, the system will **fail** STIG control `WN10-CC-000185`.

---

## 3. Tenable Scanning Procedures

Follow these steps to scan and validate the STIG compliance status:

1. Open **Tenable.sc** or **Nessus**.
2. Ensure the **DISA Windows 10 STIG audit file** is imported.
3. Launch a **credentialed scan** against the target system.
4. Review results in the **Compliance → Windows 10 → WN10-CC-000185** section.

**Expected Value**:  
`NoDriveTypeAutoRun` must be set to `0xFF` (decimal `255`).

---

## 4. PowerShell Remediation Code

Use the following script to correct the configuration and enforce a secure setting:

```powershell
# Remediate by disabling autorun for all drive types
Set-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\Explorer" `
    -Name "NoDriveTypeAutoRun" -Value 0xFF
```

- This change disables autorun across all drive types including USB, CD/DVD, and network drives.
- No reboot is typically required, but best practice is to verify immediately.

---

## 5. Verification Steps

After applying the fix, confirm the setting is compliant:

```powershell
# Verify the NoDriveTypeAutoRun setting
Get-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\Explorer" `
    -Name "NoDriveTypeAutoRun"
```

**Expected Output**:
```
NoDriveTypeAutoRun : 255
```

- Decimal `255` = Hex `0xFF`
- If this output is returned, the system is **compliant**.

---

## 6. Security Rationale

### Why This Matters

Autorun allows media such as USB flash drives and DVDs to automatically launch programs without user consent. This behavior has historically been exploited by malware strains like **Stuxnet**, **Conficker**, and **Gamarue** to propagate quickly across systems.

Disabling autorun is a core preventive control that reduces attack surface and limits lateral movement.

### Compliance Mapping

- **DISA STIG**: Windows 10 STIG ID `WN10-CC-000185`
- **HIPAA Security Rule**: §164.308(a)(1)(ii)(B) – Protection from malicious software
- **PCI DSS**: Requirement 6.2 – Ensure all system components are protected from known vulnerabilities
- **NIST 800-53**: AC-3 – Access Enforcement

---

## 🔗 References

- [DISA STIG Viewer – Windows 10](https://www.stigviewer.com/stig/windows_10/)
- [Microsoft KB967715 – How to disable the Autorun functionality](https://support.microsoft.com/help/967715)
- [NIST SP 800-53 Rev. 5 – AC-3 Access Enforcement](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final)


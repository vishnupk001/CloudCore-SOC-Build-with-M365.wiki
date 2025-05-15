The CIS benchmarked policies (baseline policies) were downloaded from GitHub and imported into Microsoft Intune using PowerShell with the help of an Intune management script. Once imported, the policies were assigned to Windows devices within the organization to enhance security. This approach ensured that all systems aligned with industry-recommended configurations, thereby strengthening the organization's overall security posture.

# Policy Section Explanations:

## Windows Section:

### Configuration:
> This section allows administrators to define device settings such as password policies, lock screen behavior, update settings, and system restrictions, aligning with organizational security standards.


![Configuration](https://github.com/vishnupk001/CloudCore-SOC-Build-with-M365/blob/main/images/5_Win%20configuration%20policies.png)


### Compliance:
> Compliance policies define the rules a device must meet to be considered compliant, such as requiring BitLocker encryption, setting password strength, and ensuring the device is not jailbroken or rooted.


![Compliance](https://github.com/vishnupk001/CloudCore-SOC-Build-with-M365/blob/main/images/6_win_compliance%20policies.png)


## Endpoint Security Section:

### Antivirus:
> Manages antivirus settings like real-time protection, scan schedules, and cloud-based protection to ensure devices are actively protected from malware and other threats.


![Antivirus](https://github.com/vishnupk001/CloudCore-SOC-Build-with-M365/blob/main/images/7_anitvirus%20policies.png)

### Disk Encryption:
> Focuses on enforcing encryption policies using BitLocker to protect data on the device in case of theft or unauthorized access.

![Disk Encryption](https://github.com/vishnupk001/CloudCore-SOC-Build-with-M365/blob/main/images/8_Disc_encryption.png)

### Firewall:
> Allows administrators to configure and enforce Windows Defender Firewall settings, helping control inbound and outbound network traffic.

![Firewall](https://github.com/vishnupk001/CloudCore-SOC-Build-with-M365/blob/main/images/9_firewall%20policies.png)

### Attack Surface Reduction (ASR):
> Helps minimize the device’s vulnerability to threats by reducing exploitable entry points, like blocking Office macro execution or suspicious scripts.

![Attack Surface Reduction](https://github.com/vishnupk001/CloudCore-SOC-Build-with-M365/blob/main/images/10_ASR%20policies.png)

### Account Protection:
> Ensures Windows Hello, Credential Guard, and other identity protection measures are configured to secure user credentials.

![Account Protection](https://github.com/vishnupk001/CloudCore-SOC-Build-with-M365/blob/main/images/11_Account%20protection%20policies.png)

### Device Compliance:
> Evaluates whether a device meets the defined compliance policies and reports its status for conditional access decisions.

![Device Compliance](https://github.com/vishnupk001/CloudCore-SOC-Build-with-M365/blob/main/images/12_device_compliance.png)

### Conditional Access:
> Uses compliance data and other conditions (like user risk or location) to enforce access control decisions, ensuring only trusted and compliant devices can access corporate resources.
![Conditional Access](https://github.com/vishnupk001/CloudCore-SOC-Build-with-M365/blob/main/images/16_Entra%20CA%20policy.png)
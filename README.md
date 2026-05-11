# Module 01 | Topic 05: B2B Guest Lifecycle & Power Management

### 🚀 Project Overview
In this lab, I implemented a full external identity lifecycle. I mastered the art of bringing external partners (B2B) into the directory securely using manual, bulk, and automated methods.

### 🛠️ Key Tasks Performed
- **Multi-Channel Onboarding:** Successfully invited guests using three methods:
    1. **Manual Portal Invite:** For high-touch individual consultants.
    2. **Bulk CSV Provisioning:** Scaled onboarding using the Microsoft Entra CSV template.
    3. **Automated PowerShell (`Connect-Entra`):** Used the modern `New-EntraInvitation` cmdlet to automate the invitation handshake.
- **Identity Conflict Resolution:** Troubleshot "Personal Microsoft Account" conflicts by leveraging **Email One-Time Passcode (OTP)** for a seamless redemption flow.
- **UX Optimization:** Configured **Invite Redirect URLs** to ensure guests land directly on specific resources (e.g., Office.com) rather than a generic empty portal.
- **License Readiness:** Manually updated guest profiles with **Usage Location (AE)** to prepare them for group-based license inheritance.

### 🔍 Troubleshooting & Insights
- **The "Ghost" User:** Learned that a guest must be **Permanently Deleted** from the "Deleted Users" container before their email can be reused for testing.
- **Invitation State:** Monitored the transition from **"Pending Acceptance"** to **"Accepted"** to verify successful directory binding.
- **Portal Lockdown:** Verified that my previously configured **External Collaboration Settings** successfully "blindfolded" guests from snooping in the admin directory.

### 📸 Proof of Work
<img width="1600" height="716" alt="Screenshot (40)" src="https://github.com/user-attachments/assets/24d62af5-1d0b-464e-8c44-678bc7a4210b" />

<img width="1600" height="742" alt="Screenshot (39)" src="https://github.com/user-attachments/assets/d7f3949b-e7bf-4f3f-af8a-94be758d5be9" />


---
**Status:** Topic 5 Locked 🏆 | **Project:** SC-300 Identity & Access Management

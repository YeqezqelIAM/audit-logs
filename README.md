# Viewing and Interpreting Audit Logs in Microsoft Azure's Entra ID <p align="center">
<img width="600" height="400" alt="image"
src="https://github.com/user-attachments/assets/14806b36-bc52-44a8-a825-615241d884e0" />
</p>
<h1>Audit Logs for Users (Azure)</h1>
This tutorial outlines the process of viewing and interpreting Audit Logs of user accounts in
Entra ID.<br />
<h2>Environments and Technologies Used</h2>
- Microsoft Azure Entra ID
<h2>Operating Systems Used </h2>
- Windows 11
<h2>Audit Logs </h2>
<p>
<img width="956" height="373" alt="Screenshot 2026-06-25 105229" src="https://github.com/user-attachments/assets/4a0653c5-4f54-4a1a-ad18-86fd90cf20ce" 

</p>
<p>
Audit Logs of user Chris Walker.
</p>
<br />
<p>
<img width="956" height="376" alt="Screenshot 2026-06-25 105427" src="https://github.com/user-attachments/assets/4b242521-b1c8-4247-9091-51d940e7f9da" 

</p>
<p>
Audit Logs of user John Doe.
</p>
<br />


---

## Security objective and validation plan

**Entra ID directory audit review.** The lab presents an IAM administrative workflow relevant to secure access and identity operations.

### Existing evidence

The original README describes: Audit records of two test users reviewed. The public rendered README contains 3 image element(s). Preserve original evidence after redaction; this addendum does not claim an additional verified result.

### Enhancement

Add event taxonomy, change ticket and evidence export.

### Proposed reproduction and validation

1. Obtain approval for an isolated lab and disposable test accounts.
2. Perform a controlled test change and check actor, target and approval reference.
3. Capture pre-change and post-change state and correlate available audit events with the lab test.
4. Test an unapproved or unsupported case and record whether access is denied or routed for review.
5. Remove only temporary lab-created access/resources after approval; document cleanup.

| Control | Expected | Actual |
|---|---|---|
| Authorized test | Approved scope only | Not run |
| Negative test | Unapproved access not granted | Not run |
| Evidence | Relevant change and outcome traceable | Not run |
| Cleanup | Temporary lab access removed | Not run |

Keep screenshots free of personal identifiers, IPs, tenant IDs, phone numbers, credentials, authentication details and system secrets. Use least privilege. Record real outcomes, not illustrative expected results.

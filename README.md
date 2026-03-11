# AWS KMS & DynamoDB Encryption Project

This project demonstrates **practical data encryption using AWS Key Management Service (KMS)** with a DynamoDB database. It’s designed to showcase hands-on skills in cloud security, encryption management, and secure access control — all essential for real-world cloud security tasks.

---

## Project Goals

- Implement **Customer-Managed Keys (CMKs)** to encrypt sensitive data.  
- Secure a **DynamoDB table** at rest using AWS KMS.  
- Test **IAM user permissions** to validate authorized and unauthorized access.  
- Understand and apply **transparent data encryption (TDE)** principles.  
- Explore **key policies and permissions** to manage data security effectively.

---

## Key Features & Skills Demonstrated

- **AWS KMS Management:**  
  Created CMKs, configured key policies, and assigned users/roles for encryption and decryption operations.

- **Database Encryption:**  
  Encrypted DynamoDB tables with CMKs. Practiced adding, retrieving, and verifying data securely.

- **Access Control & Security Testing:**  
  - Created a test IAM user with no access to the KMS key.  
  - Verified that unauthorized users are denied decryption, validating security configurations.  
  - Updated key policies to grant access and confirm authorized decryption.

- **Hands-On Cloud Security:**  
  Gained practical experience with IAM policies, least privilege principle, and managing sensitive data securely in AWS.

---

## Workflow / Steps Executed

1. **Create KMS Key**  
   - Configured CMK with admins and key users.  
   - Learned differences between AWS-managed and customer-managed keys.

2. **Encrypt DynamoDB Table**  
   - Created a DynamoDB table.  
   - Applied the CMK to ensure all data stored is encrypted at rest.

3. **Add & Verify Data**  
   - Inserted sample items into the table.  
   - Verified that authorized users could decrypt data transparently.

4. **Test Unauthorized Access**  
   - Created a test IAM user without KMS permissions.  
   - Attempted to access encrypted data, confirmed access denial.

5. **Grant Access & Validate**  
   - Updated key policies to allow the test user access.  
   - Verified that the user could now decrypt and interact with data.

---

## Learning Outcomes

- Understanding **AWS encryption mechanisms** and secure database practices.  
- Applying **transparent data encryption** in cloud services.  
- Managing **IAM permissions** and enforcing least privilege access.  
- Validating security controls in a real-world-like AWS environment.

---

## Notes

- This project was completed following a structured tutorial, but all steps were executed manually to gain practical experience.  
- Screenshots, notes, and detailed outputs are compiled in the attached PDF for reference.

---

## Technologies Used

- **AWS Key Management Service (KMS)**  
- **AWS DynamoDB**  
- **AWS IAM**  

---

**This project demonstrates my ability to work hands-on with cloud security and encryption, and serves as part of my portfolio for recruiters in cloud, security, and data protection roles.**
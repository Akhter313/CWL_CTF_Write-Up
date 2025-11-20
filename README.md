

# **CWL CTF Write-Up – Kamal Akhter**

This repository contains my complete write-up for the **CWL – CTF Task**.
The challenge includes **three tasks**:

* **On-Premise-01 (WordPress RFI/RCE Exploitation)**
* **Cloud-01 (AWS IAM Misconfigurations)**
* **On-Premise-02 (Jenkins Args4j File Disclosure)**

Each section documents the methodology, enumeration steps, exploitation path, and final flags.

---

## **On-Premise-01 – WordPress Canto Plugin RFI/RCE**

### **Overview**

The target WordPress installation uses the **Canto plugin**, a digital asset management plugin.
Version discovered: **3.0.4**, which is vulnerable to **CVE-2023-3452**, a Remote File Inclusion (RFI) vulnerability.

### **Key Steps**

* Initial enumeration using **WPScan**
* Manual version discovery via `/wp-content/plugins/canto/readme.txt`
* Vulnerability confirmed for Canto `< 3.0.5`
* Crafted malicious PHP payload for RCE
* Exposed payload using a local HTTP server + localtunnel
* Executed commands remotely via vulnerable `download.php`

### **Final Flag**

```
CWL{m@n@g3_y0uR_D1g1t@L_A$$3t5}
```

---

## **Cloud-01 – Who Am IAM? (AWS IAM Enumeration & PrivEsc)**

### **Overview**

The environment includes multiple IAM users, groups, roles, and policies.
The goal was to identify misconfigurations enabling privilege escalation.

### **Key Steps**

* Enumerated IAM users, groups, and attached policies
* Identified policies assigned to `backend-developer`
* Observed `BackendAssumeManagerRolePolicy`
* Determined the assumable role → `ManagerRole`
* Retrieved DefaultVersionId
* Identified inline policy name attached to ManagerRole

### **Flags**

* **Flag1:** ManagerRole
* **Flag2:** v1
* **Flag3:** ManagerRole-inline-policy

### **Final Base64 Flag**

```
CWL{TWFuYWdlclJvbGUrdjErTWFuYWdlclJvbGUtaW5saW5lLXBvbGljeQ==}
```

---

## **On-Premise-02 – Jenkins Args4j File Disclosure**

### **Overview**

Jenkins CLI contains a file-loading flaw due to the Args4j library, which interprets arguments prefixed with `@` as file paths.

### **Key Steps**

* Downloaded Jenkins CLI JAR
* Performed enumeration
* Attempted file disclosure using `@/etc/passwd`, `@/var/jenkins_home/...`
* Error output leaked the flag

### **Final Flag**

```
CWL{J3nK1ns_Th3_AuT0m@t10n_M@$t3r}
```

## 📄 Complete Documentation

A full detailed write-up with all screenshots and explanations is included in the repository.

You can access it here:  
[**CWL_CTF_Write-Up_Kamal_Akhter.pdf**](./CWL_CTF_Write-Up_Kamal%20Akhter.pdf)

---

## **Author**

**Kamal Akhter**
B.Tech – Cybersecurity

Email: [akhterkamal815@gmail.com](mailto:akhterkamal815@gmail.com)

---



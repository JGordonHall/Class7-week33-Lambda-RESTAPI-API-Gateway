# ⚔️ Week 33 Deployment Log  
## *Forging Infrastructure. Commanding the Cloud.*

📅 **Date:** April 21  

---

## 🛡️ Mission Brief

This repository documents the execution of **Week 33 operations**.

Objectives:

- Establish control over **AWS API Gateway (HTTP + REST)**
- Deploy and integrate **Lambda-driven endpoints**
- Enforce discipline through **Terraform (Infrastructure as Code)**
- Strengthen defenses with **AWS WAF**

All systems deployed, validated, and operational.

---

## ⚙️ Phase I: API Gateway (ClickOps Deployment)

Two gateways deployed using AWS Console:

- **HTTP API**
- **REST API**

Each gateway is integrated with a Lambda function returning structured output.

### 🔥 Execution Details

- Deployed **2 Lambda functions**
- Integrated each with its respective API Gateway
- Each endpoint returns:
  - **3 unique names**
- Total output:
  - **6 names across both endpoints**

### 📸 Proof of Work

```
/screenshots/api-gateway/
```

---

## 🧱 Phase II: Terraform (Infrastructure as Code)

Infrastructure rebuilt and extended using Terraform.

### ✅ Objectives Completed

- Recreated API Gateway + Lambda infrastructure in Terraform
- Added a **second Lambda endpoint**
- Cleaned and structured Terraform code
- Implemented **clickable outputs** for endpoint access

### 🔗 Endpoint Access

- HTTP Endpoint (Terraform Output)
- REST Endpoint (Terraform Output)

Both endpoints verified operational.

---

## 🛡️ Phase III: WAF Deployment (Terraform)

AWS WAF deployed using Terraform based on lab requirements:

https://github.com/BalericaAI/lambda/blob/main/lessonb/homework_lab_a_waf.md  

### 📸 Evidence Logged

```
/screenshots/waf/
```

Includes:

- AWS Console configuration
- Terraform apply output
- Terraform state list

---

## ⚠️ Rules of Engagement

- **No Terraform code screenshots**
- Violations result in **automatic failure**
- All submitted proof must show **deployment and validation only**

---

## 📂 Repository Structure

```
.
├── terraform/
├── lambda/
├── screenshots/
│   ├── api-gateway/
│   └── waf/
└── README.md
```

---

## 🧠 Operational Knowledge

All infrastructure in this repository can be:

- Explained  
- Justified  
- Defended  

If you cannot explain your infrastructure, you do not control it.

---

## 🏁 Status

✅ Mission Complete  
⚔️ Systems Operational  
☁️ Cloud Controlled  

(First Commit = REST API
Second Commit = HTTP API)

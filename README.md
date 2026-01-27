# AWS Managed AD + Windows Server 2019 + IAM Identity Center Integration — Steps

---

## 📍 Step 1: Create AWS Managed Microsoft Active Directory

- Log in to AWS Console
- Go to **Directory Service**
- Click **Set up directory → AWS Managed Microsoft AD**

### Choose values:

| Setting | Value |
|---|---|
| Edition | Standard (or Enterprise) |
| Directory DNS | corp.sanket.com |
| Admin password | Save securely |
| VPC & Subnets | Select AD-compatible |

- Click **Create**
- ⏳ Wait until **status becomes Active**

---

## 🖥️ Step 2: Launch a Windows Server 2019 Instance

- Go to **EC2 → Launch Instance**
- Choose AMI: **Windows Server 2019 Base**
- Instance type: **t3.medium (recommended)**
- Use same **VPC & subnet as Managed AD**

### Security group inbound:

| Port | Protocol | Purpose |
|---|---|---|
| 3389 | RDP | Remote Access |
| 53 | DNS | Domain Resolution |
| 389 | LDAP | Directory |
| 636 | LDAPS | Secure Directory |

- Launch the instance and retrieve the **Administrator password**

---

## 🔗 Step 3: Join Windows Server to Domain

### Configure DNS to use AD DNS:

- Run `ncpa.cpl`
- Right-click network adapter → **Properties**
- IPv4 → **use static DNS**
- Set DNS to **AD IPs** (from Directory Service Console)

### Join domain:

- Open **System Properties**
- Change computer name → **Domain**
- Enter:
- Provide **AD admin credentials**
- Restart the server

---

## 🧰 Step 4: Install RSAT and Management Tools

### Using GUI (Add Roles and Features)

- Open **Server Manager**
- Click **Manage → Add Roles and Features**

✔ Select:

- **Role-based installation**
- **Local server**

Remote Server Administration Tools
- **Role Administration Tools**
- **AD DS and AD LDS Tools**


- Click **Install**

---

## 🧪 Step 5: Verify Active Directory Tools

Open Start Menu:

- **Active Directory Users and Computers**
- **Active Directory Administrative Center**

---

## 🔐 Step 6: Configure IAM Identity Center

- Go to **IAM Identity Center**
- Open **Settings → Identity Source**
- Click **Change**
- Select **Active Directory**
- Choose **Existing Directory**
- Select:


- Click **Resume Sync**

---

## 👤 Step 7: Create AD Users & Groups

### Create users inside ADUC:

| Username | UPN |
|---|---|
| avinash | avinash@corp.sanket.com |
| murthy | murthy@corp.sanket.com |

### Create group:

- **Group Name:** `awsadmin`
- **Group Type:** Security

### Add members:

awsadmin → Properties → Members → Add:

- **avinash,murthy**


---

## 🔄 Step 8: Sync Users to IAM Identity Center

- Go to **IAM Identity Center → Users**
- Click **Sync now**
- Wait for users to appear:

- **avinash,murthy**


---

## 🧾 Step 9: Assign Users to AWS Accounts

- Go to **IAM Identity Center → AWS Accounts**
- Select your account
- Click **Assign Users**
- Select:

- **avinash,murthy**


- Click **Next**

---

## 🎫 Step 10: Create & Assign Permission Sets

### Create Permission Set:

- Go to **IAM Identity Center → Permission sets → Create**
- Choose **AdministratorAccess**
- Finish

### Assign to users:

- Select **avinash**
- Assign **AdministratorAccess**
- Repeat for **murthy**

---

## 🧑‍💻 Step 11: Test User Login

- Go to the **AWS Access Portal URL**

### Login:

Username: avinash@corp.sanket.com

Password: password


### Validate:

✔ Can access assigned AWS account  
✔ Can perform administrative actions  

Repeat for **murthy**

---

## 🎉 Done!

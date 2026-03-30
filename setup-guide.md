# Home Lab: Active Directory on VirtualBox

## What you'll learn
- Install Windows Server 2022
- Install and configure Active Directory Domain Services (AD DS)
- Create users and groups
- Join a Windows 10 client to the domain

## Hardware requirements
- Computer with at least 8 GB RAM
- At least 40 GB free disk space
- Windows 10/11 or macOS

## Software needed (all free)
- [VirtualBox](https://www.virtualbox.org/)
- Windows Server 2022 Evaluation (180 days) from Microsoft
- Windows 10/11 Evaluation from Microsoft

---

## Step 1: Install VirtualBox
1. Download VirtualBox from the official website
2. Run the installer (keep all default options)
3. Launch VirtualBox after installation

---

## Step 2: Create the Windows Server VM

| Setting | Value |
| :--- | :--- |
| Name | `DC-SERVER` |
| Type | Microsoft Windows |
| Version | Windows 2022 (64-bit) |
| RAM | 4096 MB (4 GB) |
| Hard disk | 40 GB (dynamically allocated) |

1. Click "New" in VirtualBox
2. Follow the wizard with the settings above
3. After creation, go to Settings → Storage
4. Add the Windows Server ISO file to the optical drive
5. Start the VM and install Windows Server

---

## Step 3: Install Active Directory

After Windows Server is installed and you're logged in:

1. Open **Server Manager**
2. Click **"Add roles and features"**
3. Click **Next** until you reach "Server Roles"
4. Check **"Active Directory Domain Services"**
5. Click **"Add Features"** when prompted
6. Click **Next** through the rest and click **Install**

### Promote the server to a Domain Controller
1. After installation, click the notification flag
2. Click **"Promote this server to a domain controller"**
3. Select **"Add a new forest"**
4. Root domain name: `lab.local`
5. Set a password (write it down!)
6. Click **Next** through defaults, then **Install**

The server will restart automatically.

---

## Step 4: Create users in Active Directory

After the server restarts, log in:

1. Open **Tools** (top right of Server Manager)
2. Select **"Active Directory Users and Computers"**
3. Right-click on your domain (`lab.local`)
4. New → Organizational Unit → Name it `Employees`
5. Right-click the `Employees` OU → New → User
6. Create at least 2 test users (e.g., `john.doe`, `jane.smith`)

---

## Step 5: Create a Windows 10 client VM

1. Create a new VM in VirtualBox (Windows 10, 2 GB RAM, 32 GB disk)
2. Install Windows 10 from the ISO
3. During setup, choose **"Domain join instead"** (not Microsoft account)

### Join the domain
1. Open Settings → System → About
2. Click **"Rename this PC (advanced)"**
3. Click **"Change"** next to "Domain or workgroup"
4. Select **"Domain"** and enter `lab.local`
5. Enter administrator credentials (from the server)
6. Restart the computer

---

## ✅ Success indicators
- You can log into the client with a domain user account
- The user appears in Active Directory
- You can access shared resources on the server

## Skills demonstrated
- Virtual machine management (VirtualBox)
- Windows Server installation and configuration
- Active Directory administration
- Basic networking (the VMs communicate automatically on the same virtual network)

<p align="center">
  Google Cloud OS Login with Custom SSH Keys and Third-Party Tools
</p>

---

## Step-01: Introduction

Google Cloud provides several methods to authenticate and connect securely to your **Compute Engine (GCE) virtual machines (VMs)** using **SSH (Secure Shell)**.  
Each approach has different management, security, and usability characteristics.

---

### SSH Access Management Options in GCP

1. **Metadata-Managed SSH Connections**
   - **Automatically Configured at Project Level:**  
     Google Cloud automatically creates temporary SSH keys when connecting through the Console or `gcloud`.  
     These keys exist for a short time (usually 5 minutes) and are ideal for quick access.
   - **Manually Managed in Metadata:**  
     You can generate your own SSH keys and upload the **public key** to project or instance metadata.  
     This gives you persistent access but requires manual key management.
   - **Instance-Level SSH Keys:**  
     Applied to a single VM instance and override project-level keys, useful for tighter control.

2. **OS Login-Managed SSH Connections (Google Recommended)**
   - Uses **IAM (Identity and Access Management)** instead of project metadata to control who can SSH into your VMs.  
   - Each user’s Linux account is automatically linked to their Google Cloud IAM identity.  
   - Centralized, auditable, and secure — ideal for organizations or multi-user environments.

---

## Step-03: Generate SSH Keys Using Cloud Shell

We’ll now create our own **SSH key pair** using **Google Cloud Shell**.

---

### What Is Cloud Shell?

Cloud Shell is a built-in terminal in the Google Cloud Console that runs in your browser.  
It gives you immediate access to a Linux environment with all GCP tools preinstalled, including the **`gcloud` CLI**.

---

### Steps

```
# 1. Open Cloud Shell from the top bar in the Console
# 2. Set your project
gcloud config set project ania-levelup

# 3. Create a directory for your SSH keys
mkdir ssh-oslogin
cd ssh-oslogin

# 4. Generate a new RSA key pair
ssh-keygen -t rsa -f ssh-keys-oslogin -C ania_levelup_gmail_com

# 5. Restrict access to your private key
chmod 400 ssh-keys-oslogin
```

## Step-04: Add Your Public SSH Key to the OS Login Profile

Now that we’ve generated a key pair, we must link the **public key** to our **OS Login user profile**.  
This step allows Google Cloud to recognize and authenticate your SSH key when connecting to a VM.

---

### Commands

```
# List existing SSH keys (before adding)
gcloud compute os-login ssh-keys list

# Add your new SSH public key to your OS Login profile
gcloud compute os-login ssh-keys add \
  --key-file=ssh-keys-oslogin.pub \
  --ttl=0
```

> **Note:**  
> The `--ttl=0` flag means the key will **never expire automatically**.  
> For better security, you can set a time limit — for example:  
> 
> ```bash
> --ttl=30m   # key will expire after 30 minutes
> ```

### Verify and Inspect

After adding your SSH key, you can verify and manage it using the following commands:

```
# List SSH keys after adding
gcloud compute os-login ssh-keys list

# Display your OS Login profile (to view your linked Linux username)
gcloud compute os-login describe-profile

# If necessary, you can remove an existing SSH key from your OS Login profile:
gcloud compute os-login ssh-keys remove --key='YOUR_PUBLIC_KEY_HASH'
```

### Explanation

- **`gcloud compute os-login ssh-keys list`** — Displays all SSH keys currently associated with your OS Login profile.  
- **`gcloud compute os-login describe-profile`** — Shows detailed information about your OS Login account, including your IAM-linked Linux username.  
- **`gcloud compute os-login ssh-keys remove`** — Lets you revoke access by removing a specific SSH key when it’s no longer needed.


## Step-05: Verify Connectivity to Your VM

Now let’s connect to your VM using your **custom OS Login SSH key** and verify that access works correctly.

---

### Steps

1. In the **Google Cloud Console**, navigate to:  
   **Compute Engine → VM Instances**

2. Copy the **External IP address** of your VM.

3. Open your terminal (macOS, Linux, or Windows PowerShell) and navigate to your SSH key directory:

   ```
   cd ssh-oslogin
   ```
4. Connect to your VM using your private key:

   ```
   ssh -i ssh-keys-oslogin ania_levelup_gmail_com@<VM_EXTERNAL_IP>
   ```

> **Note — First Connection Behavior**  
> When connecting for the first time, you may see a prompt like this:
> ```
> The authenticity of host '104.198.236.153' can't be established.
> Are you sure you want to continue connecting (yes/no/[fingerprint])?
> ```
> Type **`yes`** to continue.  
> This action adds the VM’s fingerprint to your local file:
> ```
> ~/.ssh/known_hosts
> ```
> This ensures your SSH client recognizes the host in future sessions and won’t ask for confirmation again.

### Verification and Confirmation

Once connected successfully, verify your user identity and host information by running:

```
id
hostname
```

### Confirmation

This confirms that:

- Your **private key** authenticated successfully.  
- The **public key** from your **OS Login profile** was recognized.  
- You are logged in as your **IAM-linked Linux user account**.  
- The connection to your VM in project **`ania-levelup`** is working as expected.

## Summary

In this guide, you learned how to securely access Google Compute Engine (GCE) virtual machines using **OS Login** and your **own custom SSH keys**.

### Key Takeaways

- **OS Login** integrates SSH authentication directly with **Google Cloud IAM**, removing the need to manage SSH keys manually in metadata.  
- You can generate and register your own SSH key pair, linking it to your **OS Login profile** for secure, role-based access.  
- OS Login supports both **project-level** and **instance-level** enablement, giving you flexibility in how you manage access.  
- Authentication is **IAM-driven**, short-lived, and fully **auditable** in **Cloud Logging**.  
- You can still connect from **third-party SSH clients** (e.g., PuTTY, PowerShell, or terminal) using your registered key.  
- Removing a user’s IAM role immediately revokes SSH access — ensuring centralized and compliant access management.

### In Practice

By using OS Login, you combine:
- The **security and governance** of IAM  
- The **flexibility** of SSH key authentication  
- The **control** needed for production-grade DevOps environments  

This approach is the **recommended best practice** for managing SSH access in enterprise and professional GCP projects like **`ania-levelup`**.




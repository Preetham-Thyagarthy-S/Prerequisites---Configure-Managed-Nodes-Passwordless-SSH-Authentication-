## Prerequisites

Before running this project, make sure you have the following:

* Ubuntu/Linux machine with Ansible installed.
* AWS account.
* Two or more Ubuntu EC2 instances.
* Security Group allowing SSH (Port 22) and HTTP (Port 80).
* Ansible control node with SSH access to all target servers.

## Step 1: Launch EC2 Instances

Create two or more Ubuntu EC2 instances in AWS.

Make sure:

* Port **22 (SSH)** is open.
* Port **80 (HTTP)** is open.

## Step 2: Configure Passwordless Authentication (Using SSH Key)

Copy your public SSH key to the remote server:

```bash
ssh-copy-id -f "-o IdentityFile <PATH_TO_PEM_FILE>" ubuntu@<INSTANCE_PUBLIC_IP>
```

Example:

```bash
ssh-copy-id -f "-o IdentityFile ~/Downloads/key-pair.pem" ubuntu@13.232.xxx.xxx
```

Verify the connection:

```bash
ssh ubuntu@<INSTANCE_PUBLIC_IP>
```

If the login succeeds without asking for the `.pem` file again, passwordless authentication has been configured successfully.

## Step 3: Configure Password Authentication (Optional)

If you want to authenticate using a password instead of an SSH key:

Open the SSH configuration file:

```bash
sudo nano /etc/ssh/sshd_config.d/60-cloudimg-settings.conf
```

Change:

```text
PasswordAuthentication no
```

to:

```text
PasswordAuthentication yes
```

Set a password for the Ubuntu user:

```bash
sudo passwd ubuntu
```

Restart the SSH service:

```bash
sudo systemctl restart ssh
```

Now you can connect using the server password.

## Step 4: Create an Inventory File

Create an `inventory.ini` file and add your target servers:

```ini
[web]
ubuntu@<INSTANCE_PUBLIC_IP_1>
ubuntu@<INSTANCE_PUBLIC_IP_2>
```

## Step 5: Verify Connectivity

Run the following command to verify that Ansible can connect to all target servers:

```bash
ansible all -i inventory.ini -m ping
```

If everything is configured correctly, you should receive a **SUCCESS** response from all servers.


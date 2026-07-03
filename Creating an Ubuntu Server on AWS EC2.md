# Creating an Ubuntu Server on AWS EC2

## Objective

Create a virtual Ubuntu server in the AWS cloud and access it remotely using SSH.

## Steps Performed

1. Logged in to the AWS Management Console.
2. Opened the **EC2 Dashboard**.
3. Clicked **Launch Instance**.
4. Entered an instance name.
5. Selected **Ubuntu Server 24.04 LTS** as the operating system (AMI).
6. Chose a **Free Tier eligible** instance type (`t2.micro`/`t3.micro`).
7. Created a **Key Pair** (`.pem`) for secure SSH access.
8. Used the **Default VPC** and default public subnet.
9. Enabled **Auto-assign Public IP**.
10. Configured the Security Group:
    - SSH (22) → My IP
    - HTTP (80) → Anywhere
    - HTTPS (443) → Anywhere
11. Used the default EBS storage.
12. Launched the EC2 instance.
13. Waited until the instance status showed **Running** and **2/2 Status Checks Passed**.
14. Connected to the server from Windows using SSH:

```
ssh -i "my-key.pem" ubuntu@<Public-IP>
```

## What Happened Behind the Scenes

- AWS created a **virtual machine (VM)** in one of its data centers.
- Ubuntu Server was installed on that virtual machine.
- AWS attached virtual storage (EBS) to the server.
- AWS assigned a public IP address so it could be accessed over the internet.
- The Security Group acted as a firewall, allowing only the specified traffic.
- Using SSH, I remotely logged into the Ubuntu server from my Windows computer.

##

<img width="1897" height="658" alt="Screenshot 2026-07-03 173032" src="https://github.com/user-attachments/assets/ec47a40f-ae9c-4ef4-be70-46a898280941" />
<img width="1917" height="996" alt="Screenshot 2026-07-03 182717" src="https://github.com/user-attachments/assets/9567b1f6-4d0b-431f-9fc1-5f9821f4b0d7" />
<img width="1896" height="758" alt="Screenshot 2026-07-03 182724" src="https://github.com/user-attachments/assets/96296113-d94a-4c56-a4cd-24f092151d52" />
<img width="1547" height="757" alt="Screenshot 2026-07-03 183357" src="https://github.com/user-attachments/assets/8257b2b0-2c16-4acf-af02-473576633d99" />
<img width="1581" height="746" alt="Screenshot 2026-07-03 183406" src="https://github.com/user-attachments/assets/24d10a65-be5f-4c75-b49f-32187b703c22" />
<img width="1252" height="178" alt="Screenshot 2026-07-03 183704" src="https://github.com/user-attachments/assets/445eaa94-d5cc-4eff-9d5c-7f357ff22b46" />






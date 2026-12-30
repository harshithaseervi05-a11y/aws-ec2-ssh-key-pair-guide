# EC2 Linux SSH with Key Pair

My hands-on practice notes on connecting securely to an Amazon Linux 2023 EC2 instance using a key pair, with PuTTY and PowerShell.

## What I practised

- Launched an EC2 instance (Amazon Linux 2023, t3.micro) in Asia Pacific (Mumbai), ap-south-1
- Created a key pair at launch and downloaded the .pem private key file
- Allowed SSH on Port 22 from My IP only in the security group
- Installed PuTTY and converted the .pem file to .ppk format with PuTTYgen
- Connected with PuTTY (Host Name = public IP, Port 22, SSH, Auth - Credentials - .ppk) and logged in as ec2-user
- Practised Linux commands: whoami, pwd, mkdir harshitha-lab, ls
- Connected again from PowerShell with ssh -i using the .pem file
- Terminated the practice instance after finishing

## Golden rule

- .pem for PowerShell, Git Bash, MobaXterm and Linux
- .ppk for PuTTY only
- Never share your private key file

## Guide contents

The 19-page PDF guide covers why a key pair is used, security group setup, .pem vs .ppk, PuTTYgen conversion, PuTTY and PowerShell connection steps with my masked screenshots, other connection options as guidance, troubleshooting, security lessons, interview Q&A and a final checklist.

## Security note

Public IPs, instance IDs, DNS names and fingerprints are masked in all screenshots. No private key contents are included.

## About me

HARSHITHA B - final-year ECE student at Meenakshi College of Engineering, interested in VLSI, embedded systems and cloud.

- LinkedIn: https://www.linkedin.com/in/harshitha-seervi9
- GitHub: https://github.com/harshithaseervi05-a11y

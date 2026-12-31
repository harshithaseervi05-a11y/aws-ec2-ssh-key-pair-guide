# One EC2 Linux Instance — Connected 4 Different Ways

Hands-on AWS practice by **HARSHITHA B**, final-year ECE student interested in VLSI, embedded systems and cloud.

I launched one Amazon Linux 2023 EC2 instance (**harshitha-ec2-practice**, t3.micro, Asia Pacific Mumbai ap-south-1) with a key pair, connected to it in 4 different ways, practised Linux commands in every method, and terminated the instance after practice to save cost.

## Methods practised

- Method 1: Windows PowerShell SSH — created folder `aws1`
- Method 2: Git Bash SSH — created folder `aws2`
- Method 3: MobaXterm with private key — created folder `aws3`
- Method 4: PuTTYgen (.pem to .ppk) + PuTTY — created folder `aws4`

Folders aws1, aws2, aws3 and aws4 were created with `mkdir` and verified with `ls` as proof of each connection.

## Guide

[Harshitha-B-One-EC2-4-Ways-SSH-Guide.pdf](Harshitha-B-One-EC2-4-Ways-SSH-Guide.pdf) — 22-page visual guide with:

- Screenshots in order with red-box highlights
- .pem vs .ppk explained simply
- Common SSH errors and fixes
- Security rules: never share the private key, SSH Port 22 from My IP only
- Production use cases
- 14 interview questions with answers
- Final checklist

All IP addresses and instance IDs are masked in the guide.

## Key learning

The private key stays on my laptop, the public key stays on the instance, and the private key file must never be shared. Terminate the instance after practice to avoid unnecessary charges.

## Connect

- LinkedIn: https://www.linkedin.com/in/harshitha-seervi--/
- GitHub: https://github.com/harshithaseervi05-a11y
- AWS Builder Center: https://builder.aws.com/community/@harshithaseervi09

Special thanks to Ulhas Narwade sir for his guidance and encouragement, and Amazon Web Services (AWS) for a platform to learn by doing.

#AWS #AmazonEC2 #Linux #SSH #PuTTY #CloudComputing #LearningInPublic #ECEStudent

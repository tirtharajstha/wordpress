# Machine Create in EC2 & Browser Access Remotly

This tutorial is converted from the supplied WordPress export. The original screenshots are included in the `images/` folder and linked below.

This step-by-step tutorial covers launching an Ubuntu EC2 instance on AWS, connecting via browser and SSH client, installing the Apache web server, customizing the HTML landing page, opening HTTP port 80, and verifying the live site in a browser.

## Step 1: Select the EC2 Service

In the AWS Management Console search bar, type `ec2` and select **EC2 (Virtual Servers in the Cloud)** from the Services dropdown.

![EC2 service selection](images/ec2-step-01.jpg)
*Figure 1: Search for EC2 in the AWS Management Console and select EC2.*

## Step 2: Launch an Instance and Select Ubuntu

Click **Launch instances** from the EC2 Instances dashboard, configure your instance name and tags (such as `Name` and `owner`), and select **Ubuntu (Canonical, Ubuntu, 26.04)** under *Application and OS Images (Amazon Machine Image)*.

![Click Launch instances](images/ec2-step-02.jpg)
*Figure 2: Click Launch instances on the EC2 Instances page.*

![Launch an instance screen](images/ec2-step-03.jpg)
*Figure 3: Initial Launch an instance configuration screen.*

![Add tags and select Ubuntu](images/ec2-step-04.jpg)
*Figure 4: Configure Name and owner tags and select the Ubuntu AMI.*

## Step 3: Create an SSH Key Pair

Under *Key pair (login)*, click **Create new key pair**, enter a name (e.g., `devops-tirtharaj-key`), choose **RSA** and **.pem** format, and click **Create key pair** to download the private key.

![Create SSH key pair](images/ec2-step-05.jpg)
*Figure 5: Create an RSA .pem SSH key pair.*

## Step 4: Configure Security Group and Launch the Instance

In *Network settings*, select **Create security group**, name it (e.g., `devops-vm-tirtharaj`), verify that inbound SSH (TCP port `22`) is enabled, and click **Launch instance**.

![Security group configuration](images/ec2-step-06.jpg)
*Figure 6: Configure security group settings and click Launch instance.*

## Step 5: Connect to the Instance via SSH

Once the instance state reaches **Running**, note its **Public IPv4 address** (`44.203.137.240`) and click **Connect**. You can connect directly in the browser using **EC2 Instance Connect** or from a local terminal/PowerShell using your downloaded `.pem` key file.

![Instance summary and Public IP](images/ec2-step-07.jpg)
*Figure 7: Instance details showing Running state and Public IPv4 address.*

![EC2 Instance Connect in browser](images/ec2-step-08.jpg)
*Figure 8: Connect to Linux instance using EC2 Instance Connect in the web browser.*

![Browser SSH terminal session](images/ec2-step-09.jpg)
*Figure 9: Active Ubuntu shell session in the browser.*

![SSH client connection instructions](images/ec2-step-10.jpg)
*Figure 10: In SSH client tab showing chmod and ssh connection commands.*

![PowerShell SSH connection](images/ec2-step-11.jpg)
*Figure 11: Connecting to the EC2 instance from Windows PowerShell via SSH.*

## Step 6: Install the Apache Web Server

Update the package index and install Apache2 by running:

```bash
sudo apt update && sudo apt install apache2 -y
```

![Install Apache2](images/ec2-step-12.jpg)
*Figure 12: Installing Apache2 on the Ubuntu EC2 instance.*

## Step 7: Edit the HTML Landing Page

Open the default web root file in Vim using `sudo vim /var/www/html/index.html`, replace the HTML with your custom **Hello, World!** markup, and save and exit with `:wq!`.

```bash

<!DOCTYPE html>
<html>
<head>
    <title>AWS EC2 Practice Lab</title>

    <style>
        body {
            margin: 0; height: 100vh; display: grid; place-items: center;
            background: #fdf6f0; font-family: Georgia, serif; color: #3d2c2e;
        }
        .card {
            text-align: center; padding: 2rem 3rem;
            background: #fff; border-radius: 30px; box-shadow: 0 10px 30px rgba(0, 0, 0, 0.06);
        }
        h1 { font-size: 2.8rem; font-weight: normal; margin: 0 0 0.5rem; }
        p { font-family: system-ui, sans-serif; color: #7a6366; margin: 0; font-size: 1.1rem; }
    </style>
</head>
<body>
    <div class="card">
        <h1>Hello, World!</h1>
        <p>This is my first practice lab in AWS EC2</p>
    </div>
</body>
</html>

```
![Open index.html in vim](images/ec2-step-13.jpg)
*Figure 13: Opening /var/www/html/index.html in Vim.*

![Edit index.html content](images/ec2-step-14.jpg)
*Figure 14: Editing the HTML page with Hello, World! content and saving with :wq!.*

## Step 8: Configure Inbound HTTP Port 80

Return to the EC2 Console, open the instance's **Security** tab, click your security group (`sg-0e5a306d1fd73354b`), click **Edit inbound rules**, add a rule for **HTTP** (TCP port `80`, Source `Anywhere-IPv4` / `0.0.0.0/0`), and click **Save rules**.

![Instance Security tab](images/ec2-step-15.jpg)
*Figure 15: Navigating to the security group from the instance Security tab.*

![Add HTTP port 80 inbound rule](images/ec2-step-16.jpg)
*Figure 16: Adding HTTP port 80 (0.0.0.0/0) to inbound rules and saving.*

## Step 9: Verify Hello World in the Browser

Open a new browser tab and navigate to `http://44.203.137.240` (your instance's Public IPv4 address) to view your live **Hello, World!** web page.

![Final Hello World browser output](images/ec2-step-17.jpg)
*Figure 17: Live Hello, World! page rendered in the browser via Public IPv4.*

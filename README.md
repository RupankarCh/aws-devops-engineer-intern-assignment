# AWS DevOps Engineer Intern Assignment

## Candidate Details

- **Name:** Rupankar Chakraborty
- **College:** Brainware University
- **Branch:** B.Sc. Advanced Networking & Cyber Security
- **Email:** your-email@example.com

---

## Objective

Deploy a simple website on an AWS EC2 instance using Nginx and document the complete process.

---

## AWS Services Used

- Amazon EC2
- Security Groups

---

## Linux Commands Used

### Update Packages

```bash
sudo apt update
sudo apt upgrade -y
```

### Install Nginx

```bash
sudo apt install nginx -y
```

### Check Nginx Status

```bash
sudo systemctl status nginx
```

### Restart Nginx

```bash
sudo systemctl restart nginx
```

### Disk Usage

```bash
df -h
```

### Memory Usage

```bash
free -h
```

### Running Processes

```bash
ps -ef | grep nginx
```

---

## Website Deployment Steps

1. Launch Ubuntu EC2 Instance
2. Create Security Group
3. Allow ports:
   - SSH (22)
   - HTTP (80)
4. Connect using SSH
5. Install Nginx
6. Replace default Nginx page with custom `index.html`
7. Access website using EC2 Public IP

---

## Repository Contents

- index.html
- README.md

---

## Outcome

Successfully deployed a custom HTML website on an AWS EC2 Ubuntu instance using Nginx.

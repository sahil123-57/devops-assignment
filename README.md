# DevSecOps Assignments — DevOps Track

Two assignments covering containerisation + CI/CD and Infrastructure as Code on AWS.

---

## Assignment 1 — Automated Container Build Pipeline

### What it does
A minimal Python/Flask "Hello World" web app packaged into a Docker container. A GitHub Actions workflow automatically builds the image and pushes it to Docker Hub on every push to `main`.

### Project structure
```
assignment1/
├── app.py                        # Flask application
├── requirements.txt              # Python dependencies
├── Dockerfile                    # Container definition
└── .github/
    └── workflows/
        └── docker-build.yml      # CI/CD pipeline
```

### Run locally (without Docker)
```bash
cd assignment1
pip install -r requirements.txt
python app.py
# Visit http://localhost:5000
```

### Run locally with Docker
```bash
cd assignment1
docker build -t hello-world-app .
docker run -p 5000:5000 hello-world-app
# Visit http://localhost:5000
```

### Setting up GitHub Actions (CI/CD)

1. Push this repository to GitHub.

2. Go to your Docker Hub account and create an **Access Token**:
   - Docker Hub → Account Settings → Security → New Access Token

3. In your GitHub repo, go to **Settings → Secrets and variables → Actions** and add:
   - `DOCKER_USERNAME` — your Docker Hub username
   - `DOCKER_TOKEN` — the access token you just created

4. Push any change to `main`. The workflow will trigger automatically, build the image, and push it to Docker Hub as `<your-username>/hello-world-app:latest`.

---

## Assignment 2 — Foundational Cloud Provisioning

### What it does
Terraform code that provisions a complete, working network and compute environment on AWS:
- A VPC with a CIDR block of `10.0.0.0/16`
- A public subnet with auto-assigned public IPs
- An Internet Gateway and Route Table wired together
- A Security Group allowing SSH (22) and HTTP (80)
- A `t2.micro` EC2 instance running Apache HTTP Server
- Terraform outputs that print the public IP after apply

### Project structure
```
assignment2/
├── main.tf        # All AWS resources
├── variables.tf   # Input variables (region)
└── outputs.tf     # Public IP and resource IDs
```

### Prerequisites
- [Terraform](https://developer.hashicorp.com/terraform/install) installed
- AWS CLI configured with credentials (`aws configure`)
  - You need an IAM user with EC2 and VPC permissions

### Usage

```bash
cd assignment2

# 1. Initialise — downloads the AWS provider
terraform init

# 2. Preview changes — see what will be created
terraform plan

# 3. Apply — actually create the resources on AWS
terraform apply
# Type 'yes' when prompted

# After apply completes, the terminal will print:
# instance_public_ip = "x.x.x.x"
# Open http://<public_ip> in a browser to see the Apache page.

# 4. Destroy — tear everything down when done
terraform destroy
# Type 'yes' when prompted
```

### Notes
- The EC2 AMI is fetched dynamically (latest Amazon Linux 2023), so no hardcoded AMI IDs.
- `t2.micro` is free-tier eligible.
- The `user_data` script installs and starts Apache automatically on first boot (allow ~60 seconds after apply before hitting the IP in a browser).

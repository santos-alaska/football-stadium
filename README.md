# Football Stadium App Deployment — Step By Step Guide

A step-by-step guide to deploying the Football Stadium app with Jenkins, SonarQube, Trivy, Docker, and AWS EKS.

---

## Part I: Docker Deployment

### Step 1: Basic Setup

#### 1.1. Launch a VM

Launch 1 EC2 instance: **Ubuntu 24.04, t2.large, 28 GB**, name it `FS-Server`.

Open the following ports in the Security Group attached to this VM:

| Type | Protocol | Port range | Purpose |
|---|---|---|---|
| SMTP | TCP | 25 | Sending emails between mail servers |
| Custom TCP | TCP | 3000–10000 | Node.js, Grafana, Jenkins (8080), custom web apps |
| HTTP | TCP | 80 | Unencrypted web traffic (Nginx, Apache) |
| HTTPS | TCP | 443 | Secure web traffic (SSL/TLS) |
| SSH | TCP | 22 | Remote server access |
| Custom TCP | TCP | 6443 | Kubernetes API server |
| SMTPS | TCP | 465 | Secure SMTP (SSL/TLS) |
| Custom TCP | TCP | 30000–32767 | Kubernetes NodePort service range |

#### 1.2. Create an IAM User for EKS

1. Create an IAM user (don't use the root account to create the EKS cluster).
2. Attach these policies:
   - `AmazonEC2FullAccess`
   - `AmazonEKS_CNI_Policy`
   - `AmazonEKSClusterPolicy`
   - `AmazonEKSWorkerNodePolicy`
   - `AWSCloudFormationFullAccess`
   - `IAMFullAccess`
3. Attach this inline policy to the same user:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "VisualEditor0",
            "Effect": "Allow",
            "Action": "eks:*",
            "Resource": "*"
        }
    ]
}
```

4. Create an access key for this user.

#### 1.3. Create the EKS Cluster

Connect to the `FS-Server` VM:

```bash
sudo apt update
```

**Install AWS CLI:**

```bash
sudo apt install unzip
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
aws --version
```

**Install kubectl:**

```bash
curl -o kubectl https://amazon-eks.s3.us-west-2.amazonaws.com/1.19.6/2021-01-05/bin/linux/amd64/kubectl
chmod +x ./kubectl
sudo mv ./kubectl /usr/local/bin
kubectl version --short --client
```

**Install eksctl:**

```bash
curl --silent --location "https://github.com/weaveworks/eksctl/releases/latest/download/eksctl_$(uname -s)_amd64.tar.gz" | tar xz -C /tmp
sudo mv /tmp/eksctl /usr/local/bin
eksctl version
```

**Create the cluster** (run each block separately):

```bash
eksctl create cluster --name=football-stadium \
                      --region=us-east-1 \
                      --zones=us-east-1a,us-east-1b \
                      --without-nodegroup
```
Takes 5–10 minutes. Verify in the EKS Console once done.

> `--version` is intentionally omitted so eksctl uses its current default Kubernetes version. Check what it picked with `eksctl get cluster --name=football-stadium --region=us-east-1`.

```bash
eksctl utils associate-iam-oidc-provider \
    --region us-east-1 \
    --cluster football-stadium \
    --approve
```
This enables IAM roles for service accounts (IRSA) via OIDC, allowing pods to securely assume IAM roles instead of relying on broad node-level permissions.

```bash
eksctl create nodegroup --cluster=football-stadium \
                       --region=us-east-1 \
                       --name=node2 \
                       --node-type=t3.medium \
                       --nodes=3 \
                       --nodes-min=2 \
                       --nodes-max=4 \
                       --node-volume-size=20 \
                       --ssh-access \
                       --ssh-public-key=<YOUR-KEY-PAIR-NAME> \
                       --managed \
                       --asg-access \
                       --external-dns-access \
                       --full-ecr-access \
                       --appmesh-access \
                       --alb-ingress-access
```
Replace `<YOUR-KEY-PAIR-NAME>` with your EC2 key pair name (no `.pem` extension). It takes about 5–10 minutes to create.


---

### Step 2: Tools Installation

#### 2.1. Install Jenkins

```bash
vi jenkins.sh
```

Paste:

```bash
sudo apt update
sudo apt install fontconfig openjdk-21-jre -y
java -version
sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc \
  https://pkg.jenkins.io/debian-stable/jenkins.io-2026.key
echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc]" \
  https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null
sudo apt update
sudo apt install jenkins -y
sudo systemctl start jenkins
sudo systemctl status jenkins
```

```bash
sh jenkins.sh
```

Open port 8080, access Jenkins in your browser, and complete the setup wizard.

#### 2.2. Install Docker

```bash
vi docker.sh
```

Paste:

```bash
# Step 1: Remove conflicting old packages
sudo apt remove $(dpkg --get-selections docker.io docker-compose docker-compose-v2 docker-doc podman-docker containerd runc | cut -f1)

# Step 2: Add Docker's official GPG key
sudo apt update
sudo apt install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Step 3: Add Docker's apt repository
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF

sudo apt update

# Step 4: Install Docker
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin -y

# Step 5: Verify installation
sudo systemctl status docker
sudo docker run hello-world
```

```bash
sh docker.sh
```

 grant it access:

```bash
sudo usermod -aG docker jenkins
sudo systemctl restart jenkins
```

Log in to DockerHub:

```bash
docker login -u <YourDockerHubUsername>
```

#### 2.3. Install Trivy

```bash
vi trivy.sh
```

Paste:

```bash
#!/bin/bash
sudo apt-get install wget apt-transport-https gnupg
wget -qO - https://aquasecurity.github.io/trivy-repo/deb/public.key | gpg --dearmor | sudo tee /usr/share/keyrings/trivy.gpg > /dev/null
echo "deb [signed-by=/usr/share/keyrings/trivy.gpg] https://aquasecurity.github.io/trivy-repo/deb generic main" | sudo tee -a /etc/apt/sources.list.d/trivy.list
sudo apt-get update
sudo apt-get install trivy
```

```bash
sh trivy.sh
```

#### 2.4. SonarQube Setup

```bash
docker run -d --name sonar -p 9000:9000 sonarqube:lts-community
docker images
```

Access SonarQube at `http://<your-server-ip>:9000`. Default login: `admin` / `admin` — set a new password when prompted.

> **Note:** Stopping/starting your EC2 instance changes its public IP (unless you attach an Elastic IP). If SonarQube becomes unreachable after a restart, check `docker ps -a` first, and update any bookmarked URLs, the Jenkins SonarQube server config, and the webhook URL (below) with the new IP.

---

### Step 3: Configure Jenkins

#### 3.1. Install Plugins

Eclipse Temurin Installer, SonarQube Scanner, NodeJS, Docker, Docker Commons, Docker Pipeline, Docker API, docker-build-step, Pipeline Stage View, Email Extension Template, Kubernetes, Kubernetes CLI, Kubernetes Client API, Kubernetes Credentials, Config File Provider, Prometheus Metrics.

#### 3.2. SonarQube Token & Server Config

1. In SonarQube: **My Account → Security → Generate Token**.
2. In Jenkins: **Manage Jenkins → Credentials** → add a *Secret text* credential with this token → ID: `Sonar-token`.
3. In Jenkins: **Manage Jenkins → System → SonarQube servers** → add a server named `sonar-server` with your SonarQube URL and the token credential.

#### 3.3. Docker Credentials

**Manage Jenkins → Credentials → Global → Add Credentials**
- Kind: Username with password
- Username: `<your DockerHub username>`
- Password: `<your DockerHub password or access token>`
- ID: `docker-cred`

#### 3.4. Tools Configuration

**Manage Jenkins → Tools:**
- JDK installation named `jdk17` (auto-install OpenJDK 17)
- NodeJS installation named `node23` (recommend Node 18 or 20 LTS, not the latest major version, to avoid SonarQube analyzer compatibility warnings)
- SonarQube Scanner installation named `sonar-scanner`

#### 3.5. SonarQube Webhook (important)

Without this, the pipeline's Quality Gate stage will hang indefinitely.

In SonarQube: **Administration → Configuration → Webhooks → Create**
- Name: `Jenkins`
- URL: `http://<jenkins-server-ip>:8080/sonarqube-webhook/`

>  Don't forget the trailing slash.

---

### Step 4: Email Integration

1. Go to **Gmail → profile icon → Your Google Account → search "App Passwords"** → enter your Gmail password → Next → App name: `jenkins` → Create → copy the generated password (remove spaces).

2. In Jenkins: **Manage Jenkins → Security → Credentials → (Global) → Add Credentials**
   - Kind: Username with password
   - Username: `<your email>`
   - Password: `<the app password>`
   - ID: `email-creds`

3. **Manage Jenkins → System → Extended Email Notification:**
   - SMTP Server: `smtp.gmail.com`
   - SMTP Port: `465`
   - Advanced → Credentials: `email-creds` → check **Use SSL** (leave **Use OAuth 2.0** unchecked unless you've actually set up OAuth client credentials)
   - Default Content Type: HTML

4. Scroll to the separate **Email Notification** section:
   - SMTP Server: `smtp.gmail.com`
   - Advanced → check **Use SMTP Authentication**, Username/Password as above, check **Use SSL**, Port: `465`, Reply-To: your email, Charset: UTF-8
   - Check **Test configuration by sending test e-mail** → enter a recipient → **Test Configuration** → confirm delivery.

5. Under **Default Triggers** (Ctrl+F to find it): check **Always**, **Failure – Any**, **Success** → Apply → Save.

> If build notification emails don't arrive but the test email above works, double-check the **Extended Email Notification** section specifically — that's what the pipeline's `emailext` step actually uses.

---

### Step 5: Create the Pipeline Job

 See the `Jenkinsfile` in the repo root for the full pipeline, copy the pipeline script without k8s

Before running it, update these values to match your own setup:

- `DOCKER_IMAGE` → your DockerHub username/repo, e.g. `<your-dockerhub-username>/football-stadium:latest`
- Git URL in the "Checkout from Git" stage → your fork of this repository
- SonarQube `projectName` / `projectKey` → a name unique to your project
- Credential IDs (`docker-cred`, `Sonar-token`, email credentials) → must exactly match what you created in Jenkins
- The `to:` email address in the `post` block → your own notification email

In Jenkins: **New Item → Pipeline** → copy and paste the Jenkinsfile from the repo → Save → **Build Now**.

Once "Deploy to Container" completes, access the app at:

```
http://<your-server-public-ip>:3000
```

---

## Part II: Kubernetes Deployment

Now for part 2 we use the jenkins file with k8s, but before running the Kubernetes-enabled pipeline stage:

**1. Find which OS user Jenkins runs as:**
```bash
ps aux | grep jenkins
```
(Almost always `jenkins`.)

**2. Switch to the jenkins user:**
```bash
sudo -su jenkins
whoami   # should print: jenkins
```

**3. Configure AWS credentials for the jenkins user specifically:**
```bash
aws configure
```
This creates `/var/lib/jenkins/.aws/credentials`.

**4. Verify the credentials:**
```bash
aws sts get-caller-identity
```
Expected output:
```json
{
    "UserId": "EXAMPLEUSERID",
    "Account": "123456789012",
    "Arn": "arn:aws:iam::123456789012:user/example-user"
}
```

**5. Exit and restart Jenkins:**
```bash
exit
sudo systemctl restart jenkins
```

**6. Switch back and generate the kubeconfig:**
```bash
sudo -su jenkins
aws eks update-kubeconfig --name football-stadium --region us-east-1
kubectl get nodes   # should list your worker nodes as Ready
```

### Kubernetes Manifests

`deployment.yml` and `service.yml` are kept in the project repository root alongside the Jenkinsfile.

Key values to check when forking this project:
- `image:` → your DockerHub image, matching `DOCKER_IMAGE` in the Jenkinsfile
- `containerPort` / `targetPort` → must match whatever port your app's container actually listens on internally (e.g. `80` if served via Nginx)
- `app` labels → must match exactly across the Deployment's `selector.matchLabels`, its pod template labels, and the Service's `selector`

`Go to jenkins and build the pipeline again.

### Accessing the App

```bash
kubectl get svc <your-service-name>
```

Look at the `EXTERNAL-IP` column — for AWS this is a DNS hostname, not a plain IP. If it shows `<pending>`, wait a couple of minutes and re-check; AWS takes time to provision the Load Balancer.

Access the app at:
```
http://<the-external-ip>
```

---

## Cleanup

To avoid ongoing AWS charges once you're done:

**1. Delete the cluster:**

```
eksctl delete cluster --name=football-stadium --region=us-east-1
```

**2. Verify everything is gone:**

```bash
eksctl get cluster --region=us-east-1
```

Also check the AWS Console (**EC2 → Load Balancers**, **EC2 → Instances**, **EKS**) for any leftover resources.

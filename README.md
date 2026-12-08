# Shop Lab: Disks, Permissions and AWS Access on EKS

A hands-on practice project for learning, by breaking things on purpose and fixing them:

1. **Formatting** an EBS disk
2. **Mounting** an EBS disk
3. **fsGroup**: putting `appuser` and the disk on the same team in a pod
4. **The API call** from a pod to S3, and how the **service account**, the **IAM role** and **IAM permissions** fit together

Written for someone who is **not from an IT background**. Every command is explained piece by piece.

---

## About this project

I built this lab to learn Kubernetes and AWS from scratch, coming from a non-IT background. Rather than only reading, I **broke each thing on purpose, read the real error, and fixed it**.

📝 **Read the story behind it:** [ARTICLE.md](ARTICLE.md), also published on Medium: *From "Permission denied" to "AccessDenied": What I Learned Breaking Kubernetes on AWS on Purpose*

### What this project demonstrates

| Skill | Where in the lab |
|---|---|
| Creating, attaching, **formatting** (`mkfs`) and **mounting** an EBS disk on Linux | Part A |
| Reading Linux file ownership and permissions (`ls -l`, `chmod`, `chgrp`, groups) | Part A |
| Troubleshooting EC2 connectivity (no public IP, blackhole route) with an **EC2 Instance Connect Endpoint** | Part A |
| Creating an **EKS** cluster with `eksctl`, and installing the **EBS CSI driver** | Part B |
| Dynamic storage with a **StorageClass** and **PersistentVolumeClaim** | Part B |
| Diagnosing a **CrashLoopBackOff** caused by `Permission denied`, and fixing it with **`fsGroup`** | Part C |
| **IRSA**: linking a Kubernetes **service account** to an **IAM role** | Part D |
| Diagnosing an **S3 `AccessDenied`** from an API call, and fixing it with a **least-privilege IAM policy** | Part D |
| Full **cleanup** of AWS resources to avoid unexpected costs | Cleanup |

### Tools used

AWS (EC2, EBS, S3, IAM, EKS) · Kubernetes · `kubectl` · `eksctl` · AWS CLI · Linux (Amazon Linux 2023, Ubuntu) · VS Code

### Files in this repository

| File | What it is |
|---|---|
| `README.md` | This file: the complete hands-on lab |
| `SETUP-VSCODE-LINUX.md` | Setting up VS Code, the AWS CLI, kubectl and eksctl on Linux |
| `ARTICLE.md` | The write-up of my learning journey (also on Medium) |

---

## How to read this guide

Throughout the guide you'll see two kinds of boxes:

> 🔗 **You read this:** points back to an idea from the lessons, so you can see it happening for real.

> ⚠️ **Watch out:** a common mistake or something that surprises beginners.

Code blocks are commands you type (or copy and paste) into the terminal. Below each one is a **"What it means"** breakdown.

---

## The big picture

We'll build a tiny pretend shop app in four parts:

| Part | What you'll do | Lesson it practises |
|---|---|---|
| **A** | Format and mount an EBS disk **by hand** on a plain server | Steps 1 and 2, plus seeing "Permission denied" for real |
| **B** | Create an EKS cluster and teach it to use EBS disks | Kubernetes formats and mounts disks for you |
| **C** | Run a pod as `appuser`, watch it **crash**, then fix it with **fsGroup** | Step 3 (Story 1: Linux "Permission denied") |
| **D** | Have a pod read `config.json` from S3, watch it get **AccessDenied**, then fix the **IAM role** | Step 4 (Story 2: AWS IAM "AccessDenied") |

---

## ⚠️ Before you start: cost and safety

- This lab uses **real AWS resources that cost money by the hour**: an EKS cluster, EC2 servers and EBS disks. Costs are small for a few hours, but **they keep running until you delete them**.
- Do the whole lab **in one sitting** (allow about 2–3 hours) and **always finish with the [Cleanup](#cleanup-do-not-skip) section**.
- Use a **personal practice AWS account**, not your company's production account.
- You need to be signed in to AWS as a user with **administrator** permissions in that practice account.

---

## Part 0: Set up your workspace

> 💻 **Using VS Code on Linux instead of CloudShell?** Follow **`SETUP-VSCODE-LINUX.md`** instead of this whole Part 0, then come back and start at **Part A**.

### 0.1 Open AWS CloudShell

**CloudShell** is a terminal (a command window) that runs inside your web browser, already signed in to your AWS account. You don't have to install anything on your own computer.

1. Sign in to the AWS Console.
2. In the top-right corner, choose the region **US East (N. Virginia) us-east-1**.
3. Click the **CloudShell** icon (a small `>_` symbol) in the top bar.
4. Wait for the black terminal window to appear.

CloudShell already has two of the three tools we need:
- **`aws`**: the AWS command line, for talking to AWS services
- **`kubectl`**: the phone line to the Kubernetes control room

### 0.2 Install `eksctl`

**`eksctl`** is a helper tool that makes creating EKS clusters much easier. First, check whether it's already installed:

```bash
eksctl version
```

**What it means:** "Tell me which version of eksctl you have." If you see a version number, skip to step 0.3. If you see `command not found`, install it:

```bash
mkdir -p ~/bin
curl -sL "https://github.com/eksctl-io/eksctl/releases/latest/download/eksctl_Linux_amd64.tar.gz" | tar -xz -C ~/bin
echo 'export PATH=$HOME/bin:$PATH' >> ~/.bashrc
source ~/.bashrc
eksctl version
```

**What it means, line by line:**
- `mkdir -p ~/bin`: **m**a**k**e a **dir**ectory (folder) called `bin` in your home folder (`~` means "my home folder"). `-p` means "don't complain if it already exists."
- `curl -sL "..."`: download a file from the internet. `-s` = silent (no progress bar), `-L` = follow redirects.
- `| tar -xz -C ~/bin`: the `|` (pipe) passes the download straight into `tar`, which unpacks it. `-x` = extract, `-z` = it's compressed, `-C ~/bin` = put the result in the `bin` folder.
- `echo '...' >> ~/.bashrc`: add a line to your terminal's startup file so it always knows to look in `~/bin` for programs. `>>` means "add to the end of the file."
- `source ~/.bashrc`: re-read that startup file now, so the change takes effect right away.
- `eksctl version`: check that it worked.

### 0.3 Save your lab settings

We'll reuse a few names over and over. Instead of typing them every time, we save them as **variables**: short nicknames the terminal remembers.

```bash
cat <<EOF > ~/lab-vars.sh
export CLUSTER=shop-lab
export REGION=us-east-1
export ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
export BUCKET=shop-files-$(aws sts get-caller-identity --query Account --output text)
EOF

source ~/lab-vars.sh
echo "Cluster: $CLUSTER | Region: $REGION | Account: $ACCOUNT_ID | Bucket: $BUCKET"
```

**What it means:**
- `cat <<EOF > ~/lab-vars.sh ... EOF`: "write everything between this line and the word `EOF` into a file called `lab-vars.sh`." We'll use this trick many times to create files. `EOF` just means "end of file"; it's a marker for where the text stops.
- `export CLUSTER=shop-lab`: create a variable called `CLUSTER` holding the value `shop-lab`. Later, writing `$CLUSTER` means "insert shop-lab here."
- `$(aws sts get-caller-identity --query Account --output text)`: run a command and insert its answer. This one asks AWS "who am I?" and keeps only your **12-digit account number**.
- `BUCKET=shop-files-<your account number>`: S3 bucket names must be **unique across the whole world**, so we add your account number to make it yours.
- `source ~/lab-vars.sh`: load those variables into the terminal now.
- `echo "..."`: print a message, so you can check the values look right.

> ⚠️ **Watch out:** CloudShell forgets variables when it restarts or times out. If a command later complains about something being empty, just run `source ~/lab-vars.sh` again.

### 0.4 Time-saving tip: start the cluster now

Creating the EKS cluster (Part B) takes **15–20 minutes**. You can start it now and do Part A while you wait. Jump to [step B.1](#b1-create-the-cluster), run that one command, then open a **second CloudShell tab** (the `+` button in CloudShell) for Part A. In the new tab, run `source ~/lab-vars.sh` first.

---

## Part A: Format and mount an EBS disk by hand (steps 1 and 2)

**Goal:** do by hand exactly what Kubernetes will later do automatically, so you understand what's going on underneath.

> 🔗 **You read this:** *"Mounting is like plugging a USB drive into a computer."* In this part you'll create a blank "USB drive" (an EBS disk), plug it in, prepare it and look inside.

### A.1 Launch a small practice server (in the console)

We need a plain Linux computer to plug the disk into. In AWS, that's an **EC2 instance**.

1. Open the **EC2** console, then click **Launch instance**.
2. **Name:** `practice-box`
3. **Image (AMI):** Amazon Linux 2023 (the default)
4. **Instance type:** `t3.micro`
5. **Key pair:** choose **Proceed without a key pair** (we'll connect through the browser instead).
6. **Network settings:** leave the defaults (allow SSH traffic).
7. Click **Launch instance**.
8. Open the new instance and note two things:
   - **Instance ID** (looks like `i-0abc123...`)
   - **Availability Zone** (looks like `us-east-1a`), shown on the **Networking** tab

Now save them as variables in CloudShell (replace the example values with yours):

```bash
export INSTANCE_ID=i-0abc1234567890def
export AZ=us-east-1a
```

> 🔗 **Why the Availability Zone matters:** an Availability Zone is one AWS data centre area. **An EBS disk can only be plugged into a server in the same zone**, just as you can't plug a USB drive into a computer in a different building. Kubernetes has to respect this rule too (you'll see it in Part B).

### A.2 Create a blank EBS disk

```bash
export VOLUME_ID=$(aws ec2 create-volume \
  --availability-zone $AZ \
  --size 1 \
  --volume-type gp3 \
  --tag-specifications 'ResourceType=volume,Tags=[{Key=Name,Value=practice-disk}]' \
  --query VolumeId --output text)

echo $VOLUME_ID
aws ec2 wait volume-available --volume-ids $VOLUME_ID
```

**What it means:**
- `aws ec2 create-volume`: "AWS, please create a new EBS disk." (In AWS, a disk is called a **volume**.)
- `--availability-zone $AZ`: put it in the **same zone as our server**.
- `--size 1`: make it 1 GB. That's plenty for practice.
- `--volume-type gp3`: the standard, general-purpose disk type.
- `--tag-specifications ...`: give it the label `practice-disk`, so you can spot it in the console.
- `--query VolumeId --output text`: from AWS's long reply, keep only the disk's ID.
- `export VOLUME_ID=$( ... )`: save that ID in a variable.
- The `\` at the end of a line means "the command continues on the next line." It's only there to make long commands easier to read.
- `aws ec2 wait volume-available`: pause until the disk is ready to use.

### A.3 Plug the disk into the server (attach)

```bash
aws ec2 attach-volume \
  --volume-id $VOLUME_ID \
  --instance-id $INSTANCE_ID \
  --device /dev/sdf
```

**What it means:**
- `attach-volume`: plug this disk into this server.
- `--device /dev/sdf`: the "socket name" we suggest for it. (Surprise coming in the next step: Linux may give it a different name.)

The disk is now **physically connected**, but it's still **blank**. Like a brand-new USB drive, it can't hold files until it's formatted.

### A.4 Connect to the server

1. In the EC2 console, select `practice-box`, then click **Connect**.
2. Choose the **EC2 Instance Connect** tab, then click **Connect**.
3. A new terminal opens in your browser. **This is the server itself**, not CloudShell.

> ⚠️ **Watch out:** from now until step A.11, type the commands into the **server's terminal**, not CloudShell.

### A.5 Find the disk

```bash
lsblk
```

**What it means:** **l**i**s**t **bl**oc**k** devices, meaning "show me every disk plugged into this computer." You'll see something like:

```
NAME          SIZE  TYPE  MOUNTPOINTS
nvme0n1         8G  disk
└─nvme0n1p1     8G  part  /
nvme1n1         1G  disk
```

- `nvme0n1` (8G) is the server's **main disk**, already mounted at `/` (the top of the folder tree).
- `nvme1n1` (1G) is **our new disk**. Notice the **MOUNTPOINTS column is empty**: it's plugged in but not yet usable.

> ⚠️ **Watch out:** we asked for `/dev/sdf`, but Linux calls it `nvme1n1`. That's normal on modern AWS servers, so don't worry. Always use `lsblk` to find the real name; the **size** (1G) is how you recognise it.

### A.6 Check whether the disk is blank

```bash
sudo file -s /dev/nvme1n1
```

**What it means:**
- `sudo`: "do this **as root**," with the master key for one command. Looking at a raw disk needs root.
- `file -s`: "what kind of thing is this?"
- `/dev/nvme1n1`: our new disk. (`/dev` is the folder where Linux lists all devices.)

**Expected answer:** `/dev/nvme1n1: data`. The word **`data`** means it's **blank**: no filesystem yet.

> ⚠️ **Watch out:** **never format a disk that already has a filesystem.** Formatting erases everything on it. On a real job, always run this check first.

### A.7 Format the disk (step 1 ✅)

```bash
sudo mkfs -t ext4 /dev/nvme1n1
```

**What it means:**
- `mkfs`: **m**a**k**e a **f**ile**s**ystem. Formatting means drawing the "shelves and labels" on a blank disk, so it can store files and folders.
- `-t ext4`: the filesystem type. **ext4** is a very common Linux format, much like NTFS on Windows.

Check again:

```bash
sudo file -s /dev/nvme1n1
```

Now it should say something like `Linux rev 1.0 ext4 filesystem data`. The disk is formatted.

### A.8 Mount the disk (step 2 ✅)

```bash
sudo mkdir /data
sudo mount /dev/nvme1n1 /data
df -h /data
```

**What it means:**
- `sudo mkdir /data`: create an empty folder called `/data`. This will be the **doorway** to the disk.
- `sudo mount /dev/nvme1n1 /data`: "connect the disk to the `/data` doorway." From now on, anything saved in `/data` actually goes onto the EBS disk.
- `df -h /data`: **d**isk **f**ree, meaning "how much space does `/data` have?" `-h` = human-friendly sizes (like `974M` instead of a huge number).

You should see about 1 GB, mounted on `/data`. 🎉

> 🔗 **You read this:** *"Mounting just means plugging that storage into the pod and making it show up as a folder, for example `/app/data`."* You just did exactly that, by hand.

### A.9 See "Permission denied" for real (Story 1)

First, look at who owns the new disk:

```bash
ls -ld /data
```

**What it means:** **l**i**s**t, with `-l` = long details and `-d` = "show the folder itself, not what's inside it." You'll see:

```
drwxr-xr-x. 3 root root 4096 Dec  8 10:00 /data
```

Reading it left to right:

| Piece | Meaning |
|---|---|
| `d` | It's a **d**irectory (folder) |
| `rwx` | The **owner** can **r**ead, **w**rite and enter (e**x**ecute) |
| `r-x` | The **group** (team) can read and enter, but **not write** (`-` = no) |
| `r-x` | **Everyone else** can read and enter, but **not write** |
| `root` (first) | The **owner** is root |
| `root` (second) | The **group** is root's group |

> 🔗 **You read this:** *"The EBS disk is owned by root."* There it is in black and white.

Now try to save a file as the normal user (you're logged in as `ec2-user`, not root):

```bash
touch /data/test.txt
```

**What it means:** `touch` creates an empty file. **Expected result:**

```
touch: cannot touch '/data/test.txt': Permission denied
```

> 🔗 **You read this:** this is **Story 1**: Linux saying **"Permission denied."** A non-root user can't write to a disk owned by root. In a pod, that's what makes an app crash.

### A.10 Fix it by hand: the "team" method (what fsGroup does)

Now we'll do **manually** exactly what `fsGroup` will do automatically in Part C.

**Create an `appuser` and confirm it's locked out:**

```bash
sudo useradd appuser
sudo -u appuser touch /data/app.txt
```

**What it means:**
- `sudo useradd appuser`: create a new, ordinary user called `appuser`. (Creating users needs root, hence `sudo`.)
- `sudo -u appuser touch ...`: "run this command **as appuser**." Expected: **Permission denied**. Appuser has no access, just like in a pod.

**Create a team, put the disk on it, and give appuser a badge:**

```bash
sudo groupadd -g 2000 team2000
sudo chgrp team2000 /data
sudo chmod 775 /data
sudo usermod -aG team2000 appuser
```

**What it means, line by line:**
- `groupadd -g 2000 team2000`: create a **group** (team) called `team2000` with the number **2000**. (Remember: to the computer, groups are really numbers.)
- `chgrp team2000 /data`: **ch**ange the **gr**ou**p** of `/data` to `team2000`. This puts **the disk on the team**. The owner is still root!
- `chmod 775 /data`: **ch**ange the **mod**e (permissions). Each digit is one of the three "kinds of people":
  - `7` = owner (root): read + write + enter
  - `7` = group (team2000): read + write + enter ← **this gives the team write access**
  - `5` = everyone else: read + enter only
- `usermod -aG team2000 appuser`: **mod**ify the **user** appuser, **a**dding them to the **G**roup team2000. This gives **appuser the badge**. (`-a` means "add, don't replace," which is important.)

**Try again:**

```bash
sudo -u appuser touch /data/app.txt
ls -l /data
id appuser
```

**What it means and what to expect:**
- `touch` now **works**. No error.
- `ls -l /data` shows `app.txt` owned by `appuser`.
- `id appuser` shows appuser's **id**entity: something like `uid=1001(appuser) gid=1001(appuser) groups=1001(appuser),2000(team2000)`. That last part is the **team badge**.

> 🔗 **You read this:** *"fsGroup is a setting that puts the EBS disk and appuser on the same team, so appuser can use the disk."* You just did it by hand in four commands. In Part C, Kubernetes does it with **one line**.
>
> Also notice: appuser is **still appuser**. It didn't become root. It just gained a badge.

### A.11 (Optional) Make the mount survive a reboot

`mount` only lasts until the server restarts. To make it permanent, you add the disk to a file called **`/etc/fstab`** (the **f**ile**s**ystem **tab**le: the list of disks Linux mounts at startup).

```bash
sudo blkid /dev/nvme1n1
```

**What it means:** show the disk's **UUID**, a unique ID number that never changes (unlike the name `nvme1n1`, which can). Copy the long UUID value, then:

```bash
echo "UUID=PASTE-YOUR-UUID-HERE /data ext4 defaults,nofail 0 2" | sudo tee -a /etc/fstab
sudo umount /data
sudo mount -a
df -h /data
```

**What it means:**
- The `echo` line is the new entry: *which disk* (UUID), *where* (`/data`), *what format* (`ext4`), *options* (`defaults,nofail`; `nofail` means "if the disk is missing, still start the server instead of getting stuck"), and two numbers for backup and checking (`0 2` is standard).
- `| sudo tee -a /etc/fstab`: append that line to the file, as root.
- `sudo umount /data`: **unmount**, i.e. unplug it from the doorway. (Yes, it's spelled `umount`, without an "n".)
- `sudo mount -a`: "mount **a**ll disks listed in fstab." If `/data` comes back in `df -h`, your entry is correct.

### A.12 Clean up Part A

**On the server:**

```bash
sudo umount /data
```

**Back in CloudShell:**

```bash
aws ec2 detach-volume --volume-id $VOLUME_ID
aws ec2 wait volume-available --volume-ids $VOLUME_ID
aws ec2 delete-volume --volume-id $VOLUME_ID
aws ec2 terminate-instances --instance-ids $INSTANCE_ID
```

**What it means:** unplug the disk from the server, wait until it's unplugged, delete the disk, then delete (terminate) the server.

---

## Part B: Create the EKS cluster and connect it to EBS

### B.1 Create the cluster

```bash
eksctl create cluster \
  --name $CLUSTER \
  --region $REGION \
  --nodes 2 \
  --node-type t3.medium \
  --with-oidc
```

**What it means:**
- `eksctl create cluster`: build a new Kubernetes cluster on AWS. (In our analogy: **construct the office building**.)
- `--name $CLUSTER`: call it `shop-lab`.
- `--nodes 2`: give it **2 worker servers** (EC2 instances) where pods will run.
- `--node-type t3.medium`: the size of each server.
- `--with-oidc`: switches on the **bridge between Kubernetes badges and AWS key cards**. Without this, IRSA (Part D) can't work. (OIDC is the technical standard that lets AWS trust identities issued by your cluster.)

This takes **15–20 minutes**. eksctl also connects `kubectl` to the new cluster automatically.

> ⚠️ **Watch out:** if CloudShell disconnects while waiting, **don't panic**. The building work keeps going inside AWS. Reconnect, run `source ~/lab-vars.sh`, then check with `eksctl get cluster --region $REGION`. When it's ready, reconnect kubectl with `aws eks update-kubeconfig --name $CLUSTER --region $REGION`.

**Check that it worked:**

```bash
kubectl get nodes
```

**What it means:** "control room, list the worker servers." You should see 2 nodes with status `Ready`.

### B.2 Install the EBS driver (Kubernetes's "disk helper")

Kubernetes doesn't know how to create or plug in AWS disks by itself. It needs a helper called the **EBS CSI driver**. (CSI = Container Storage Interface, the standard plug-in system for storage.) This helper does everything you did by hand in Part A: **create the disk, attach it, format it, mount it.**

The helper runs in pods, and it needs AWS permission to create disks, so it needs its own AWS key card. That's exactly the **service account to IAM role** link you'll study in Part D:

```bash
eksctl create iamserviceaccount \
  --name ebs-csi-controller-sa \
  --namespace kube-system \
  --cluster $CLUSTER \
  --region $REGION \
  --role-name ${CLUSTER}-ebs-csi-role \
  --role-only \
  --attach-policy-arn arn:aws:iam::aws:policy/service-role/AmazonEBSCSIDriverPolicy \
  --approve
```

**What it means:**
- `create iamserviceaccount`: create an **IAM role** that's linked to a Kubernetes **service account**.
- `--name ebs-csi-controller-sa`: the service account (building badge) the disk helper will use.
- `--namespace kube-system`: the floor where Kubernetes's own system helpers live.
- `--role-name ...`: the name of the AWS key card (IAM role).
- `--role-only`: just create the role; the add-on in the next step creates the service account itself.
- `--attach-policy-arn ...`: attach an AWS-provided policy that lists the doors this card opens: create, attach and delete EBS disks. (An **ARN** is AWS's full address for something.)
- `--approve`: "yes, really do it."

Now install the helper itself:

```bash
eksctl create addon \
  --name aws-ebs-csi-driver \
  --cluster $CLUSTER \
  --region $REGION \
  --service-account-role-arn arn:aws:iam::${ACCOUNT_ID}:role/${CLUSTER}-ebs-csi-role \
  --force
```

**What it means:** install the EBS driver **add-on** (an extra feature AWS manages for you), and give it the key card we just made.

**Check it's running:**

```bash
kubectl get pods -n kube-system | grep ebs
```

**What it means:** list pods on the `kube-system` floor (`-n` = namespace), and `grep ebs` shows only the lines containing "ebs." You should see several `ebs-csi-...` pods with status `Running`.

> 🔗 **You read this:** the disk helper is itself a pod that needs to call AWS, so it uses the same **badge → key card** link as the shop app in Story 2. You'll build one yourself in Part D.

### B.3 Describe the disk you want (StorageClass + PVC)

In Kubernetes you don't create disks directly. You fill in a **request slip**, and the EBS helper does the work. Two pieces:

- **StorageClass** = the **catalogue page**: "what kind of disk do we make here?"
- **PersistentVolumeClaim (PVC)** = the **order form**: "I need one 1 GB disk from that catalogue."

```bash
cat <<EOF > storage.yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: ebs-gp3
provisioner: ebs.csi.aws.com
volumeBindingMode: WaitForFirstConsumer
parameters:
  type: gp3
  csi.storage.k8s.io/fstype: ext4
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: shop-data
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: ebs-gp3
  resources:
    requests:
      storage: 1Gi
EOF

kubectl apply -f storage.yaml
```

**What the file means:**

*StorageClass (the catalogue page):*
- `name: ebs-gp3`: the catalogue entry's name.
- `provisioner: ebs.csi.aws.com`: "the **EBS helper** makes these disks."
- `volumeBindingMode: WaitForFirstConsumer`: "**don't create the disk until a pod actually needs it.**" That way the disk is created in the **same Availability Zone as the pod**, the same rule you met in step A.1.
- `type: gp3`: the disk type, same as in Part A.
- `csi.storage.k8s.io/fstype: ext4`: "**format it as ext4**", the same thing you did by hand with `mkfs`.

*`---`* separates two items in one file.

*PersistentVolumeClaim (the order form):*
- `name: shop-data`: the order's name. Our pods will refer to it.
- `accessModes: ReadWriteOnce`: "one server at a time can read and write it." (An EBS disk can only be plugged into one server at a time, like a USB drive.)
- `storage: 1Gi`: 1 GB, please.

**What the command means:** `kubectl apply -f storage.yaml` = "control room, here's a file; make it so." (`-f` = from this file.)

**Check:**

```bash
kubectl get pvc
```

**Expected:** STATUS **`Pending`**.

> ⚠️ **Watch out:** `Pending` is **normal** here, not an error! Because of `WaitForFirstConsumer`, the disk won't be created until a pod asks for it. Beginners often panic at this step.

---

## Part C: fsGroup, break it then fix it (step 3)

### C.1 The broken pod: appuser with no team badge

This pod runs as **user 1000** (our `appuser`) and tries to save a file to the EBS disk.

```bash
cat <<EOF > pod-broken.yaml
apiVersion: v1
kind: Pod
metadata:
  name: disk-app
spec:
  securityContext:
    runAsUser: 1000
    runAsGroup: 1000
  containers:
    - name: app
      image: busybox:1.36
      command: ["sh", "-c", "id && ls -ld /data && echo 'hello from appuser' >> /data/hello.txt && echo SAVED && sleep 3600"]
      volumeMounts:
        - name: db-disk
          mountPath: /data
  volumes:
    - name: db-disk
      persistentVolumeClaim:
        claimName: shop-data
EOF

kubectl apply -f pod-broken.yaml
```

**What the file means:**
- `kind: Pod`: we're creating one pod.
- `securityContext:`: security rules **for the whole pod**.
  - `runAsUser: 1000`: run the app as user number 1000, our **appuser**. (In real projects the Dockerfile's `USER appuser` line usually does this. Here we use the Kubernetes setting as a shortcut.)
  - `runAsGroup: 1000`: appuser's own main group.
  - **Notice: there's no `fsGroup` line.** That's the bug.
- `image: busybox:1.36`: a tiny Linux image with basic commands. Perfect for testing.
- `command: [...]`: what the app does when it starts, in order (`&&` means "and then, if that worked"):
  1. `id`: print who I am
  2. `ls -ld /data`: show who owns the disk
  3. `echo 'hello from appuser' >> /data/hello.txt`: **try to save a line** to the disk
  4. `echo SAVED`: announce success
  5. `sleep 3600`: stay alive for an hour, like a real app would keep running
- `volumeMounts:` / `mountPath: /data`: plug the disk in at the `/data` doorway, **inside this container**.
- `volumes:` / `claimName: shop-data`: which disk: the one from our order form.

> 🔗 **You read this:** *"The EBS disk is owned by root, the app runs as appuser, so the app isn't allowed in and keeps crashing."* Let's watch it happen.

### C.2 Watch it crash

```bash
kubectl get pods -w
```

**What it means:** list pods, and `-w` = **w**atch, i.e. keep updating live. You'll see the status move through:

```
disk-app   0/1   ContainerCreating   0
disk-app   0/1   Error               0
disk-app   0/1   CrashLoopBackOff    1
disk-app   0/1   Error               2
disk-app   0/1   CrashLoopBackOff    2
```

Press **Ctrl + C** to stop watching.

> 🔗 **You read this:** *"Kubernetes restarts it again, but waits a bit longer each time... That growing wait is the 'BackOff' in CrashLoopBackOff."* Watch the **RESTARTS** number climb.

Meanwhile, behind the scenes, the EBS helper **created a real disk, attached it, formatted it as ext4 and mounted it**: all of Part A, automatically. Check that the order form is now filled:

```bash
kubectl get pvc
kubectl get pv
```

**What it means:** the PVC status is now **`Bound`** (the order was fulfilled). `pv` = **P**ersistent **V**olume, the actual disk Kubernetes created to fulfil the order.

### C.3 Read the logs to find out why

```bash
kubectl logs disk-app --previous
```

**What it means:** show what the app printed. `--previous` = from the **last copy that crashed**, because the current copy may have only just restarted. Expected:

```
uid=1000 gid=1000 groups=1000
drwxr-xr-x    3 root     root          4096 Dec  8 10:30 /data
sh: can't create /data/hello.txt: Permission denied
```

Read it like a detective:
1. **Who am I?** user 1000, group 1000. **No team 2000 badge.**
2. **Who owns the disk?** `root root`, and only the owner can write (`rwx r-x r-x`).
3. **Result:** **Permission denied**: Story 1's error word. It's Linux saying no.

Also look at the Kubernetes side:

```bash
kubectl describe pod disk-app
```

**What it means:** show the pod's full details. Scroll to **Events** at the bottom and look for `Back-off restarting failed container`. That's Kubernetes saying "it keeps stopping, so I'm waiting longer between restarts." Remember: **Kubernetes doesn't know why**; only the logs tell you.

### C.4 The fix: add fsGroup

Pod security settings can't be changed while a pod exists, so we **delete** the broken pod and create a fixed one.

```bash
kubectl delete pod disk-app
```

**What it means:** remove the broken pod. **The disk and its order form stay**, because they're separate objects.

```bash
cat <<EOF > pod-fixed.yaml
apiVersion: v1
kind: Pod
metadata:
  name: disk-app
spec:
  securityContext:
    runAsUser: 1000
    runAsGroup: 1000
    fsGroup: 2000
  containers:
    - name: app
      image: busybox:1.36
      command: ["sh", "-c", "id && ls -ld /data && echo 'hello from appuser' >> /data/hello.txt && echo SAVED && sleep 3600"]
      volumeMounts:
        - name: db-disk
          mountPath: /data
  volumes:
    - name: db-disk
      persistentVolumeClaim:
        claimName: shop-data
EOF

kubectl apply -f pod-fixed.yaml
```

**The only change:** one new line, `fsGroup: 2000`.

> 🔗 **You read this:** *"fsGroup sits at the pod level, directly under the pod's spec, not inside the containers section."* Look where it is: under `spec:` → `securityContext:`, next to `runAsUser`.

### C.5 Prove it worked

```bash
kubectl get pods
kubectl logs disk-app
```

**Expected:** status **`Running`** with 0 restarts, and logs like:

```
uid=1000 gid=1000 groups=1000,2000
drwxrwsr-x    3 root     2000          4096 Dec  8 10:35 /data
SAVED
```

Read it like a detective again:
1. **Who am I?** Still **user 1000**. Appuser didn't change, but now it has `groups=1000,2000`. **That 2000 is the team badge** fsGroup gave it.
2. **Who owns the disk?** The owner is **still root**, but the group is now **2000**, and the group can write (`rwx` in the middle).
3. **Result:** `SAVED`. 🎉

> 🔗 **You read this:** *"After fsGroup is applied, the app is still appuser with the same limited access. It has just joined a team."* Line 1 proves it: the user is still 1000, with an extra badge.

**What's that `s` in `rwxrwsr-x`?** It's a special switch fsGroup turns on for the folder (called "setgid"). It means **every new file created inside automatically joins team 2000**, so the whole team can always use them.

Look at the saved file:

```bash
kubectl exec disk-app -- ls -l /data
kubectl exec disk-app -- cat /data/hello.txt
```

**What it means:**
- `kubectl exec disk-app -- ...`: "run this command **inside** the disk-app pod." Everything after `--` is the command to run.
- `ls -l /data`: `hello.txt` is owned by user `1000`, group `2000`.
- `cat /data/hello.txt`: show the file's contents.

### C.6 Prove the data survives the pod

```bash
kubectl delete pod disk-app
kubectl apply -f pod-fixed.yaml
kubectl wait --for=condition=Ready pod/disk-app --timeout=120s
kubectl exec disk-app -- cat /data/hello.txt
```

**What it means:** delete the pod completely, create a brand-new one, wait until it's ready, then read the file. You'll see **two lines** of `hello from appuser`: one from the old pod and one from the new pod.

> 🔗 **You read this:** *"Anything the app saves inside the regular container folders gets wiped out when the pod restarts... A volume is separate storage that survives restarts."* The pod was destroyed, but the disk kept the data.

---

## Part D: The pod, S3 and IAM, break it then fix it (step 4)

**Goal:** a pod reads `config.json` from S3. You'll see the whole chain: **pod → service account → IAM role → policy → S3 API call**.

> 🔗 **You read this:** *"S3 is a file warehouse outside your EKS cluster. Your pod reaches it over the network, using an AWS key card (an IAM role) linked to the pod's service account."*

### D.1 Create the S3 bucket and upload config.json

```bash
aws s3 mb s3://$BUCKET --region $REGION
```

**What it means:** **m**ake a **b**ucket (a named storage room in the S3 warehouse), called `shop-files-<your account number>`.

```bash
cat <<EOF > config.json
{
  "shopName": "Bright Shoes",
  "currency": "USD",
  "holidaySale": true
}
EOF

aws s3 cp config.json s3://$BUCKET/config.json
aws s3 ls s3://$BUCKET/
```

**What it means:**
- The `cat <<EOF` block creates our settings file, `config.json`.
- `aws s3 cp`: **c**o**p**y the file from CloudShell into the bucket.
- `aws s3 ls`: **l**i**s**t what's in the bucket. You should see `config.json`.

> 🔗 **You read this:** *"config.json is a settings file, written in the JSON text format."* And notice: it's **outside** the cluster, in its own AWS service.

### D.2 Create a key card that's missing a permission (on purpose)

We'll create a policy that allows **listing** the bucket's contents, but **not reading** files. This is a realistic mistake.

```bash
cat <<EOF > policy-list-only.json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::$BUCKET"
    }
  ]
}
EOF

aws iam create-policy \
  --policy-name shop-app-list-only \
  --policy-document file://policy-list-only.json
```

**What the policy means:**
- `"Version": "2012-10-17"`: the policy-language version. It's always this date; it's **not** today's date.
- `"Effect": "Allow"`: this rule **allows** something.
- `"Action": "s3:ListBucket"`: **which API call**: listing the files in a bucket. (`service:Action`)
- `"Resource": "arn:aws:s3:::<bucket>"`: **which thing**: our bucket.
- In plain words: *"You may see the list of files in shop-files. Nothing else."*

**What the command means:** `aws iam create-policy` = "AWS security office, please write this list of allowed doors and save it under the name `shop-app-list-only`." (`file://` = "read it from this file.")

### D.3 Create the service account linked to an IAM role (IRSA)

```bash
eksctl create iamserviceaccount \
  --cluster $CLUSTER \
  --region $REGION \
  --namespace default \
  --name shop-app-sa \
  --role-name shop-app-role \
  --attach-policy-arn arn:aws:iam::${ACCOUNT_ID}:policy/shop-app-list-only \
  --approve
```

**What it means:** in one command, eksctl:
1. creates an **IAM role** (the AWS key card) called `shop-app-role`
2. attaches our **list-only policy** to it (the doors the card opens)
3. creates a **Kubernetes service account** (the building badge) called `shop-app-sa` on the `default` floor
4. **links the two**: "anyone wearing badge `shop-app-sa` can use key card `shop-app-role`"

**See the link with your own eyes:**

```bash
kubectl describe serviceaccount shop-app-sa
```

**What it means:** show the badge's details. Look at **Annotations**:

```
Annotations:  eks.amazonaws.com/role-arn: arn:aws:iam::123456789012:role/shop-app-role
```

> 🔗 **You read this:** *"Pod → runs under a service account → which is linked to an IAM role → which has a policy."* That annotation **is the bridge**, the note pinned to the badge saying which AWS key card goes with it.

### D.4 The pod that makes the API calls

```bash
cat <<EOF > s3-app.yaml
apiVersion: v1
kind: Pod
metadata:
  name: s3-app
spec:
  serviceAccountName: shop-app-sa
  containers:
    - name: app
      image: amazon/aws-cli:latest
      env:
        - name: AWS_DEFAULT_REGION
          value: $REGION
      command: ["sh", "-c"]
      args:
        - |
          echo "== 1. Who am I? ==" &&
          aws sts get-caller-identity &&
          echo "== 2. List the bucket (s3:ListBucket) ==" &&
          aws s3api list-objects-v2 --bucket $BUCKET --query "Contents[].Key" &&
          echo "== 3. Read config.json (s3:GetObject) ==" &&
          aws s3api get-object --bucket $BUCKET --key config.json /tmp/config.json &&
          cat /tmp/config.json &&
          echo "== App started OK ==" &&
          sleep 3600
EOF

kubectl apply -f s3-app.yaml
```

**What the file means:**
- `serviceAccountName: shop-app-sa`: **wear this badge**. This one line is what gives the pod its AWS key card.
- `image: amazon/aws-cli:latest`: an image with the AWS command line inside, which plays the part of our "app."
- `env:` `AWS_DEFAULT_REGION`: tell the AWS tools which region we're in.
- The commands, in order:
  1. `aws sts get-caller-identity`: an API call asking AWS **"Which key card am I using?"**
  2. `aws s3api list-objects-v2 ...`: the **ListBucket** API call: "show me the files." ✅ Allowed by our policy.
  3. `aws s3api get-object ... config.json`: the **GetObject** API call: "give me config.json." ❌ **Not** allowed.
  4. `cat /tmp/config.json`: print the settings.
  5. `sleep 3600`: stay running, like a real app.

> 🔗 **You read this:** *"Yes, the pod reaching S3 is an API call... `s3:GetObject` is the name of the call."* We use `aws s3api` here because it makes each API call **directly by its official name**, so you can see exactly which call succeeds and which is refused.

> 🔗 **You read this:** *"If the app needs the file to start (like a settings file)... it crashes."* Our app reads config.json **at startup**, so expect **Case A: CrashLoopBackOff**.

### D.5 Watch it fail

```bash
kubectl get pods -w
```

You'll see `Error` → `CrashLoopBackOff`, with the restart count climbing. Press **Ctrl + C**.

```bash
kubectl logs s3-app --previous
```

**Expected output (shortened):**

```
== 1. Who am I? ==
{
    "Arn": "arn:aws:sts::123456789012:assumed-role/shop-app-role/botocore-session-1733650000"
}
== 2. List the bucket (s3:ListBucket) ==
[
    "config.json"
]
== 3. Read config.json (s3:GetObject) ==
An error occurred (AccessDenied) when calling the GetObject operation:
User: arn:aws:sts::123456789012:assumed-role/shop-app-role/botocore-session-1733650000
is not authorized to perform: s3:GetObject on resource: "arn:aws:s3:::shop-files-123456789012/config.json"
because no identity-based policy allows the s3:GetObject action
```

**Read it like a detective:**
1. **Step 1:** the pod is wearing `assumed-role/shop-app-role`. ✅ The badge → key card bridge **works**.
2. **Step 2:** listing **worked**. ✅ The card opens that door.
3. **Step 3:** reading config.json was **refused**. ❌

| Part of the error | Meaning |
|---|---|
| `AccessDenied` | **The key word**: it's **AWS IAM** saying no. Not Linux, not Kubernetes. |
| `calling the GetObject operation` | **Which API call** was refused |
| `assumed-role/shop-app-role` | **Who** asked: the key card the pod is wearing |
| `is not authorized to perform: s3:GetObject` | **What** it tried to do |
| `arn:aws:s3:::shop-files-.../config.json` | **Where**: the exact file |
| `no identity-based policy allows...` | **Why**: the role's policy doesn't include this action |

> 🔗 **You read this:** *"This one error tells you who, what, and where. That's everything you need to fix it."*

> ⚠️ **Watch out:** this pod's problem is **not** fsGroup, and it's **not** RBAC. The error word `AccessDenied` sends you to **AWS IAM**. Changing Kubernetes settings won't help.

### D.6 Investigate like your notes taught you

```bash
kubectl get pod s3-app -o yaml | grep serviceAccountName
kubectl describe serviceaccount shop-app-sa
kubectl describe pod s3-app | grep AWS_
aws iam list-attached-role-policies --role-name shop-app-role
```

**What it means, line by line:**
1. Show the pod's full settings (`-o yaml`) and keep only the line naming its badge. Expected: `serviceAccountName: shop-app-sa`.
2. Show the badge's linked key card (the `role-arn` annotation).
3. Show the hidden settings AWS **injected** into the pod because of the badge. You'll see `AWS_ROLE_ARN` (which key card to use) and `AWS_WEB_IDENTITY_TOKEN_FILE` (where the temporary pass is kept). This is the bridge doing its job.
4. Ask AWS which policies are attached to the key card. You'll see **only** `shop-app-list-only`, so the reading permission is missing. Mystery solved.

> 🔗 **You read this:** *"The pod gets temporary credentials that expire automatically, with no permanent password to steal."* That token file is the temporary pass.

### D.7 The fix: add exactly the missing permission

```bash
cat <<EOF > policy-read-config.json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::$BUCKET/*"
    }
  ]
}
EOF

aws iam create-policy \
  --policy-name shop-app-read-config \
  --policy-document file://policy-read-config.json

aws iam attach-role-policy \
  --role-name shop-app-role \
  --policy-arn arn:aws:iam::${ACCOUNT_ID}:policy/shop-app-read-config
```

**What it means:**
- The new policy: *"You may **read files** (`s3:GetObject`) inside shop-files."*
  - Notice the `/*` at the end of the Resource. **Files** live *inside* the bucket, so the address is `bucket/*` ("everything in the bucket"). **Listing** used the bucket itself, with no `/*`. Mixing these up is a very common real-world mistake.
- `aws iam create-policy`: save the new policy.
- `aws iam attach-role-policy`: **reprogram the key card** by attaching the new policy to `shop-app-role`.

> 🔗 **You read this:** *"Security reprograms the employee's key card to open that one storage room, and nothing else."* We didn't use `s3:*` or admin access. That would be the **wrong fix**.

### D.8 Watch it heal

The pod is still in its crash loop, retrying on its own. Within a minute or two, its next attempt should succeed. To speed things up, restart it yourself:

```bash
kubectl delete pod s3-app
kubectl apply -f s3-app.yaml
kubectl wait --for=condition=Ready pod/s3-app --timeout=120s
kubectl logs s3-app
```

**Expected:** status `Running`, and the logs end with:

```
== 3. Read config.json (s3:GetObject) ==
{
  "shopName": "Bright Shoes",
  "currency": "USD",
  "holidaySale": true
}
== App started OK ==
```

🎉 **Notice what you did NOT change:** not the pod, not the service account, not any Kubernetes setting. **The whole fix happened in AWS IAM.** That's why reading the error word matters so much.

> ⚠️ **Watch out:** IAM changes can take a few seconds to spread across AWS. If you still see AccessDenied right after attaching the policy, wait a minute and try again.

---

## Cleanup (do not skip!)

Run these **in order** in CloudShell. The order matters: some things must be removed before others.

```bash
source ~/lab-vars.sh

# 1. Delete the pods
kubectl delete pod disk-app s3-app

# 2. Delete the disk order form. This also deletes the real EBS disk.
kubectl delete -f storage.yaml

# 3. Unplug our manually added policy from the key card
aws iam detach-role-policy \
  --role-name shop-app-role \
  --policy-arn arn:aws:iam::${ACCOUNT_ID}:policy/shop-app-read-config

# 4. Delete the service account and its IAM role
eksctl delete iamserviceaccount \
  --cluster $CLUSTER --region $REGION \
  --namespace default --name shop-app-sa

# 5. Delete our two policies
aws iam delete-policy --policy-arn arn:aws:iam::${ACCOUNT_ID}:policy/shop-app-read-config
aws iam delete-policy --policy-arn arn:aws:iam::${ACCOUNT_ID}:policy/shop-app-list-only

# 6. Empty and delete the S3 bucket
aws s3 rb s3://$BUCKET --force

# 7. Delete the whole cluster (takes about 10–15 minutes)
eksctl delete cluster --name $CLUSTER --region $REGION
```

**What it means:**
- Lines starting with `#` are **comments**: notes for humans. The terminal ignores them.
- **Step 2 before step 7:** deleting the PVC tells the EBS helper to delete the real disk. If you delete the cluster first, the disk could be left behind, still costing money.
- **Step 3 before step 4:** AWS won't delete a key card that still has a policy attached that eksctl didn't put there.
- `aws s3 rb --force`: **r**emove **b**ucket. `--force` empties it first.

**Final checks** (these should come back empty or say "not found"):

```bash
eksctl get cluster --region $REGION
aws ec2 describe-volumes --filters Name=status,Values=available --query "Volumes[].VolumeId" --region $REGION
aws ec2 describe-instances --filters Name=instance-state-name,Values=running --query "Reservations[].Instances[].InstanceId" --region $REGION
aws iam get-role --role-name ${CLUSTER}-ebs-csi-role
```

**What it means:** check that there are no clusters left, no unattached disks, no running servers and no leftover EBS-helper key card. If the last one still exists, delete it in the IAM console under **Roles**.

---

## Cheat sheet: which gatekeeper said no?

| Error word | Who refused | What it's about | Where to fix it | What you did in this lab |
|---|---|---|---|---|
| `Permission denied` | **Linux**, inside the pod | Files and folders (like an EBS disk) | Dockerfile (`USER`, `chown`) or pod `fsGroup` | Part A (by hand), Part C (fsGroup) |
| `AccessDenied` | **AWS IAM**, over the network | AWS API calls (like `s3:GetObject`) | Add a policy to the pod's IAM role | Part D |
| `Forbidden` | **Kubernetes API server** | Kubernetes objects (pods and so on) | Role + RoleBinding (RBAC) | Not in this lab: a good next project |

## Cheat sheet: commands you used

| Command | Plain English |
|---|---|
| `lsblk` | List the disks plugged into this computer |
| `sudo file -s /dev/X` | Is this disk blank (`data`) or formatted? |
| `sudo mkfs -t ext4 /dev/X` | Format the disk (erases it!) |
| `sudo mount /dev/X /data` | Connect the disk to the `/data` doorway |
| `df -h` | How much space do my disks have? |
| `ls -ld /folder` | Who owns this folder, and who can write to it? |
| `chgrp` / `chmod` / `usermod -aG` | Change a folder's team / change permissions / give a user a team badge |
| `kubectl apply -f file.yaml` | Control room: make what's in this file happen |
| `kubectl get pods -w` | Watch pod statuses live |
| `kubectl logs POD --previous` | What did the last crashed copy say? |
| `kubectl describe pod POD` | Full details and events for a pod |
| `kubectl exec POD -- CMD` | Run a command inside a pod |
| `kubectl get pvc` / `kubectl get pv` | Disk order forms / actual disks |
| `kubectl describe serviceaccount SA` | Which IAM role is this badge linked to? |
| `aws sts get-caller-identity` | Which AWS identity (key card) am I using? |
| `aws iam list-attached-role-policies` | Which policies (doors) does this key card have? |

---

## Troubleshooting

| What you see | What it usually means | What to do |
|---|---|---|
| `command not found: eksctl` | eksctl isn't installed, or this is a new CloudShell session | Redo step 0.2 |
| A command complains about an empty value | Your variables were forgotten | `source ~/lab-vars.sh` |
| PVC stays `Pending` **before** any pod uses it | Normal (`WaitForFirstConsumer`) | Create the pod |
| PVC stays `Pending` **after** creating the pod | The EBS helper isn't working | Check step B.2: `kubectl get pods -n kube-system \| grep ebs` |
| Pod stuck in `ContainerCreating` | The disk is still being created and attached | Wait a minute; check `kubectl describe pod` → Events |
| `Permission denied` in Part C even with fsGroup | fsGroup is in the wrong place | It must be under `spec:` → `securityContext:`, **not** under `containers:` |
| Still `AccessDenied` right after the fix | IAM changes take a moment to spread | Wait 1–2 minutes, then restart the pod |
| `AccessDenied` mentioning a role **other than** `shop-app-role` | The pod isn't wearing the badge | Check `serviceAccountName: shop-app-sa` in the pod file |

---

## What you practised ✅

- [ ] **Formatted** a blank EBS disk with `mkfs`, after checking it was blank
- [ ] **Mounted** it to a folder, and optionally made the mount permanent with `/etc/fstab`
- [ ] Saw a disk **owned by root** block a normal user: **Permission denied**
- [ ] Built a **team by hand** (`chgrp`, `chmod`, `usermod`), exactly what fsGroup automates
- [ ] Watched Kubernetes **format and mount a disk automatically** through the EBS helper
- [ ] Broke a pod (**CrashLoopBackOff**) and fixed it with a single **`fsGroup`** line
- [ ] Proved data on a volume **survives** the pod being deleted
- [ ] Linked a **service account** (badge) to an **IAM role** (key card) and saw the link
- [ ] Watched an **S3 API call** succeed (`ListBucket`) and another fail (`GetObject` → **AccessDenied**)
- [ ] Read an AWS error for **who, what and where**, and fixed it with **least privilege**
- [ ] **Cleaned up** everything, so there are no surprise bills

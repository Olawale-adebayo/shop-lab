# From "Permission denied" to "AccessDenied": What I Learned Breaking Kubernetes on AWS on Purpose

*A non-IT person's hands-on journey through disks, permissions and cloud access on Amazon EKS*

---

I don't come from an IT background. A few weeks ago, words like *pod*, *root*, *mount* and *IAM role* meant nothing to me. So I decided to learn the way that sticks best for me: **build something, break it on purpose, read the error, and fix it.**

This article walks through that project. If you're also learning cloud and Kubernetes from scratch, I hope my mistakes and "aha" moments save you some time.

The full step-by-step lab guide, with every command explained, is in my GitHub repository (link at the end).

---

## The questions that started it all

It began with one confusing thing: **why are there folders inside a Kubernetes pod, and why are there two users, `root` and `appuser`?**

Here's how I finally understood it.

**A pod is a tiny computer for one app.** Like any computer, it needs folders to keep its programs, settings and temporary files. Those folders come from Linux, which is why every container has the same layout: `/bin`, `/etc`, `/tmp`, `/app` and so on.

**`root` is the master key. `appuser` is a tenant's key.** Root can open every door and change anything. Appuser can only open its own rooms. Apps should run as appuser, because if the app ever gets hacked, the attacker only gets a tenant's key, not the whole building. This idea is called **least privilege**: give everything only the access it actually needs.

Root still has a job, but **at build time**. When a developer builds a container image from a Dockerfile, the steps run as root: install tools, create the appuser account, hand it the app's files, then switch to `USER appuser`. By the time the pod runs, root's work is done.

That foundation made everything else click.

---

## Three gatekeepers, three error words

The most useful thing I learned is that when something is refused in Kubernetes on AWS, **one of three different gatekeepers said no**, and the error word tells you which one:

- **`Permission denied`** means **Linux**, inside the pod, refused access to a file or folder.
- **`AccessDenied`** means **AWS IAM** refused an API call to an AWS service, such as reading from S3.
- **`Forbidden`** means **Kubernetes RBAC** refused a request to view or change Kubernetes itself.

Once you know which gatekeeper said no, you know where to go to fix it. My project focused on the first two.

---

## The project

I set myself four goals:

1. **Format** an EBS disk (an AWS cloud hard drive)
2. **Mount** it, meaning connect it to a folder so it can be used
3. Use **`fsGroup`** so a pod running as appuser can use a disk owned by root
4. Make a pod call **S3**, and understand how the **service account**, the **IAM role** and **IAM permissions** work together

I ran everything from VS Code on my Linux laptop, using the AWS CLI, `kubectl` and `eksctl`.

---

## Part 1: Formatting and mounting a disk by hand

Before letting Kubernetes do it automatically, I wanted to do it myself on a plain EC2 server. I created a blank 1 GB EBS disk, attached it to the server, and then... couldn't connect to the server.

### Real-world problem #1: "Not connected"

The AWS console's Connect page showed **"Not connected"** in red. It turned out I was on the **Session Manager** option, which needs extra setup. Lesson: read which option you've actually selected.

### Real-world problem #2: a "blackhole route"

When I switched to **EC2 Instance Connect**, AWS showed me two deeper problems:

- My server had **no public IP address**, so there was no "street address" for my browser to reach it.
- The network's route table had a **blackhole route**: the road sign to the internet pointed to an internet gateway that **no longer existed**.

The analogy that helped me: it's like a sign reading "Bridge to the city →" when the bridge has been demolished.

Instead of rebuilding the network, I created an **EC2 Instance Connect Endpoint**, a private side door into the network from inside AWS that needs no public IP and no internet gateway:

```bash
aws ec2 create-instance-connect-endpoint \
  --subnet-id <my-subnet-id> \
  --security-group-ids <my-security-group-id>

aws ec2-instance-connect ssh --instance-id <my-instance-id> --connection-type eice
```

It took a few minutes to build, and then I was in.

### Real-world problem #3: I ran the disk commands on my own laptop

This is the one I'll never forget. I ran `lsblk` to find my new disk, and saw a **931.5 GB drive** and dozens of snap packages. That wasn't the AWS server. **It was my own laptop.**

The clue was the terminal prompt:

- `waleofficial@localhost:~$` meant **my laptop**
- `[ec2-user@ip-172-31-7-12 ~]$` meant **the AWS server**

The command I'd run only *reads*, so no harm was done. But the next step was `mkfs`, which **erases a disk**. Had I run that on my laptop, I could have wiped my own computer.

**My new golden rule: check the prompt before any disk command.**

### Formatting and mounting, for real this time

On the actual server, the new disk showed up as `nvme1n1`. First I checked that it was blank:

```bash
sudo file -s /dev/nvme1n1
# /dev/nvme1n1: data   ← "data" means blank
```

Then I formatted it, which draws the "shelves and labels" a disk needs before it can store files:

```bash
sudo mkfs -t ext4 /dev/nvme1n1
```

And mounted it, connecting the disk to a folder that acts as its doorway:

```bash
sudo mkdir /data
sudo mount /dev/nvme1n1 /data
```

### Seeing "Permission denied" with my own eyes

```bash
ls -ld /data
# drwxr-xr-x. 3 root root 4096 ... /data
```

The disk was **owned by root**, and only the owner could write to it. When I tried to create a file as a normal user:

```
touch: cannot touch '/data/test.txt': Permission denied
```

That's exactly what makes a pod crash when an app running as appuser tries to use a disk owned by root.

### Fixing it with a "team"

Linux permissions have three levels: the **owner**, the **group** (a team) and **everyone else**. So I created a team, put the disk on it, and gave appuser a team badge:

```bash
sudo useradd appuser
sudo groupadd -g 2000 team2000
sudo chgrp team2000 /data             # put the disk on the team
sudo chmod 775 /data                  # let the team write
sudo usermod -aG team2000 appuser     # give appuser the badge
```

Then:

```bash
sudo -u appuser touch /data/app.txt   # works!
id appuser
# uid=1001(appuser) gid=1001(appuser) groups=1001(appuser),2000(team2000)
```

Appuser is **still appuser**. It didn't become root. It just joined a team that's allowed onto the disk.

**That's exactly what `fsGroup` does in Kubernetes**, automatically, with one line.

---

## Part 2: Building the EKS cluster

Next, I created a Kubernetes cluster on AWS:

```bash
eksctl create cluster --name shop-lab --region us-east-1 \
  --nodes 2 --node-type t3.medium --with-oidc
```

It took about 20 minutes. Reading the output taught me a lot: eksctl built a **brand-new network** with public and private subnets across two data-centre areas, two worker servers, and something called an **IAM OIDC provider**.

That last one matters. It's the **bridge that lets Kubernetes identities borrow AWS permissions**, and it comes back in Part 4.

I also installed the **EBS CSI driver**, the helper that lets Kubernetes create, attach, format and mount EBS disks, which is everything I'd just done by hand.

---

## Part 3: fsGroup in a pod (break it, then fix it)

I ran a pod as user 1000 (appuser), with an EBS disk mounted at `/data`, and **without** `fsGroup`. The app tried to write a file at startup.

The result was a **CrashLoopBackOff**: the app crashed, Kubernetes restarted it, it crashed again, and Kubernetes waited a little longer between each restart. The logs showed the cause:

```
uid=1000 gid=1000 groups=1000
drwxr-xr-x  3 root  root  4096 ... /data
sh: can't create /data/hello.txt: Permission denied
```

Same problem as Part 1: the disk is owned by root, and the app runs as appuser.

**You can't fix this in the Dockerfile**, because the disk only gets attached when the pod starts. Instead, the fix goes in the pod's settings, at the **pod level**:

```yaml
spec:
  securityContext:
    runAsUser: 1000
    runAsGroup: 1000
    fsGroup: 2000      # ← the fix
```

After recreating the pod:

```
uid=1000 gid=1000 groups=1000,2000
drwxrwsr-x  3 root  2000  4096 ... /data
SAVED
```

Still user 1000, now with a **team 2000 badge**. The disk is still owned by root, but its group is now 2000, and the group can write. One line did everything I'd done by hand with four commands.

I also deleted the pod and created a new one, and my file was **still there**. That's the whole point of a volume: the data lives on the disk, not inside the pod.

---

## Part 4: The pod, S3 and IAM

This part answered a question that had confused me: **how does a pod get permission to use S3?**

The key realisation is that **S3 is not inside the cluster.** It's a separate AWS service, like a warehouse across town. The pod reaches it with an **API call** over the network, and **AWS IAM** decides whether that call is allowed.

But the pod lives in Kubernetes, and AWS doesn't recognise Kubernetes identities. So there's a chain:

**Pod → service account (Kubernetes badge) → IAM role (AWS key card) → policy (which doors the card opens) → S3**

The link between the badge and the key card is called **IRSA** (IAM Roles for Service Accounts). It gives the pod **temporary** AWS credentials, so there's no permanent password stored anywhere.

### Breaking it on purpose

I created an IAM role whose policy allowed only **listing** the bucket (`s3:ListBucket`), not **reading** files. Then I ran a pod that, at startup, made three API calls:

1. `aws sts get-caller-identity`: "Which key card am I using?" → `assumed-role/shop-app-role` ✅
2. `aws s3api list-objects-v2`: list the bucket → worked ✅
3. `aws s3api get-object`: read `config.json` → **refused** ❌

```
An error occurred (AccessDenied) when calling the GetObject operation:
User: arn:aws:sts::<account>:assumed-role/shop-app-role/...
is not authorized to perform: s3:GetObject on resource: ".../config.json"
```

That one error message told me **who** asked (the role), **what** they tried (`s3:GetObject`) and **where** (the exact file).

Because the app needed its settings file to start, the pod went into **CrashLoopBackOff**. If it had only needed S3 for some requests, such as product images, the pod would have stayed "Running" while quietly failing customers. That's a sneakier version of the same problem, and a reminder that **"Running" doesn't mean "working."**

### The fix

I added exactly the missing permission to the role, and nothing more:

```json
{
  "Effect": "Allow",
  "Action": "s3:GetObject",
  "Resource": "arn:aws:s3:::<my-bucket>/*"
}
```

The pod started successfully and printed its settings.

What surprised me most: **I didn't change the pod or any Kubernetes setting.** The whole fix happened in AWS IAM. The error word `AccessDenied` had pointed me there from the start.

---

## What I'd tell another beginner

1. **Read the error word first.** `Permission denied`, `AccessDenied` and `Forbidden` come from three different gatekeepers, and each one sends you to a different place.
2. **"Running" doesn't mean "working."** Check the logs, not just the pod status.
3. **Check your terminal prompt** before any command that changes a disk. It tells you which computer you're on.
4. **Least privilege everywhere.** Apps run as appuser, not root. IAM roles get one permission, not `s3:*`. The easy "fix" of giving everything full access works, until it becomes a disaster.
5. **Break things on purpose.** Seeing a real error, reading it, and fixing it taught me more than any amount of reading.
6. **Always clean up.** EKS clusters, servers and disks cost money for every hour they exist.

---

## Resources

The full lab guide, written for complete beginners with every command explained line by line, is in my GitHub repository:

👉 **[GitHub: shop-lab](https://github.com/Olawale-adebayo/shop-lab)**

It includes:
- `README.md`: the complete hands-on lab (Parts A–D, plus cleanup)
- `SETUP-VSCODE-LINUX.md`: how to set up VS Code, the AWS CLI, kubectl and eksctl on Linux

Next on my list: **Kubernetes RBAC**, and the third error word, `Forbidden`.

*Thanks for reading! If you're learning cloud too, I'd love to hear what finally made it click for you.*

---

*Tags: Kubernetes, AWS, EKS, DevOps, Cloud Computing, Beginners*

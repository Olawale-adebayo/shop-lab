# Setup Guide: Running the Shop Lab from VS Code on Linux

This guide replaces **Part 0** of the main `README.md` (the CloudShell setup). Once you finish it, go back to the README and continue from **Part A**. Every lab command works the same way in the VS Code terminal.

Written for Ubuntu (and similar Linux systems, such as Debian or Linux Mint), for someone who is **not from an IT background**.

---

## What you'll set up

| Step | What | Why you need it |
|---|---|---|
| 1 | **VS Code** | Your editor for writing and viewing files, with a terminal built in |
| 2 | **Basic helper tools** (`curl`, `unzip`) | Used to download and unpack the other tools |
| 3 | **AWS CLI** (`aws`) | Lets you talk to AWS from the terminal |
| 4 | **kubectl** | The phone line to the Kubernetes control room |
| 5 | **eksctl** | Builds and manages EKS clusters easily |
| 6 | **A safe AWS login for the terminal** | So the `aws` command knows which account is yours |
| 7 | **VS Code extensions** | Helpful colours and warnings for YAML and Kubernetes files |
| 8 | **Your project folder and lab settings** | One tidy place for all your lab files |

> 🔗 **Why this is more work than CloudShell:** CloudShell came with the tools installed and was already signed in to AWS. On your own computer, **you** do both jobs. That's steps 3–6 here. It's a one-time setup.

---

## Step 1: Install VS Code

Open your computer's normal **Terminal** app (on Ubuntu, press **Ctrl + Alt + T**) and run:

```bash
sudo snap install code --classic
```

**What it means:**
- `sudo`: do this **as root** (the master key), because installing programs changes the system. It will ask for **your computer's password**. As you type, nothing appears on screen. That's normal; just type it and press Enter.
- `snap install code`: install VS Code (its package name is `code`) using **Snap**, Ubuntu's built-in app store.
- `--classic`: allow VS Code full access to your files, which an editor needs.

> ⚠️ **No Snap on your system?** Download the **.deb** file from the official VS Code website (code.visualstudio.com), then install it with `sudo apt install ./code_*.deb` from your Downloads folder.

**Open VS Code** from your applications menu, or type `code` in the terminal.

### Open the terminal inside VS Code

From now on, **do everything in VS Code's own terminal**:

- Menu: **Terminal → New Terminal**, or
- Shortcut: **Ctrl + `** (the backtick key, usually under Esc)

A terminal panel opens at the bottom of VS Code. It's the same as the Terminal app, just inside the editor.

---

## Step 2: Install the basic helper tools

```bash
sudo apt update
sudo apt install -y curl unzip
```

**What it means:**
- `apt`: Ubuntu's tool for installing software.
- `apt update`: refresh the list of available software. It's like checking the shop's catalogue is up to date before ordering.
- `apt install -y curl unzip`: install two small tools:
  - **`curl`** downloads files from the internet.
  - **`unzip`** unpacks `.zip` files.
  - `-y` means "yes, I'm sure", so it doesn't stop to ask.

### Check what kind of processor you have

The tools come in two versions, one for each kind of computer chip. Find out which one you need:

```bash
uname -m
```

**What it means:** "tell me my machine's processor type."
- `x86_64` = the common type (Intel or AMD). **Most laptops are this one.**
- `aarch64` = ARM chips (for example, some newer laptops and Raspberry Pi).

Now save the matching name the Kubernetes tools use:

```bash
if [ "$(uname -m)" = "aarch64" ]; then export ARCH=arm64; else export ARCH=amd64; fi
echo $ARCH
```

**What it means:** "if the processor is `aarch64`, set the variable `ARCH` to `arm64`; otherwise set it to `amd64`." The next steps use `$ARCH` to pick the right download automatically, so you don't have to edit anything. `echo $ARCH` prints the result so you can check it.

---

## Step 3: Install the AWS CLI

```bash
cd ~
curl "https://awscli.amazonaws.com/awscli-exe-linux-$(uname -m).zip" -o "awscliv2.zip"
unzip -q awscliv2.zip
sudo ./aws/install
rm -rf awscliv2.zip aws
aws --version
```

**What it means, line by line:**
- `cd ~`: **c**hange **d**irectory to your home folder, so the downloads land somewhere tidy.
- `curl "...$(uname -m).zip" -o "awscliv2.zip"`: download the official AWS CLI installer for your processor type, and save (`-o` = output) it as `awscliv2.zip`.
- `unzip -q awscliv2.zip`: unpack it (`-q` = quiet, without listing every file). This creates a folder called `aws`.
- `sudo ./aws/install`: run the installer. `./` means "the program in this folder." It needs `sudo` because it installs for the whole computer.
- `rm -rf awscliv2.zip aws`: **r**e**m**ove the installer files, since we don't need them anymore. (`-rf` = remove folders too, without asking.)
- `aws --version`: check that it worked. You should see something like `aws-cli/2.x.x ...`.

> ⚠️ **Watch out:** `rm -rf` deletes things permanently, with no recycle bin. Only ever use it on files you're sure about, like these installer leftovers.

---

## Step 4: Install kubectl

```bash
curl -LO "https://dl.k8s.io/release/$(curl -Ls https://dl.k8s.io/release/stable.txt)/bin/linux/$ARCH/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
rm kubectl
kubectl version --client
```

**What it means:**
- `curl -Ls https://dl.k8s.io/release/stable.txt`: ask the official Kubernetes website "what's the latest stable version number?"
- `curl -LO ".../$(...)/bin/linux/$ARCH/kubectl"`: download `kubectl` for that version and your processor. `-L` = follow redirects, `-O` = keep the original file name.
- `sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl`: copy it into the system's program folder (`/usr/local/bin`), where the terminal looks for commands.
  - `-o root -g root`: owned by root (user and group). This is Story 1's owner and group idea!
  - `-m 0755`: permissions. The owner can read, write and run it; everyone else can read and **run** it, but not change it. (It's the same idea as `chmod 775` in the README, but here only the owner may write.)
- `rm kubectl`: tidy up the downloaded copy.
- `kubectl version --client`: check it worked. `--client` means "only show my local tool's version" (there's no cluster to talk to yet).

---

## Step 5: Install eksctl

```bash
curl -sL "https://github.com/eksctl-io/eksctl/releases/latest/download/eksctl_Linux_$ARCH.tar.gz" | tar -xz -C /tmp
sudo install -m 0755 /tmp/eksctl /usr/local/bin/eksctl
rm /tmp/eksctl
eksctl version
```

**What it means:**
- `curl -sL "..."`: download the latest eksctl for Linux and your processor (`-s` = silent).
- `| tar -xz -C /tmp`: pass the download straight into `tar` to unpack it (`-x` = extract, `-z` = it's compressed) into `/tmp`, the system's scratch folder.
- `sudo install -m 0755 ...`: copy it into the program folder with "everyone can run it" permissions, just like kubectl.
- `rm /tmp/eksctl`: tidy up.
- `eksctl version`: check it worked.

✅ **All three tools are installed.** Quick check of all of them at once:

```bash
aws --version && kubectl version --client && eksctl version
```

---

## Step 6: Give the terminal a safe AWS login

The `aws` command needs to know **which AWS account is yours**, and it needs permission to act in it. In CloudShell this was automatic. Here, you'll create a dedicated **IAM user** for the lab and give the terminal its **access keys**.

### 6.1 Why not just use your main login?

When you sign in to AWS with the email address you created the account with, you're the **root user**: the master key for the **entire account**, including billing and closing the account.

> 🔗 **You read this:** least privilege, and *"the wrong fix: giving full admin access."* The same thinking applies to **you**. AWS strongly advises **never** creating access keys for the root user. If root keys leaked, someone could take over your whole account.

So instead, you'll create a separate IAM user called `lab-admin` for daily work.

> 💡 **Strongly recommended while you're there:** turn on **MFA** (a second sign-in step, using an app on your phone) for your root user. In the console, click your account name (top right) → **Security credentials** → **Assign MFA device**.

### 6.2 Create the IAM user (in the AWS Console)

1. Sign in to the AWS Console.
2. In the search bar at the top, type **IAM** and open it.
3. In the left menu, click **Users**, then **Create user**.
4. **User name:** `lab-admin`. Click **Next**.
5. **Permissions:** choose **Attach policies directly**, search for **AdministratorAccess**, and tick it. Click **Next**, then **Create user**.

> ⚠️ **About AdministratorAccess:** this lab creates clusters, servers, disks and IAM roles, so the user needs broad power. That's acceptable **in a personal practice account only**. Never do this in a company account. There, someone would give you a narrower role.

### 6.3 Create access keys for the terminal

**Access keys** are a username-and-password pair **for programs** (like the `aws` command) instead of for people.

1. Click the new user `lab-admin`.
2. Open the **Security credentials** tab.
3. Scroll to **Access keys**, then click **Create access key**.
4. Choose **Command Line Interface (CLI)**, tick the confirmation box, and click **Next**, then **Create access key**.
5. You'll see two values:
   - **Access key ID** (looks like `AKIA...`), which works like a username
   - **Secret access key** (a long random string), which works like a password
6. Click **Download .csv file** or keep the page open. **The secret is shown only once.**

> ⚠️ **Treat the secret like a bank PIN:**
> - Never paste it into chat, email, screenshots or a document.
> - **Never put it in your project folder or GitHub.** Bots scan GitHub for leaked AWS keys within minutes.
> - If you think it has leaked, go back to this page, **deactivate** the key immediately and create a new one.

### 6.4 Give the keys to the AWS CLI

In the VS Code terminal:

```bash
aws configure
```

**What it means:** "set up my AWS login for the terminal." It asks four questions, one at a time:

| Question | What to type | Meaning |
|---|---|---|
| `AWS Access Key ID` | Paste the `AKIA...` value | The "username" for programs |
| `AWS Secret Access Key` | Paste the long secret | The "password" for programs |
| `Default region name` | `us-east-1` | Which AWS region to use unless told otherwise |
| `Default output format` | `json` | How AWS formats its replies |

These values are saved in a hidden folder in your home directory, **`~/.aws/`**, which is **outside** your project folder. That's what keeps them out of GitHub.

### 6.5 Check that it worked

```bash
aws sts get-caller-identity
```

**What it means:** an API call asking AWS **"who am I?"** You should see something like:

```json
{
    "UserId": "AIDA...",
    "Account": "123456789012",
    "Arn": "arn:aws:iam::123456789012:user/lab-admin"
}
```

Check the end of the `Arn` line: it should say **`user/lab-admin`**, not `root`.

> 🔗 **You read this:** in Part D, the pod runs this same command and sees `assumed-role/shop-app-role`. Same question, different identity: you're a **user**, the pod borrows a **role**.

---

## Step 7: Install helpful VS Code extensions

Extensions are add-ons that make VS Code smarter about certain file types.

```bash
code --install-extension redhat.vscode-yaml
code --install-extension ms-kubernetes-tools.vscode-kubernetes-tools
```

**What it means:**
- **YAML** (by Red Hat): colours YAML files and **underlines mistakes**, like wrong spacing. This is very helpful, because spacing errors are the number one YAML problem.
- **Kubernetes** (by Microsoft): understands Kubernetes files and, once your cluster exists, shows its pods, service accounts and so on in a side panel.

(You can also install them by clicking the **Extensions** icon in VS Code's left bar, the four little squares, and searching for their names.)

---

## Step 8: Create your project folder and lab settings

### 8.1 Make the folder and open it in VS Code

```bash
mkdir -p ~/shop-lab
cd ~/shop-lab
code .
```

**What it means:**
- `mkdir -p ~/shop-lab`: create a folder called `shop-lab` in your home folder.
- `cd ~/shop-lab`: go into it.
- `code .`: open **this folder** (`.` means "the folder I'm in") in VS Code.

VS Code may open a new window. If it asks **"Do you trust the authors of the files in this folder?"**, choose **Yes**, because it's your own folder. Open a new terminal there (**Ctrl + `**). It starts inside `~/shop-lab` automatically.

**Put the README in this folder**: save `README.md` (and this guide) into `~/shop-lab`. In VS Code, right-click `README.md` and choose **Open Preview** to read it nicely formatted, side by side with your terminal.

### 8.2 Save your lab settings, and load them automatically

Same as README step 0.3, plus one improvement:

```bash
cat <<EOF > ~/lab-vars.sh
export CLUSTER=shop-lab
export REGION=us-east-1
export ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
export BUCKET=shop-files-$(aws sts get-caller-identity --query Account --output text)
EOF

echo '[ -f ~/lab-vars.sh ] && source ~/lab-vars.sh' >> ~/.bashrc
source ~/.bashrc
echo "Cluster: $CLUSTER | Region: $REGION | Account: $ACCOUNT_ID | Bucket: $BUCKET"
```

**What it means:**
- The `cat <<EOF` block writes your settings file, exactly as in the README.
- `echo '[ -f ~/lab-vars.sh ] && source ~/lab-vars.sh' >> ~/.bashrc`: add a line to the terminal's startup file saying "**if** (`[ -f ... ]` = if this file exists) the settings file is there, load it." Now **every new terminal loads your settings automatically**, so you no longer need to keep running `source ~/lab-vars.sh` like in CloudShell.
- `source ~/.bashrc`: apply it right now.
- `echo ...`: check the values.

### 8.3 Two ways to create the lab's files

The README creates files with `cat <<EOF > file.yaml ... EOF`. That still works in VS Code, and the files will **appear in VS Code's file list** (the Explorer panel on the left), ready to open and read.

You can also create files the VS Code way: **File → New File**, paste the content, then save with the right name (for example `pod-fixed.yaml`).

> ⚠️ **Watch out if you create files by hand:** some files in the README contain `$BUCKET` or `$REGION`. The `cat <<EOF` method **automatically replaces** these with your real values. If you paste the content into VS Code yourself, **nothing replaces them**, so you must type your real bucket name and region in their place. Files with this: `policy-list-only.json`, `policy-read-config.json` and `s3-app.yaml`.

### 8.4 (Optional) Keep your project in Git safely

If you want to save your project to GitHub as part of your portfolio:

```bash
cd ~/shop-lab
git init
cat <<EOF > .gitignore
*.csv
.aws/
*.pem
EOF
```

**What it means:**
- `git init`: start tracking this folder's history with **Git** (version control: a "save history" for your files).
- `.gitignore`: a list of files Git should **never** save. `*.csv` covers the access key download if you ever put it here by mistake; `.aws/` and `*.pem` cover credential folders and private key files. It's a safety net.

---

## You're ready: what changes in the README

| README section | In VS Code |
|---|---|
| **Part 0** (CloudShell, installing eksctl, variables) | ✅ **Replaced by this guide.** Skip it. |
| **Step 0.4** (two tabs while the cluster builds) | Use VS Code's **split terminal**: click the **⊞ split** icon in the terminal panel. Your settings load automatically in the new terminal. |
| **Part A, step A.4** (connecting to the EC2 server) | **Unchanged**: still connect through the browser with EC2 Instance Connect. Run A.5–A.11 there and everything else in VS Code. |
| **"CloudShell forgets variables" warnings** | Doesn't apply anymore, thanks to step 8.2. |
| **All other commands** | **Exactly the same**: type them into the VS Code terminal. |

> ⚠️ **Watch out during `eksctl create cluster`:** it takes 15–20 minutes. **Don't let your laptop go to sleep** or close VS Code during that time. If it does get interrupted, the building usually continues inside AWS anyway. Check with `eksctl get cluster --region $REGION`, then reconnect kubectl with `aws eks update-kubeconfig --name $CLUSTER --region $REGION`.

**Where kubectl keeps its connection details:** when eksctl creates the cluster, it saves the connection details to `~/.kube/config` on your computer. That file tells `kubectl` which cluster to talk to. Like `~/.aws/`, it's in your home folder, outside your project. **Keep it out of Git.**

---

## When you've finished the lab

After the README's **Cleanup** section, also tidy up your login:

1. **Deactivate or delete the access key** you created in step 6.3 if you won't use it for a while: IAM → Users → `lab-admin` → Security credentials → Actions → **Deactivate**. You can always create a new one next time. Keys that aren't sitting around can't leak.
2. Your tools (`aws`, `kubectl`, `eksctl`) can stay installed. They cost nothing.

---

## Troubleshooting

| What you see | What it usually means | What to do |
|---|---|---|
| `aws: command not found` (or kubectl/eksctl) right after installing | The terminal was opened before the install | Close the terminal (trash-can icon) and open a new one |
| `Unable to locate credentials` | The AWS CLI has no login | Run `aws configure` (step 6.4) |
| `InvalidClientTokenId` or `SignatureDoesNotMatch` | The keys were copied wrongly (extra space, missing character) | Run `aws configure` again and paste carefully |
| `get-caller-identity` shows `root` | You made keys for the root user | Delete those keys and follow step 6.2–6.4 for `lab-admin` |
| `kubectl`: `The connection to the server localhost:8080 was refused` | kubectl doesn't know about your cluster yet | `aws eks update-kubeconfig --name $CLUSTER --region $REGION` |
| `cannot execute binary file: Exec format error` | You downloaded the wrong processor version | Re-check `uname -m` and redo that tool's step |
| Variables are empty in a new terminal | Step 8.2 wasn't completed | Redo step 8.2 |
| `sudo: ... password` with nothing showing as you type | Normal: Linux hides passwords as you type | Type it and press Enter |

---

## Setup checklist ✅

- [ ] VS Code installed, with its terminal open (**Ctrl + `**)
- [ ] `curl` and `unzip` installed
- [ ] `aws --version` works
- [ ] `kubectl version --client` works
- [ ] `eksctl version` works
- [ ] IAM user `lab-admin` created (not using root), with MFA on root
- [ ] `aws configure` done, and `aws sts get-caller-identity` shows `user/lab-admin`
- [ ] YAML and Kubernetes extensions installed
- [ ] `~/shop-lab` folder open in VS Code, with `README.md` inside
- [ ] Lab settings load automatically in new terminals

**Next:** open `README.md` and start at **Part A**. 🚀

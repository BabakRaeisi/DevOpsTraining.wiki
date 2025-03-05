

## **📌 Steps to Set Up Git, SSH, and Push to GitHub**

### **1️⃣ Initialize a Local Git Repository**
1. Open **Git Bash**.
2. Navigate to your project folder:
   ```bash
   cd path/to/your/project
   ```
3. Initialize Git in the folder:
   ```bash
   git init
   ```

---

### **2️⃣ Add and Commit Files**
1. Add all project files to Git tracking:
   ```bash
   git add .
   ```
2. Commit the changes:
   ```bash
   git commit -m "Initial commit with JavaScript files"
   ```

---

### **3️⃣ Create a GitHub Repository**
1. Go to **GitHub** → Click on your profile → **New Repository**.
2. Set a repository name (**My-NodeJS-app**).
3. Click **Create Repository** (without initializing with README, .gitignore).
4. Copy the **SSH URL** (e.g., `git@github.com:BabakRaeisi/My-NodeJS-app.git`).

---

### **4️⃣ Set Up SSH Authentication (if not done before)**
#### **Check if an SSH Key Exists**
```bash
ls -al ~/.ssh
```
- If you see `id_rsa` and `id_rsa.pub`, SSH is already set up.
- If not, generate a new SSH key:

#### **Generate a New SSH Key**
```bash
ssh-keygen -t rsa -b 4096 -C "your-email@example.com"
```
- Press **Enter** to save it in the default location.
- (Optional) Enter a **passphrase** or leave it empty.

#### **Add SSH Key to GitHub**
1. Copy the key:
   ```bash
   cat ~/.ssh/id_rsa.pub
   ```
2. Go to **GitHub → Settings → SSH and GPG keys**.
3. Click **New SSH Key**, paste the key, and save it.

#### **Test SSH Connection**
```bash
ssh -T git@github.com
```
- If successful, you’ll see:
  ```
  Hi BabakRaeisi! You've successfully authenticated, but GitHub does not provide shell access.
  ```

---

### **5️⃣ Link Local Repo to GitHub**
1. Add the GitHub repository as the remote:
   ```bash
   git remote add origin git@github.com:BabakRaeisi/My-NodeJS-app.git
   ```
2. Verify the remote:
   ```bash
   git remote -v
   ```

---

### **6️⃣ Push the Local Repo to GitHub**
```bash
git push -u origin master
```
- If the branch is named `main`, use:
  ```bash
  git push -u origin main
  ```

---

### **7️⃣ Clone the Repository on Another PC**
#### **If SSH is Set Up on the New PC**
1. Simply run:
   ```bash
   git clone git@github.com:BabakRaeisi/My-NodeJS-app.git
   ```
2. Navigate into the folder:
   ```bash
   cd My-NodeJS-app
   ```

#### **If SSH is Not Set Up on the New PC**
1. Generate a new SSH key (repeat Step **4**).
2. Add the new key to GitHub.
3. Test the SSH connection (`ssh -T git@github.com`).
4. Clone the repo (`git clone git@github.com:BabakRaeisi/My-NodeJS-app.git`).

#### **Alternative: Clone via HTTPS**
```bash
git clone https://github.com/BabakRaeisi/My-NodeJS-app.git
```
(This requires a username and access token for pushing changes.)

---

### **8️⃣ Pull Updates from GitHub**
If you made changes on another PC and want to **sync your local repo**, run:
```bash
git pull origin master
```

---

## **📖 How to Add This to Your GitHub Wiki**
1. Go to your repository on **GitHub**.
2. Click the **Wiki** tab.
3. Click **"Create the first page"**.
4. Give it a title like **"Git & SSH Setup Guide"**.
5. Copy & paste these steps into the editor.
6. Click **Save Page**.

---

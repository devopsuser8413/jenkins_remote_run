Here is a **clean, simple, and easy-to-understand version** with a nice step-by-step layout 😊
(Grammar corrected, paths cleaned, and wording simplified.)

---

## 🚀 Steps to Run Jenkins (`jenkins.war`) and Access It from Another Server

### **Server A – Jenkins Server**

### **Step 1: Download Jenkins WAR**

Make sure the Jenkins WAR file is downloaded on **Server A**.

**Location:**

```text
C:\Jenkins\jenkins.war
```

---

### **Step 2: Start Jenkins on a Custom Port**

Open **Command Prompt** on Server A and run Jenkins on port **9090**.

```cmd
cd C:\Jenkins
java -jar jenkins.war --httpPort=9090
```

---

### **Step 3: Access Jenkins Locally**

Once Jenkins starts successfully, open a browser on **Server A** and access:

```text
http://localhost:9090
```

---

### **Step 4: Get Initial Admin Password**

On Server A, locate the Jenkins initial admin password from the following path:

```text
C:\Users\<username>\.jenkins\secrets\initialAdminPassword
```

Copy the password.

---

### **Step 5: Log in to Jenkins**

Use the copied password to log in to **Jenkins** on Server A and complete the initial setup.

---

### **Step 6: Open Firewall Port on Server A**

To allow access from other servers, open the Jenkins port (**9090**) in Windows Firewall.

Run **PowerShell as Administrator** on Server A:

```powershell
netsh advfirewall firewall add rule name="Jenkins WAR" dir=in action=allow protocol=TCP localport=9090
```

---

## 🌐 **Server B – Remote Server**

### **Step 7: Access Jenkins Remotely**

Log in to **Server B**, open a browser, and access Jenkins using Server A’s IP address:

```text
http://<ServerA-IP>:9090
```

Example:

```text
http://192.168.1.10:9090
```

---

## ✅ Summary

* Jenkins runs on **Server A**
* Firewall port is opened on **Server A**
* Jenkins is accessed from **Server B** using Server A’s IP and port

---

If you want, I can also:

* Convert this into a **runbook or SOP**
* Add **screenshots guidance**
* Explain **common errors and fixes**

Just let me know 👍

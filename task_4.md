# Task 4 : Setup and Use a Firewall on Windows/Linux

### Objective: Configure and test basic firewall rules to allow or block traffic.

### Tool: UFW (Uncomplicated Firewall) on Linux.

```
UFW - This program is for managing a Linux firewall and aims to provide an easy to use interface for the user.
```

### Deliverables: Screenshot/configuration file showing firewall rules applied.

---
---
---
---



## 🔹 Steps to Configure and Test UFW
#### 1. Checking if UFW installed or not.

```
sudo apt install ufw -y    # For Debian/Ubuntu/Parrot
sudo dnf install ufw -y    # For Fedora/RHEL
```


#### 2. Checking the UFW status

```bash
sudo ufw status
```

![Firewall Status](images/1_UFW_Status.png)

Note: Here I already have superuser privilleges, so I didn't initiate with `sudo`.

If you are trying execute command as normal user, you must have to execute command as `sudo ufw status`.


#### 3. Enable UFW

```bash
sudo ufw enable
```

![Enable UFW](images/3_enable_ufw.png)


You should see:
```
Firewall is active and enabled on system startup
```


#### 4. Checking the UFW status after enabling it

![UFW enabled](images/4_ufw_enabled.png)


#### 5. Check Rules

![UFW Rules Cheking](images/5_Rules_Checking.png)


#### 6. Allow/Block Specific Traffic

* Allow SSH

![SSH Allowed](images/6_1_SSH.png)


* Allow HTTP(Port: 80)

![HTTP Allowed](images/6_2_HTTP.png)


* Allow SSH(Port: 443)

![HTTPS Allowed](images/6_3_HTTPS.png)


* Block FTP(Port: 21)

![FTP Denied](images/6_4_FTP.png)


#### 7. Checking rules after traffic changes 

![UFW Rules after Traffic Changes](images/7_Status_after_Rules_Changes.png)


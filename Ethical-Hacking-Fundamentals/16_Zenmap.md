# Zenmap – Nmap Security Scanner GUI

## 1. Introduction to Zenmap
Zenmap is the official graphical user interface (GUI) for the Nmap Security Scanner.

It is a free and open-source, multi-platform application designed to make Nmap easier to use for beginners while providing useful features for experienced Nmap users.

Zenmap allows users to perform network scans, manage scan profiles, view results, and compare previous scans through a graphical interface.

**Official Website:** [https://nmap.org/zenmap/](https://nmap.org/zenmap/)  
**Official Documentation:** [https://nmap.org/book/zenmap.html](https://nmap.org/book/zenmap.html)  

### 1.1 Purpose of Zenmap
The main purpose of Zenmap is to provide a graphical way to use Nmap without requiring users to enter every command manually in a terminal.

It makes network scanning more accessible and helps users manage scan configurations and results.

### 1.2 Key Features of Zenmap

**1. Scan Profiles**
Frequently used scans can be saved as profiles.
Users can reuse these profiles instead of configuring the same scan options repeatedly.

**2. Command Creator**
Zenmap provides a command creation feature that allows users to select scan options interactively.
It generates the corresponding Nmap command automatically.

**3. Scan Result Storage**
Scan results can be saved and opened later for review.

**4. Scan Comparison**
Previously saved scan results can be compared to identify differences between scans.

**5. Searchable Scan Database**
Zenmap maintains a database of recent scan results, allowing users to search and review previous scans.

**6. Graphical Interface**
Zenmap displays scan information through graphical panels and tabs, making results easier to explore.

**7. Multi-Platform Support**
Zenmap was designed to support multiple operating systems, including Linux, Windows, macOS, and BSD. Availability depends on the platform and current distribution packages.

---
## 2. Nmap vs. Zenmap

|Aspect|Nmap|Zenmap|
|---|---|---|
|Type|Command-line network scanner|Graphical user interface for Nmap|
|Interaction|Terminal commands|Graphical interface|
|Scan Configuration|Command-line options|Profiles and command creator|
|Results|Terminal output and saved files|Graphical views and saved results|
|Scan Comparison|Can be done using other tools or scripts|Built-in scan comparison|
|Main Purpose|Network discovery and security auditing|Easier management and visualization of Nmap scans|

**Important:** Zenmap is not a separate scanning engine. It provides a graphical interface for Nmap and uses Nmap to execute scans.

---
## 3. Installing Zenmap on Kali Linux
Zenmap can be installed through the package manager if the package is available in the configured repositories.

### Step 1: Update Package Lists
Open the terminal and execute:
```
sudo apt update
```

**Purpose:** Refreshes the local package index.

### Step 2: Install Zenmap
```
sudo apt install zenmap -y
```

**Purpose:** Installs the Zenmap package if it is available in the configured repositories.

### Step 3: Launch Zenmap
```
sudo zenmap
```

**Purpose:** Starts Zenmap with elevated privileges.

**Note:** Package availability can vary by Kali Linux release and repository configuration. If APT cannot locate the package, check the official Nmap Zenmap installation guidance rather than downloading an unverified package.

**Installation Reference:** [https://nmap.org/zenmap/](https://nmap.org/zenmap/)  

### Why Root Privileges May Be Required
Some Nmap scan techniques require raw-packet access, which generally needs elevated privileges on Linux.
Running Zenmap with `sudo` allows Nmap to perform scans that require those privileges.

However, not every scan requires root privileges. For example, TCP Connect Scans can generally run without raw-packet privileges.

---
## 4. Zenmap Interface and Navigation
Zenmap provides several interface components for configuring scans and reviewing results.

### 4.1 Main Menu Tabs
The main interface includes:

|Tab|Purpose|
|---|---|
|Scan|Configure and execute scans.|
|Tools|Access additional tools and functions.|
|Profile|Select, create, and manage scan profiles.|
|Help|Access help and documentation.|

### 4.2 Target Input
The Target field is used to specify the system or network that you want to scan.

Examples:
```
192.168.1.10
```

```
192.168.1.0/24
```

The first example specifies a single IP address. The second specifies a network range.

Only enter targets that are within your authorized testing scope.

### 4.3 Scan Type / Profile
The Profile field allows users to select a predefined scan configuration.
Examples include different scan profiles with varying levels of discovery and service detection.
Users can also create custom profiles for frequently used scan configurations.

### 4.4 Run Scan
After specifying the target and selecting a profile, click the Scan button to start the scan.
Zenmap passes the generated command to Nmap and displays the results.

### 4.5 Command Preview
The Command section displays the Nmap command generated from the selected target and scan profile.

This is a useful feature because users can learn the actual Nmap syntax behind the graphical selections.

**Example:**
```
nmap -sV 192.168.1.10
```

The exact command depends on the selected profile and target.

### 4.6 Host / Services Side Pane
The Host / Services pane displays information about discovered hosts and their detected services.
It helps users navigate between discovered systems and examine their network information.

---
## 5. Detailed Output Tabs
Zenmap provides several views for analysing scan results.

|Tab|Purpose|
|---|---|
|Nmap Output|Displays the original textual output generated by Nmap.|
|Ports / Hosts|Displays discovered hosts and port information.|
|Topology|Presents a graphical representation of discovered network relationships.|
|Host Details|Displays detailed information about a selected host.|
|Scans|Displays previous scans stored in Zenmap.|
### 5.1 Nmap Output
Displays the raw textual output produced by Nmap.
It is useful for understanding scan messages, detected ports, services, and other results.

### 5.2 Ports / Hosts
Provides a structured view of discovered hosts and their ports.
Users can examine port states and associated service information.

### 5.3 Topology
Displays a graphical representation of discovered network hosts and their relationships based on scan information.

### 5.4 Host Details
Provides additional information about a selected host, depending on the scan options and available results.

### 5.5 Scans
Provides access to previous scan records stored by Zenmap.
This helps users review and compare earlier scan results.

---
## 6. Scan Profiles and Customization
One of Zenmap's most useful features is its scan profiling system.
A scan profile stores a set of Nmap options that can be reused.

### Benefits of Scan Profiles
- Save frequently used scan configurations. 
- Avoid entering the same commands repeatedly. 
- Maintain consistent scan settings. 
- Create custom scanning configurations. 
- Reuse profiles for authorized assessments. 
- Learn Nmap commands through the Command Preview. 

### Custom Scan Profiles
Users can create their own profiles by selecting scan options and saving the configuration under a custom profile name.

For example, a custom profile could use service version detection:
```
nmap -sV <TARGET>
```

The profile can then be reused for other authorized targets.

**Important:** A saved profile is a reusable configuration, not an autonomous scanning or automation engine. The user still selects the target and starts the scan.

---
## 7. Practical Usage Workflow
The general Zenmap scanning workflow is:
1. Open Zenmap. 
2. Enter an authorized target in the Target field. 
3. Select a suitable scan profile. 
4. Review the generated command in the Command section. 
5. Click the Scan button. 
6. Wait for the scan to finish. 
7. Examine the Nmap Output tab. 
8. Review discovered ports and services under Ports / Hosts. 
9. Explore Topology and Host Details where relevant. 
10. Save the scan results for later review. 
---
## 8. Key Takeaways

1. Zenmap is the official GUI for Nmap. 
2. It is free and open-source. 
3. It makes Nmap easier to use through a graphical interface. 
4. Scan profiles allow users to save and reuse scan configurations. 
5. The Command section displays the actual Nmap command. 
6. Scan results can be saved and reviewed later. 
7. Saved scans can be compared to identify differences. 
8. Zenmap provides multiple views for analysing scan results. 
9. Zenmap uses Nmap as its scanning engine. 
10. Scans must only be performed against authorized targets.
---
## 9. References
1. Zenmap Official Website:  
   [https://nmap.org/zenmap/](https://nmap.org/zenmap/)  
2. Zenmap Official Documentation:  
   [https://nmap.org/book/zenmap.html](https://nmap.org/book/zenmap.html)  
3. Nmap Official Website:  
   [https://nmap.org/](https://nmap.org/)  
4. Nmap Reference Guide:  
   [https://nmap.org/book/man.html](https://nmap.org/book/man.html)  
---
— 🦅 CYBER PHANTOM  
🧠 Learn | Build | Protect  
💻 Code | Secure | Defend  
☢️ Growth | Development | Empowerment
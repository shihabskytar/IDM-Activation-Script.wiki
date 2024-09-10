> IDM Activation Script
# 🚀 Overview
This script is designed for activating Internet Download Manager (IDM) using various methods. It supports activation, resetting the trial period, and handling activation issues efficiently.

# 📜 Activation
Activate IDM using the registry lock method.
Internet Connection is required during activation 🌐.
Update IDM seamlessly without needing to reactivate.
Reapply Activation if prompted post-activation.
# 🔄 Reset IDM Activation / Trial
Reset the 30-day trial period at any time ⏳.
Resolve fake serial key errors quickly.
# 💻 OS Requirements
Compatible with Windows 7, 8, 8.1, 10 & 11.
# 🛠️ How to Use
Using PowerShell
Open PowerShell or Terminal:

Right-click on the Windows Start menu.
Select PowerShell or Terminal.
Copy and paste the following code into PowerShell:

powershell
Copy code
# IDM Activation Script Tutorial:
Follow the on-screen instructions below ⬇️
### Step: 1 (Install [IDM](https://mirror2.internetdownloadmanager.com/idman642build21.exe?v=lt&filename=idman642build21.exe) First)
![image](https://github.com/user-attachments/assets/af3ccd02-5906-4deb-a353-92f462900d98)
### Step: 2 (Run the CMD as Administrator)
![image](https://github.com/user-attachments/assets/0d938a63-d127-4ce7-9089-4649327c29d8)
### Step: 3 (Choose option [1] to Activate or [2] to Freeze Trial Nag Screen)
![image](https://github.com/user-attachments/assets/a2f13164-5e4f-48ec-a395-8f7fc21fc758)
### Step: 4 (If [1] is selected press [9] to Force Activation process will begin...)
![image](https://github.com/user-attachments/assets/d81b8733-cff2-4c49-907e-d9b48398a3d6)
### Step: 5 (If [2] is selected the freezing process will begin and download several demo test file to re-check if IDM is working or Not !!🐞)
![image](https://github.com/user-attachments/assets/dace0438-0f50-4995-b59b-0196ac723b34)
### Step: 6 (Boylah! You did it.. 🐈)
![image](https://github.com/user-attachments/assets/ad7439c5-7f90-4116-ba23-893cc274a991)

# ⚙️ Advanced Usage
Customize IDM License Info by editing line 5 in the script file.
Run with the /act parameter for unattended activation.
Use the /res parameter to reset IDM activation.
Enable silent mode with the /s parameter.
# 🛠️ Troubleshooting
Uninstall any previous activators and IDM from Control Panel.
Download and install the latest IDM setup.
Disable Windows Firewall and Antivirus real-time protection temporarily if needed.
Contact for further assistance if issues persist.

# 👥 Contributors

| Contributor      | Role                                                                                   |
|------------------|----------------------------------------------------------------------------------------|
| **Dukun Cabul**  | Original researcher of IDM trial reset and activation logic.                           |
| **ShihabSkytar** | Trail service port execution and script bug fixes.                                    |
| **WindowsAddict**| Ported AutoIt tool to batch script.                                                    |
| **AveYo aka @BAU** | Provided snippet for setting registry ownership and permissions.                    |
| **abbodi1406**   | Provided batch script tricks and help.                                                 |
| **dbenham**      | Set buffer height independently of window height.                                      |

# 🌐 Additional Resources
For more details, visit: [www.shihabskytar.com](https://www.shihabskytar.com/) 🔗

# Changelog

| Version | Date       | Changes                                                                                                             |
|---------|------------|---------------------------------------------------------------------------------------------------------------------|
| v2.4    | 2024-09-10 | - Improved activation process with new error handling mechanisms. <br> - Enhanced user feedback for failed activations. <br> - Updated script to support the latest IDM version and fix related issues. |
| v2.3    | 2024-08-20 | - Fixed issues with IDM update 6.42b3, preventing fake serial popups. <br> - Improved the Freeze trial option for better performance. <br> - Added compatibility for recent Windows updates. |
| v2.2    | 2024-07-15 | - Refined PowerShell script to enhance security and reliability. <br> - Added logging for activation attempts and errors. <br> - Updated user interface elements for clarity. |
| v2.1    | 2024-06-30 | - Fixed bugs in trial reset functionality. <br> - Improved error messages and troubleshooting tips. <br> - Optimized script execution speed. |
| v2.0    | 2024-06-01 | - Major update: Revamped activation and trial reset mechanisms. <br> - Added new features for better user control and flexibility. <br> - Comprehensive overhaul of the script codebase. |
| v1.2    | 2024-05-15 | - Added back activation option with randomized registration details. <br> - Warning added for users about potential issues with this method. <br> - Recommended Freeze trial option as a more reliable choice. |
| v1.1    | 2024-04-20 | - Removed activation option due to fake serial popups with IDM update 6.42b3. <br> - Replaced with Freeze trial option to lock the 30-day trial period for lifetime. <br> - Disabled quick-edit in CMD using PowerShell instead of registry edits. Thanks to @abbodi1406 and @awuctl. <br> - Merged code to relaunch script with `conhost.exe` to avoid terminal app issues. Thanks to @abbodi1406. <br> - Updated full code from WindowsAddict. |
| v1.0    | 2024-03-15 | - Added code to relaunch the script with `conhost.exe` if running from terminal app. <br> - Fixed issue in getting the current user account SID. |
| v0.9    | 2024-02-20 | - Fixed activation and reset issues in non-admin user accounts. <br> - Corrected script's false activation status display. <br> - Fixed issue with fake serial pop-up. Added info to rerun activation without using reset. <br> - Rewritten IDM registry scanning and locking code in PowerShell. <br> - Added script update checker. <br> - Disabled quick edit mode temporarily. <br> - Backed up CLSISD registry keys before operations. <br> - Added error checks for better issue identification. |
| v0.8    | 2024-01-15 | - Moved project to GitHub. <br> - Minor bug fixes. <br> - Added info about deletion of empty registry keys when many are deleted. |

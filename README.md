# Installing-Windows-Server-on-Red-Hat-Enterprise-Linux
Installing Windows Server on Your RHEL Cybersecurity Lab
We'll install Windows Server as a virtual machine inside your existing Red Hat Enterprise Linux (RHEL) environment.

This will allow you to build an enterprise network and practice Active Directory, Group Policy, DNS, DHCP, Windows user administration, authentication, and security monitoring.

For your Dell Latitude 7230 with 32 GB RAM and 1 TB SSD, I recommend starting with Windows Server 2025.
1. Your planned lab architecture
RHEL 10 – Host Operating System

Dell Latitude 7230
KVM / QEMU / libvirt
Windows Server 2025

Domain controller
Windows 11

Domain client
Kali Linux

Security testing
Parrot Security

Security testing
All virtual machines will be connected through your controlled lab network.
2. Allocate resources to Windows Server
I recommend these initial settings:
Component	Allocation
RAM	6 GB
CPU	2 virtual CPUs
Storage	100 GB
Firmware	UEFI
Disk format	QCOW2
Network	Isolated lab network
Installation	Windows Server 2025 Desktop Experience
You can increase RAM to 8 GB if you're running Windows Server alongside other demanding VMs.

Important: Windows Server Desktop Experience provides a graphical interface. Avoid Server Core initially because we're using this installation to learn Windows administration visually.
3. Download Windows Server 2025
Windows Server 2025
Free evaluation edition
180-day evaluation period
Download Windows Server 2025 ISO
Microsoft provides a downloadable 64-bit ISO for evaluation. The evaluation period is 180 days, and Microsoft requires internet activation within the first 10 days to avoid automatic shutdowns. Microsoft Evaluation Center+1


Download the ISO on RHEL and save it somewhere convenient, such as:
/home/yourusername/Downloads/WindowsServer2025.iso
4. Prepare RHEL for Windows Server
Open your RHEL terminal.

Install the necessary Windows guest drivers:
sudo dnf install -y virtio-win
Install UEFI and virtual TPM support:
sudo dnf install -y edk2-ovmf swtpm libtpms
Check that the VirtIO ISO exists:
ls /usr/share/virtio-win/
You should see a file named:
virtio-win.iso
These drivers allow Windows to communicate efficiently with the virtualized storage and networking devices. Red Hat Documentation+2

5. Create the Windows Server virtual machine
Open your RHEL terminal and execute the following command, adjusting the ISO path and username if necessary.
sudo virt-install \
--name windows-server-2025 \
--memory 6144 \
--vcpus 2 \
--cpu host-passthrough \
--disk size=100,bus=virtio,format=qcow2 \
--cdrom /home/yourusername/Downloads/WindowsServer2025.iso \
--disk path=/usr/share/virtio-win/virtio-win.iso,device=cdrom \
--os-variant win2k22 \
--network network=default,model=virtio \
--boot uefi \
--machine q35 \
--tpm backend.type=emulator,backend.version=2.0,model=tpm-crb \
--graphics spice \
--video virtio
A note on the OS profile: win2k22 is a compatibility profile for Windows Server 2022, not an exact Server 2025 profile. Check available profiles using:
osinfo-query os | grep -i windows
If a Server 2025 profile is available, use it instead.

The VM will start and open the Windows installation interface.

Important: The example uses the default NAT network. We'll move the server onto your isolated lab network before configuring it as a domain controller.
6. Install Windows Server
Follow these steps:
1. Select your language and keyboard.
2. Select Install Windows Server.
3. Choose your licensing option for the evaluation installation.
4. Select Windows Server 2025 Standard Evaluation (Desktop Experience).
5. Accept the license agreement.
6. Select Custom installation.
7. When asked where to install Windows, select the virtual disk.
If the virtual disk doesn't appear:
- Select Load driver.
- Open the VirtIO CD-ROM.
- Navigate to the appropriate storage driver folder.
- Select the Windows Server-compatible AMD64 driver.
The VirtIO driver ISO is what allows the Windows installer to recognize the virtual storage controller.
8. Continue with installation.
9. Allow the VM to restart.
10. Set a strong Administrator password.
Microsoft's installation instructions are available in its Windows Server installation guide. Microsoft Learn+1

7. Install the VirtIO drivers inside Windows
Once Windows Server is installed:
1. Log into the Administrator account.
2. Open File Explorer.
3. Select This PC.
4. Open the VirtIO CD-ROM.
5. Locate virtio-win-guest-tools.exe.
6. Run the installer.
7. Install the recommended drivers.
8. Restart Windows Server.
These drivers improve:
- Virtual network connectivity.
- Storage performance.
- Display integration.
- Communication between Windows and the virtualization host.
Verify the drivers in Windows Device Manager. Red Hat Documentation

8. Configure your Windows Server network
This is where your cybersecurity lab starts becoming an enterprise environment.

For the isolated network, I recommend the following addressing scheme:
Private lab network
192.168.50.0/24
Device	IP address
Windows Server	192.168.50.10
Windows 11 client	192.168.50.20
Kali Linux	192.168.50.30
Parrot Security	192.168.50.40
Network	192.168.50.0/24
These are proposed static addresses, not addresses assigned automatically.

Configure a separate isolated libvirt network on RHEL, then connect the appropriate VMs to it.

Do not configure Windows Server as your domain controller until you have confirmed that the isolated network is working.
9. Configure Active Directory Domain Services
This is the most important part of the Windows Server lab.

Once Windows Server is installed, you'll install Active Directory Domain Services (AD DS).
medium.com
Inside Windows Server:
1. Open Server Manager.
2. Select Manage.
3. Select Add Roles and Features.
4. Choose Role-based or feature-based installation.
5. Select your Windows Server.
6. Check Active Directory Domain Services.
7. Select Add Features.
8. Continue through the wizard.
9. Select Install.
After installation:
1. Return to Server Manager.
2. Select the notification flag.
3. Select Promote this server to a domain controller.
4. Choose Add a new forest.
5. Enter your lab domain name.
For example:
cyberlab.test
6. Configure the Directory Services Restore Mode password.
7. Continue through the wizard.
8. Install and allow the server to restart.
You now have the foundation of an Active Directory domain.
10. What you'll practice after installation
Lab exercise	What you'll learn
Active Directory	Creating and managing domain accounts
Organizational Units	Organizing users and computers
Group Policy	Enforcing security policies
DNS	Resolving internal network names
DHCP	Assigning network addresses
Windows authentication	Kerberos and NTLM fundamentals
PowerShell	Windows administration automation
Event Viewer	Investigating security events
Windows Defender	Endpoint protection
SIEM integration	Collecting and analyzing security logs
Recommended installation order
1. RHEL 10
   
   Your virtualization host.
   Foundation
2. Windows Server 2025
   
   Your enterprise server and domain controller.
3. Windows 11
   
   Your domain-joined workstation.
4. Kali and Parrot
   
   Your security-testing machines.
5. Wireshark, Zeek and SIEM
   
   Your network monitoring and security analysis environment.
Official documentation
- Microsoft – Download Windows Server 2025
- Microsoft – Windows Server installation instructions
- Red Hat – Creating Windows virtual machines
- Red Hat – Installing VirtIO drivers
- Red Hat – Virtual machine security
My recommendation: Make Windows Server your first enterprise simulation project. Don't rush into penetration testing yet. First learn to build a domain, create users, establish security policies, join a workstation to the domain, and monitor authentication events.

That will give you practical experience with the Windows enterprise infrastructure that IT support, systems administration, and cybersecurity positions commonly involve.

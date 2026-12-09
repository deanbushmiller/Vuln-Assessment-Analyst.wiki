# Build your own lab

This page replaces the old "Local lab build" page. There is no instructor support for home labs: build your own, support your own.

## Option 1 · Free and local (most people start here)

1. **Virtualization.** VirtualBox (free) or VMware Workstation Pro (free for personal use since 2024).
   - VirtualBox: https://www.virtualbox.org/wiki/Downloads
   - VMware Workstation Pro: download from the Broadcom support portal (free account required). Start at https://www.vmware.com/products/desktop-hypervisor/workstation-and-fusion
2. **Attacker:** Kali Linux prebuilt virtual machine. https://www.kali.org/get-kali/#kali-virtual-machines
3. **Victims:** Metasploitable3, Linux (Ubuntu 14.04) and Windows (Server 2008), built from Rapid7's project. Plan 2 to 6 hours for the build. https://github.com/rapid7/metasploitable3
4. **Network:** put the victims on a host-only or internal network. Give Kali one internal adapter and one NAT adapter, and switch NAT off while you attack. Never put Metasploitable on a network you share with anything you care about.

Apple silicon Macs can't run the x86 Metasploitable3 images in a normal hypervisor. Use Option 2, or an x86 machine.

## Option 2 · Dean's AWS range (what Dean demos in class)

Dean's CEH bootcamp repo has a CloudFormation template that builds Guacamole (browser access), Kali, and both Metasploitable3 victims in your own AWS account, at the same IP addresses as the class demos (Kali 10.0.0.4, victims 10.0.0.10 and 10.0.0.21).

- Instructions: https://github.com/deanbushmiller/CEH-bootcamp
- **It costs money while it runs.** Stop the instances when you finish a session. Delete the CloudFormation stack when you're done for good, or the charges continue.

## Option 3 · Practice ranges (no build at all)

See [Your next 30 days](Your-Next-30-Days), mission 1.

## The lab thought process

Ask these every time you run something:

- Which step of penetration testing am I in?
- Does this give me data for another step? Is it an input or an output?
- What is the attacker's stimulus and the victim's response, at the packet level?
- How am I documenting it? Could I reproduce it next month, for another client?

## For professionals who want direction

Your lab has to look like the environment you test. Time, money and convenience drive the choices:

- **Network gear:** GNS3 virtualizes routers, switches and appliances, and captures packets on any link. Cisco Modeling Labs (the old VIRL) gives you real Cisco images for an annual fee.
- **Victim library:** expect 20 to 100 victim builds, each with several snapshots. Install services the way real administrators do, mistakes included, and keep them unpatched.
- **Storage:** a full library can reach 20 TB, with a working set around 1 TB. Keep two copies and a backup.
- **Cloud:** AWS (including bare-metal instances) when your laptop can't match the client's environment. You pay only while it runs, but you have to learn AWS well.
- **Internet:** have a second connection. Client defenses shun testers, and deadlines don't move.

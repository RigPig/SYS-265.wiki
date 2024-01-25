I am going to begin the configurations of my pfSense VM, acting as my router, firewall and gateway.
![image](https://github.com/RigPig/SYS-265/assets/90580134/6395e5c8-d000-4611-86b8-eb42b53a1952)

I will now configure my windows workstation VM.
- Created a local admin account 
- Assigned IP settings, netmask, DNS and gateway
- Set hostname
- Setting up domain on Pfsense site
![image](https://github.com/RigPig/SYS-265/assets/90580134/3825f8dc-198d-446a-9c3e-f693e9ecabd0)

I will now configure my Server Core VM. 
-sconfig to configure network settings
- Installing Active Directory and setting up domain
![image](https://github.com/RigPig/SYS-265/assets/90580134/965d9b44-88c5-4fd1-9670-e78c6d4dde7d)

I will now configure my management server. It runs on server 2019, I will use it to remotely manage my server core.
-configure network settings
- change hostname and join it to my domain
- Add my server core VM to the list of servers in server manager
- Install file service tools
- Install AD DS tools
- Install DHCP tools
- Install DNS tools
- Creating a normal and domain admin user in AD DS
- Creating DNS records for 10.0.5 network

My workstation VM is unable to join my domain with the  following error
![image](https://github.com/RigPig/SYS-265/assets/90580134/8a987c4d-a256-439f-849f-7d463639b36f)
I found the fix was switching the default DNS to 10.0.5.5. This makes sense, as I just set up all the DNS records that include my workstation on my 10.0.5.5 server. 




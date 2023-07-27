## Based on the following articles:

[What is Mimikatz?](https://www.varonis.com/blog/what-is-mimikatz/)

## Name the six credential-gathering techniques which Mimikatz is able to perform and explain how two of them work.

1. **Pass-the-hash:** Mimikatz is able to dump the NTLM hash from Windows password storage and pass that hash string to the target computer to authenticate as that user. It doesn't actually need to crack the password.

1. **Pass-the-ticket:** Mimikatz can extract and pass Kerberos tickets to authenticate as that user.

1. **Overpass-the-hash:** Mimikatz passes a unique key obtained from a domain controller to impersonate a user.

1. **Kerberoasting golden tickets:** Mimikatz can generate non-expiring domain admin credentials to access any computer on the network.

1. **Kerberoasting silver tickets:** Mimikatz can take advantage of a Windows feature to authenticate to service accounts on the network.

1. **Pass-the-cache:** Mimikatz can use cached credentials stored on Mac/Linux systems to pass-the-ticket.

## What are four ways we can defend against Mimikatz attacks. Explain how two of the mitigations can stop Mimikatz.

- **Restrict admin privileges:** Limiting admin access to only those who need it prevents Mimikatz from obtaining privileges it needs to perform attacks.

- **Disable password caching:** Removing cached credentials from Windows prevents Mimikatz from stealing them.

- **Turn off debug privileges:** Since Mimikatz can exploit Windows debug privileges, disabling them closes that avenue of attack.

- **Configure additional LSA protection:** Windows 10 and additional LSA configurations make exploiting the Local Security Authority harder for Mimikatz.

## Things I want to know more about

- **Advanced techniques of using Mimikatz** - I want to learn more about how hackers use Mimikatz's advanced capabilities to gain deep unauthorized access to networks.

- **MITRE ATT&CK** - It would be useful to map Mimikatz techniques to the MITRE ATT&CK framework to better understand how organizations can defend against them. Learning how Mimikatz fits into the broader attack kill chain would provide valuable context.

- **Concealment techniques** - Attackers often use stealthy means to deploy Mimikatz and hide their activities. I want to learn more about how hackers conceal Mimikatz and evade detection.
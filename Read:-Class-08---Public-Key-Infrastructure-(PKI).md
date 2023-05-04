## Name the three main components which make up PKI.

The three main components of Public Key Infrastructure (PKI) are:

1. Certificate Authority (CA) - Responsible for issuing and managing digital certificates. 

2. Registration Authority (RA) - Verifies the identity of an entity requesting a digital certificate before sending a request to the CA. The RA ensures that the entity is authorized to receive a certificate.

3. Digital Certificates - Digital documents issued by a CA that bind a public key to a unique name or entity. They are used to establish a trusted link between communicating parties.

## How would you explain, to a non-technical friend, the role PKI plays in protecting traffic between your browser and a web server.

PKI uses encryption and digital certificates to securely establish trust between your browser and the server so that no one else can see your communications. 

It works like this: 

1. The website's server gets a unique digital certificate from a Certificate Authority (CA). The certificate binds the server's identity to its public key. 

2. Your browser trusts the CA, so it automatically depends on any certificates issued by that CA. 

3. When you access the website, your browser verifies that the certificate chain leads back to a trusted CA. This proves the server's identity. 

4. Your browser and the server use each other's public keys to encrypt data and set up a secure, encrypted link between them. 

5. All the information sent over this link, like passwords, account numbers, etc., are scrambled so only your browser and the server can read them. 

## What is the main weakness of the PKI architecture?

The compromise of private keys represents the gravest threat to PKI security. It undermines the core promise of PKI to enable trusted authentication and confidentiality using cryptographic keys. Remote keys control access to sensitive resources and encrypted communications, making them prime targets for attackers. Once a private key is stolen, revoking its access or making encrypted data unreadable is nearly impossible.

Possession of someone's private key allows an adversary to impersonate them perfectly, decrypt their information, forge signatures, and gain unauthorized access to accounts and services. This level of identity impersonation and admission is extremely dangerous. Any flaw in key management processes, software bugs, or insecure key storage allows private keys to be captured or exposed. Insider threats like malicious employees also lurk, able to abuse keys for personal gain with less chance of getting caught.
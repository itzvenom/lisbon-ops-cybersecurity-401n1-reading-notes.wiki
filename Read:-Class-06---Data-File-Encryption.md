## You have been made responsible for the company’s file server. How would you preserve the three elements of the CIA triad?

Confidentiality: 

- Ensure all files are properly classified and access is restricted based on user roles and permissions. Only authorized users should have access to sensitive files.

Integrity:

- Conduct regular backups of the file server and critical files to enable quick recovery in the event of data corruption or deletion.

- Implement checksums, file integrity monitoring, and auditing to detect any unauthorized changes to files.

Availability:

- Build redundancy into the infrastructure including using RAID for storage, network redundancy, backup generators, etc. ensuring minimum downtime.

## Explain how hashing verifies data integrity using non-technical terms.

Hashing generates a mathematical checksum of file contents. Any change to the file will produce a different hash, allowing you to quickly detect tampering.

Hashing creates a digital fingerprint of your files; if the fingerprint changes, you know the file has been altered.

## How is hashing and encryption different?

Hashing generates a fixed-length digest of file contents using a one-way function, allowing detection of changes. Encryption scrambles file contents using a key, masking the original information and allowing only authorized parties to access the ciphertext.

Hashing provides data integrity verification by ensuring files have not been altered, encryption provides confidentiality by obscuring file contents from unauthorized viewers.

## Things I want to know more about

Diffie–Hellman key exchange

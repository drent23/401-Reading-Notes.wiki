# Data file encryption [Applying The CIA Triad To Your Enterprise File Transfer](https://www.jscape.com/blog/implementing-the-cia-triad-when-transferring-files-through-the-internet)[What Are MD5, SHA-1, and SHA-256 Hashes, and How Do I Check Them?](https://www.howtogeek.com/67241/htg-explains-what-are-md5-sha-1-hashes-and-how-do-i-check-them/)
- Encryption is a highly useful tool that enables confidentiality amongst various types of data resources.  It's paramount that cybersecurity professionals understand the importance and implementations of it. 

## You have been made responsible for the company’s file server. How would you preserve the three elements of the CIA triad?
- For confidentiality, I would incorporate SSL and SSH encryption into all data-in-transit operations.  Hashing would be used to provide integrity to data assets, and, for availability, I'd implement an active-active high availability configuration between two servers which would ensure both redundancy and load balancing. 

## Explain how hashing verifies data integrity using non-technical terms.
- Hashing verifies data integrity by providing a "comparison tool" in the form of a hash value which, when matched, should enable a user to "crack" the hash and read the original string. 

## How is hashing and encryption different?
- Hashing is a "one way encryption" while encyption flows 2 ways - encryption and decryption paths.  Hashing provides data integrity while encryption provides confidentiality. Hashing doesn't require a key, simply a "match" hash value, but encryption does need a key, or algorithm, for both encryption and decryption.

## Things I want to know more about
- I would like to get more practice with cracking hashes, and I'd also like to learn more about PKI and all-in-one solutions, like JScape MFT Server - which I learned about in our reading. 
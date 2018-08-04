Here is where we will document our services, servlets, and other features written in Java. No need to go into to too much detail here since JavaDocs will handle that. A developer should be able to go through this page and have a clear high-level understanding of existing functionalities.

# Security

Credit card numbers and passwords are hashed using standard methodologies. All of this logic is encapsulated within the **KDF** class. **KDF** is an acronym for **Key Derivation Function**, which are functions that generate pseudorandom keys for encryption purposes. For our purposes, the generated key will be the encrypted password. Note that due to the properties of a hash function, we will never be able to retrieve the original password from its key. Thus, generally credit card numbers are not protected using this manner since this prevents applications from using that number with others. However, since we are not actually using these numbers with third parties, hashing serves our purposes.

Standard practice for protecting passwords involves hashing the password with a **salt**. A **salt** is nothing more than a random string that serves the purpose of producing different keys for different users using the same password. Both the password and the **salt** are fed to the **key derivation function** to produce a hashed result. A random **salt** is generated for each registered user and the **salt** is stored with the key in our **Relational Data Store (RDS)** running **Oracle 12c**. Subsequently, when a user attempts to login, his or her password attempt is re-hashed with that same **salt**. The resulting key is compared with the one stored in the database for verification. 

Our **key derivation function** is **Secure Hash Algorithm 1 (SHA1)**.

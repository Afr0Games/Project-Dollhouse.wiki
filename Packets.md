The Project Dollhouse protocol uses two packet formats: one encrypted and one unencrypted.

**Unencrypted header**
* byte ID
* ushort Length

**Encrypted header**
* byte ID
* ushort Length
* ushort UnencryptedLength
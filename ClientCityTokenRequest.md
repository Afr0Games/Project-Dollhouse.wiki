## Client  
  
**Description:** Sent by client when transfering to a city.  
  
**ID:** 0x67, byte  
**PacketLength:** Length of the packet, including the header (3 bytes), ushort

**UnencryptedLength:** Length of the data when decrypted, not including the packet's header, ushort  
**Username:** The name of the user's account, pascalstring  
**CityGUID:** The selected cityserver's unique ID, pascalstring  
**CharacterGUID:** Unique ID of transferring character, pascalstring  
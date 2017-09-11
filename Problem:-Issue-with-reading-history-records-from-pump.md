It seems that the compressed segments that are returned by the history-request, sometimes “misses” a byte and thereby making the decompressed bytes not valid.

For example, I have a Wireshark “recording” for an upload to Carelink;

In that “recording” I can see that all segments each returns 165 bytes (compressed section has the expected 94 bytes), but segment at index 81 only has 164 bytes (and 93 in the compressed section). Now one could think that was a mistake or bad communication with the pump. But the upload to Carelink actual produces the correct data in the Carelink portal. 

Therefore I think, the missing byte, is done on purpose. I have, off course, tried insert a byte (0-255) on all possible indexes. But no luck, which lead me to; maybe it is not just a missing byte. It could be bytes switched, deleted, inserted in a pattern only known to the pump and the Carelink portal.

Any Ideas?

## Problem statement
For reliable transmission of data, we need to detect the errors in transmission and correct them (if any).

**Problems-**
1. Error Detection-
    1. Single Parity Check.
    2. Checksum
    3. Cyclic Redundancy check
 
2. Error correction
    1. Automatic Repeat Request
    2. Forward Error Correction
   

**Variety of Use Cases**
1. Error Detection - Error detection involves checking whether any error has occurred or not. The number of error bits and the type of error does not matter.
2. Error Correction - Error correction involves ascertaining the exact number of bits that has been corrupted and the location of the corrupted bits.

**Features and Properties**

Error Detection-
1. Single Parity Check-
    1. A parity bit is appended to the data to check for the error.
    2. In the binary data we append either a '1' or '0' to make the count of 1s in the data either even or odd.
    3. If the data has some error the count of 1s will change from odd to even or even to odd.
    4. Thus we can find Detect Error.
    5. Making the count of 1s even is called as even parity.
    6. Making the count of 1s odd is called as odd parity.

2. Cyclic Redundancy check-
    1. Based on Binary Division.
    2. Redundant bits are added to the actual message.
    3. An polynomial called CRC generator is passed.
    4. Now the message is divided with the help of CRC generator.
    5. Remainder of division replaces the previously added redundant bits.
    6. This message is sent to the receiver.
    7. Receiver divides the message with the key and if the remainder is 0 then data is error free.

3. Checksum
    1. We divide message into m bits.
    2. Find their 1s complement.
    3. Obtained value is checksum.
    4. We send checksum along with the message.
    5. Receiver again divides the message into m bits.
    6. Value is added to checksum.
    7. If answer is 0 then no error else there is some error.

Error Correction:
1. Automatic Repeat Request-
    1. In this process we resend the data after a time out or in case of a lost packet to correct the errors in transmission.
    2. There are three types of ARQs-
        1. Stop and Wait ARQ
        2. Go Back N ARQ 
        3. Selective Repeat
2. Hamming code- 
    1. Given by R.W. Hamming.
    2. Generally we use 7 bit hamming code. Out of them 4 bits are data bits and 3 bits are parity bits.
    3. 2^n (where n=0 to n) are positions for parity bits.
    4. Rest is filled with data bits.
    5. Values of parity bits are filled based on data bits and type of parity.
    6. Error can be detected with help of parity bits.
    7. Also the parity bits determine the location of error.

**Constraints and Limitations**

Error Detection
1. Single Parity Check-
    1. It can only detect single-bit errors which are very rare.
    2. If two bits are interchanged, then it cannot detect the errors.
anged, then it cannot detect the errors.

    1. Multiple bit errors might result in a false positive validation of the corrupted data. 
    1. CRC is considered better than checksum.

Error Correction
1. Automatic Repeat Request-
    1. In stop and wait one had to wait for one packet to complete and also sending ack every time increases congestion.
    2. Then GBN was introduced that kept a timer and used to send 1 ack for all the packets received during that time. But if one packet is lost, the whole window size of timer had to be sent again. Thus selective repeat was introduced.
    3. Selective repeats sends ack for particular packet that was lost and not the whole window.

2. Hamming code-
    1. Only single bit errors can be detected.
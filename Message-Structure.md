# Length (byte 1) #

Example Message sent from Host (PC) to HX Stomp (click to enlarge):

[![](images/message_structure/0.png)](https://docs.google.com/spreadsheets/d/1t-e-9WkWyBmIxE2yVUaxPxGDUwx6eI_myaP3cy7rbvg/edit?usp=sharing)

Often, the first byte seems to carry length information. 0x1b = 27. As you can see, there are actually 36 bytes in the message. I saw a consistent offset of 9 bytes all over the communication (36 - 9 = 27). Thus, I guess 
the first 9 bytes are not part of this number. 

*Don't take this as a common rule. I also saw other message where the first byte does obviously not carry length information.*

# Channels (byte 5 or 7) #
Don't know if channel is the correct wording for this, but I found that there are three different communication paths, namely 0x1, 0x2 and 0x80. In USB there is something similar called "endpoint" but here, all three channels use the same USB-endpoint. When messages are sent to the device (HX Stomp) the 5th byte defines the channel. A reply from the device defines the channel in byte no 7. 

[![](images/message_structure/1.png)](https://docs.google.com/spreadsheets/d/16mkTzveSs2vw4sQkTSEvrrIRGAVwGPAvaq6VSLzRxxo/edit?usp=sharing)

As you can imagine I spent quite some time looking on those numbers. Personally, I found it hard to see the different channels just by the channel number. Thus, I implemented a python script that makes the nice color background in the sheets:

* 0x1 (green),
* 0x2 (pink),
* 0x80 (yellow)


## Packet Number (byte 10) ##
During data transfer, each channel uses a subsequent packet number in most of the messages. The packet number is stored in byte 10, it's range is 0x00 ... 0xff. After a message with packet number 0xff was sent the counter is reset to 0x00. 

Here are some examples of sub-sequent messages from Host (PC) to the Device (HX Stomp):

```
#!python

0x8, 0x0, 0x0, 0x18, 0x80, 0x10, 0xed, 0x3, 0x0, **0xd**, 0x0, 0x10, 0xc0, 0xcb, 0x2, 0x0
0x1b, 0x0, 0x0, 0x18, 0x80, 0x10, 0xed, 0x3, 0x0, **0xe**, 0x0, 0x4, 0xc0, 0xcb, 0x2, 0x0, 0x1, 0x0, 0x6, 0x0, 0xb, 0x0, 0x0, 0x0, 0x83, 0x66, 0xcd, 0x4, 0xe3, 0x64, 0x2d, 0x65, 0x81, 0x62, 0x3, 0x0
0x19, 0x0, 0x0, 0x18, 0x80, 0x10, 0xed, 0x3, 0x0, **0xf**, 0x0, 0xc, 0x33, 0xcc, 0x2, 0x0, 0x1, 0x0, 0x6, 0x0, 0x9, 0x0, 0x0, 0x0, 0x83, 0x66, 0xcd, 0x4, 0xe4, 0x64, 0x17, 0x65, 0xc0, 0x0, 0x0, 0x0
0x19, 0x0, 0x0, 0x18, 0x80, 0x10, 0xed, 0x3, 0x0, **0x10**, 0x0, 0xc, 0x66, 0xcc, 0x2, 0x0, 0x1, 0x0, 0x6, 0x0, 0x9, 0x0, 0x0, 0x0, 0x83, 0x66, 0xcd, 0x4, 0xe5, 0x64, 0x16, 0x65, 0xc0, 0x0, 0x0, 0x0
```


There is also the same packet number if the device sends information. The current implementation does not check if the device sends continuous message numbers but if the number is not properly while sending information to the device, it will stop communicating.

# Bulk Transfers (byte 2) #

When larger data-streams are transferred, more than one data packet is necessary. For this, byte number 2 signals if the current data packet is the last for this request (0x0) or if other data will follow in remaining packets (0x1). 

As an example, see the following communication for retrieving the current preset from the Device (HX Stomp). The data lines starting on the left border are Host => Device (HX Edit => HX Stomp). The intended lines are the responses from the Device (HX Stomp to HX Edit).

Here, after handshaking is done, the first line starting with 0x19 asks for the current preset. The Device starts replying with a large data packet. According to the 2nd byte (0x1) there is more data to come for the current request.
To let the Device (HX Stomp) know that we successfully received the last data packet we send a small message (line 3) as acknowledgment. This procedure repeats until the last data data packet (see 0xba, **0x0**, 0x0, 0x18, 0xed, ...) for the current preset arrives. Even if we also acknowledge the last data transfer we know that this was the last message for the request. Thus it is time to parse preset data.

[CLICK TO SWITCH TO GOOGLE SHEET]
[![](images/message_structure/2.png)](https://docs.google.com/spreadsheets/d/1-8zQO6Z6925EXRCRpxz9_Ookuod1-DbMflkNMt05cC0/edit?usp=sharing)

# Understanding data containing Preset Information

## Reading Slots and Slot-parameters

## Reading Switches Labels, Custom-labels and LED-Colors

## Reading Switches Control-functions

The section begins with the predefined byte-sequence 0x02, 0x82. Next, there are two sub-sections `009d` and `019d`. The idea is similar to other parts of preset data. The 'd' tells us, that there are `0x0d` (=13) subelements to expect. These subs belong to Switch 1-5, Instant 1-6, Pedal 1 and Pedal 2.

It seems that section `009d` only holds information about the function itself. Somehow redundant, section `019d` uses its first parameter to store this information again. The table at the end of this sub-chapter shows all functions available in my personal presets. There might be more features such as Looper and so on. All other parameters in section `019d` simply hold the parameters also shown in the UI such as Midi-Channel, CC-Value, Dim-Value, Lit-Value, Latching Type (in case of Midi CC command).

<code>
0282 	(Section begin)

009d 			<- the 'd' in 0x9d shows: 13 Values to come 
	d1 00 12 	<- last parameter (0x012 here): Function of instant/switch/pedal (see table below)
	d1 00 00
	d1 00 00
	d1 00 00
	d1 00 00
	d1 00 00
	d1 00 02
	d1 00 0e
	d1 00 05
	d1 00 0f
	d1 00 05
	d1 00 00
	d1 00 00
	
019d
  97cc12cc04cc45cc00cc00cc00cc00 Instant 1
  97cc00cc00cc00cc00cc00cc00cc00 Instant 2
  97cc00cc00cc00cc00cc00cc00cc00 Instant 3
  97cc00cc00cc00cc00cc00cc00cc00 Instant 4
  97cc00cc00cc00cc00cc00cc00cc00 Instant 5
  97cc00cc00cc00cc00cc00cc00cc00 Instant 6
  97cc02cc04cc1ccc7fcc00cc00cc7f FS 1
  97cc0ecc03cc00cc00cc00cc00cc00 FS 2
   97cc05cc04cc0bcc7fcc01cc00cc00 FS 3
   97cc0fcc00cc01cc00cc00cc00cc00 FS 4
   97cc05cc04cc09cc7fcc01cc00cc00 FS 5
   97cc00cc00cc00cc00cc00cc00cc00 Pedal 1
   97cc00cc00cc00cc00cc00cc00cc00 Pedal 2

 058f 	(Next section)
</code>

| NO   | COMMAND   |
|------|-----------|
| 0x12 | Midi CC   |
| 0x13 | Bank PC   |
| 0x14 | MMC       |
| 0x0d | Hotkey    |
| 0x02 | CC Toggle |
| 0x0e | Preset    |
| 0x05 | Note On   |
| 0x0f | Snapshot  |

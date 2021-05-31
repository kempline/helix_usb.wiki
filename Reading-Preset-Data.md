# Reading/Parsing/Understanding Preset Data

As explained [here](https://bitbucket.org/heikozebresel/helix_usb/wiki/Modes), it is possible to retrieve the current preset data from the Device. An example of a complete screenshot (without any acknowledgement replies from the Host) may look like this:

[![0_preset_data_table.png](https://bitbucket.org/repo/LXz7y4E/images/1738510654-0_preset_data_table.png)](Link URL)

## Removing unnecessary communication information

Once we received all the data information the first 16 bytes (bold in the screen-shot above) from all retrieved packets are removed. It seems that they just carry communication information rather than preset data but this assumption can be wrong!

After concatenating all the data information we receive a data chunk like this:
(Click to enlarge)
[![1_preset_data.png](https://bitbucket.org/repo/LXz7y4E/images/2761511781-1_preset_data.png)](https://drive.google.com/file/d/1bkibbSmXwKqzJopFn3N9S6kwJfuvC5JE/view?usp=sharing)

## Converting the data representation for Hex editors

To get a better "view" on the data, it can usually be opened in a hex editor (during the development [Hex Fiend](https://hexfiend.com/) was mainly used). Because Hex Fiend doesn't like the format above, conversion to another representation is necessary. The goal is to convert "0x0, 0x0, 0xf6, 0x0, 0x1, 0xd, 0x0, 0x0, 0x83" to "0000f600010d000083" which can be achieved with the little helper script ./utils/formatter.py - here's what it does:

- Reading data from command line, e.g. 0x0, 0x0, 0xf6, 0x0, 0x1, 0xd, 0x0, 0x0, 0x83
- convert to other representation: 0000f600010d000083
- Output new representation to stdout

Example usage:

```
#!python
python formatter.py "0x0, 0x0, 0xf6, 0x0, 0x1, 0xd, 0x0, 0x0, 0x83"
0000f600010d000083

```

Running the script with the preset data printed above the output is (click to enlarge):

[![2_preset_data_hex_fiend.png](https://bitbucket.org/repo/LXz7y4E/images/3789685234-2_preset_data_hex_fiend.png)](https://drive.google.com/file/d/15ujyVUdpG833NHxwy-OZQ9SEkAkHOBlk/view?usp=sharing)

This can be pasted into Hex Fiend - here's how it looks like:

![Screenshot 2021-05-27 at 09.25.43.png](https://bitbucket.org/repo/LXz7y4E/images/575122534-Screenshot%202021-05-27%20at%2009.25.43.png)

## On a first glance

After spending some time looking on the data, it is obvious, that there are a couple of human-readable strings on the right side, e.g. 

1. l6-helix
1. v2.92-565-g021787c
1. Snapshot
1. MORPH
1. CC Toggle
1. BndHlp
1. UK Wah 846
1. SNAPSHOT 1
1. SNAPSHOT 2
1. SNAPSHOT 3

and maybe more. 

*MORPH*, *CC Toggle* and *BndHlp* are the labels for the foot switches. *MORPH* and *BndHlp* are custom labels, *CC Toggle* given by HX Edit. *UK Wah 846* is _not_ the preset name! Maybe it was just the effect shown on the HX Stomp's display when the preset data was captured. *SNAPSHOT 1*, *SNAPSHOT 2* and *SNAPSHOT 3* are obviously the snapshot names.

It can also be observed, that there are three sections "looking similar" - the bytes range from:

1. 1612 - 1924
1. 2080 - 2392
1. 2600 - 2912

Those sections contain the snapshot parameters.

Given that there is snapshot data, it can be assumed that the remaining data contains the effects, amps and cabs being used in the preset. 

## Slot separation

It seems there is a separator "0x82, 0x13", but it occurs many more times than expected. Here's the debugger's output after splitting the preset data at "0x82, 0x13".

![splittined_slots.png](https://bitbucket.org/repo/LXz7y4E/images/878394263-splittined_slots.png)

After some comparison with the values shown on the HX Stomp, it became clear, that the slot number 3 is the input slot of the *upper* sound pipeline. The following 8 entries represent the slots that can be assigned on the HX Stomp or HX Edit. The next slot (number 10) is the Output of the *upper* sound pipeline, slot 11 the Input of the *lower* sound pipeline. Following, again 8 slots that can be assigned by the user before the 20th slot represents the Output section of the *lower* sound pipeline.

**The remaining pieces may still contain useful data but at this point the data is not used.**

After removing the "unused" slots the debugger shows:

![slots0-19.png](https://bitbucket.org/repo/LXz7y4E/images/2321588569-slots0-19.png)

## Empty slots

Comparing the slot's data to the preset on the HX Stomp, it was obvious, how empty slots can be identified: "0x08, 0x14, 0xc0" (=0814c0). 

## Non-empty slots

Other modules have different structures, most probably because of the different number of parameters they have. Besides Empty Slots", the following different slot-types could be identified:

* Standard Slot
* Cabs Dual Slot
* Amp Cab Slot

Each slot needs a different way of parsing the data. Sometimes they have different splitters or they simply carry more/less information than others. 

In general, parameters can be read as follows: Depending on the type of parameter there are different separators. 

### Reading the module ID

In a **standard module** (all effects, Amps, Preamps - but not Amps+Cabs or Dual Cab presets) the module ID can be found between index 16 and the sequence "1aff09". 

For example, take slot 5 from the data above (Brit2204 Amp):

"061485188317c2190a**1aff09**110ac30b83020c030c049cca3f07ae14ca3d8f5c30ca3f000000ca3f4cccccca3f4cccccca3f400000ca3eccccccca3d23d700ca3f000000ca3f000000ca3e800000ca3f0000000c83020003000490"

Thus, the ID of the *Brit2204* Amp is '**0a**'

For the remaining modules it is necessary to find the IDs as follows:

* Amp+Cab: Bettwen index 16 and '09120ac3'
* Dual-Cab:  Bettwen index 16 and '09100ac'

Please note that further parsing of the two latter modules is necessary - it is documented in the source-code. 

### Slot's On/Off state

The on/off state of a standard module is stored at the calculated index of "1aff09", incremented by 11. A value of 3 is transmitted if the slot is on, otherwise a value of 2. 

Following the example data above, the Amp model is On:
"061485188317c2190a1aff09110ac**3**0b83020c030c049cca3f07ae14ca3d8f5c30ca3f000000ca3f4cccccca3f4cccccca3f400000ca3eccccccca3d23d700ca3f000000ca3f000000ca3e800000ca3f0000000c83020003000490"

### Reading parameters

Parameters for a standard module can be found between the calculated index of "1aff09", incremented by 28 and the end-tag of a standard module, which is "0c83020003000490". For other modules, the procedure is a little bit different but follows the same idea. Please refer to the source code if you want to learn how parameters are being parsed there.

Continuing with a standard module the parameter portion is located here:
"061485188317c2190a1aff09110ac30b83020c030c049c**ca3f07ae14ca3d8f5c30ca3f000000ca3f4cccccca3f4cccccca3f400000ca3eccccccca3d23d700ca3f000000ca3f000000ca3e800000ca3f000000**0c83020003000490"

All values for this module are transferred using the IEEE754 format, which is explained underneath.

### Floating Point values (IEEE754)

For example, a simple float value (E.g. for Amp-Gain) is represented by [IEEE754 floating point representation](https://en.wikipedia.org/wiki/IEEE_754) . The separator for those values is **ca**. Example for the Brit2204 preset:

* ca3f07ae14
* ca3d8f5c30
* ca3f000000
* ca3f4ccccc
* ca3f4ccccc
* ca3f400000
* ca3ecccccc
* ca3d23d700
* ca3f000000
* ca3f000000
* ca3e800000
* ca3f000000

We have 12 IEEE754 values here: Without **ca** as splitter, we see four bytes represent the actual value.

There is a python script which can be used to convert those values into a human readable floating point representation (again, in the utils sub-folder). Just call the following command

```
#!python

python ieee754_convert.py 3f07ae14
3f07ae14 => 0.53

```
If this is done for all values:

* 3f07ae14 => 0.53
* 3d8f5c30 => 0.07
* 3f000000 => 0.5
* 3f4ccccc => 0.8
* 3f4ccccc => 0.8
* 3f400000 => 0.75
* 3ecccccc => 0.4
* 3d23d700 => 0.04
* 3f000000 => 0.5
* 3f000000 => 0.5
* 3e800000 => 0.25
* 3f000000 => 0.5

And of course, those are (almost) the values displayed on the HX Stomp. Most of them need to be multiplied by 10, e.g. the first parameter defines the Amp's Gain - it is not 0.53 but 5.3.

### Integer values ###

If there is no special separator (like 'ca' for IEEE 754 values), the upcoming byte can be interpreted simply as integer value. Often, this integer is an index for a setting, e.g. if there is a selection of 10 different values.

### Options ###

Options are comparable to a checkbox, they are either On or Off, A or B. I found, that if a parameter value starts with 'c2', the first option is selected, whereas a value of 'c3' is transmitted, if the other option is selected.
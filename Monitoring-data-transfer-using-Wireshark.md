## Capturing Data ##

[Wireshark](https://www.wireshark.org/) is a nice tool to sniff/capture data exchanged over computer networks. It can also be used to monitor data transfers between USB devices. Even though Wireshark is available for all common operating systems, it was difficult to get USB port sniffing running on macOS. Thus, a Windows machine was used for this task.

**Apologies for the Windows screenshots: The operating system was configured with German language - but you should get the main idea.**

After installation, simply connect the HX Stomp to the computer, start HX Edit and Wireshark. 

Wireshark shows a list with ports it can monitor. Select *USBPcap1* as shown below.

![0_1_start_wireshark_and_hx_edit.png](https://bitbucket.org/repo/LXz7y4E/images/858665982-0_1_start_wireshark_and_hx_edit.png)

To start capturing, click the shark fin symbol (most left in the toolbar). You should see many (many!) packages even if you don't do anything in HX Edit. This is because we already capture audio data which is constantly transferred via USB.

Now, do whatever you want to learn from the communication between HX Edit and HX Stomp, e.g. switch presets or change slot configurations. At the end, stop the capturing process using the Stop button in the toolbar.

![0_2_start_capture.png](https://bitbucket.org/repo/LXz7y4E/images/2711735074-0_2_start_capture.png)

Save the captured data as Wireshark's **.pcapng* file.

![0_3_save_data.png](https://bitbucket.org/repo/LXz7y4E/images/1955055643-0_3_save_data.png)

## Export data to a simple text file ##

Wireshark captured all the data being transferred between the devices. Since we are not interested in the audio data or all the overhead data introduced by the USB protocol, we need to filter the big amount of data. For this, we first have to find the Source and Destination ports that were used for non-audio-purposes during capturing. It seems that they change whenever the HX Stomp is plugged/unplugged from the computer. 

As shown in the screenshot, we first expand the section *USB URB* in the bottom section of Wireshark's user interface. Thus, we can see to which USB Endpoint data was sent. We are interested in data sent to Endpoint 0x81, so we simply walk through the packets until we find the first occurrence of endpoint 0x81. 

From the Source and/or Destination column (upper list view in Wireshark's UI) we can now tell that port 1.3.1 was used for the data transfer in this session (again: it usually changes once HX Stomp is plugged/unplugged from the computer). 

To get rid of all the other packets (carrying audio samples) we apply a filter in Wireshark, so we get only data for port 1.3.1. The filter syntax in Wireshark is:


```
#!

usb.dst=="1.3.1" || usb.src=="1.3.1"
```


NOTE: The quotes are important!

![5_optional_set_filter.png](https://bitbucket.org/repo/LXz7y4E/images/1816568214-5_optional_set_filter.png)

Again, make sure to collapse the *USB URB* section before exporting to a text file. Otherwise the data shown in that section won't be exported and the information is important for the subsequent steps.

![2_collapse_USB_URB.png](https://bitbucket.org/repo/LXz7y4E/images/1148343478-2_collapse_USB_URB.png)

Go to File->Export Packet Dissections->As Plain Text...

![3_start_export.png](https://bitbucket.org/repo/LXz7y4E/images/938587142-3_start_export.png)

Tick the "Bytes" checkbox, provide a name and click "Save"

![4_settings_in_export.png](https://bitbucket.org/repo/LXz7y4E/images/4116509954-4_settings_in_export.png)

## Converting Wireshark dump to Excel sheet ##

The Wireshark dump can be opened in a text editor. 

(Click to enlarge)
[![Link Text](https://bitbucket.org/repo/LXz7y4E/images/1453375543-example_wireshark_dump.png)](https://drive.google.com/file/d/1kCMgOI-Sest4Lrbztd6vXElbFLu2lq0h/view?usp=sharing)

Unfortunately, it is not useful in the form it is. Thus, there is another utility converting the text file to an Excel sheet. The script can be found at ./utils/packetdump_parser.py. It does a couple of different things that are documented in the source code. Most important features:

* Removing all USB protocol data not important for the communication between HX Edit and HX Stomp.
* Splittet data portions get accumulated. Split might be necessary due to USB policies.
* Color highlighting for better readability of communication thru different *channels*.

After applying the script the data looks like this:
![Screenshot 2021-05-26 at 18.58.00.png](https://bitbucket.org/repo/LXz7y4E/images/2280681873-Screenshot%202021-05-26%20at%2018.58.00.png)
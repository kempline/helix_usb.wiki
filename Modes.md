# The state pattern

Over the years, I worked on different projects where the software is typically in different states. I found the [State Pattern](https://en.wikipedia.org/wiki/State_pattern) to be very useful so it was obvious that I will use it in this project as well. Currently, the following states are implemented. 

## connect ##
This mode tries to pair with the HX Stomp. I don't understand what's going on in detail but one time I tried, to change the order of the calls in this mode and the Device refused talking to me. So, I assume the order of the calls is important. I also played with delays between sending the messages but that didn't seem to have much effect.

(click to switch to full sheet)
[![Screenshot 2021-05-26 at 18.58.00.png](https://bitbucket.org/repo/LXz7y4E/images/3182465962-Screenshot%202021-05-26%20at%2018.58.00.png)](https://docs.google.com/spreadsheets/d/1e7ZrbxbNIihhuzae8NWTQXSqVGUMg33lCFbfsmQY4cY/edit?usp=sharing)


## reconfigure_x1 ##

Just a ruff guess: This is a reset of channel 0x1. If this is not done right after the connect/handshaking mode the Device will not talk to us.

[![Screenshot 2021-05-26 at 19.08.39.png](https://bitbucket.org/repo/LXz7y4E/images/2989163623-Screenshot%202021-05-26%20at%2019.08.39.png)](https://docs.google.com/spreadsheets/d/1OGpKk00z5MQQuNB-n-r2r55Zo-chHSveI63DL3UAhLI/edit?usp=sharing)

## request_preset_name ##

After reconfiguration of channel 0x1, HX Edit requests the current preset's name. This is how the request and the answer look like. In this example, the preset name is "Acoustic" coded in the bytes: 0x41, 0x63, 0x6f, 0x75, 0x73, 0x74, 0x69, 0x63. 

(click to switch to Google sheet)
[![Link Text](https://bitbucket.org/repo/LXz7y4E/images/1092895765-Screenshot%202021-05-26%20at%2019.57.16.png)](https://docs.google.com/spreadsheets/d/1mV8vMT5JL2fJTM6ZuBY0QnyKOOMPaHAbX0J7ueF2yuc/edit?usp=sharing)

## request_preset ##

Right after requesting the preset name HX Edit is going to request the current preset. This is how it looks like:

(click to switch to Google sheet)
[![Link Text](https://bitbucket.org/repo/LXz7y4E/images/2856111722-request_preset.png)](https://docs.google.com/spreadsheets/d/1-8zQO6Z6925EXRCRpxz9_Ookuod1-DbMflkNMt05cC0/edit?usp=sharing)

## request_preset_names ##

As a last step if the initial initialisation process, HX Stomps requests all preset names in order to fill the list-view in the left user interface.

[![request_presets.png](https://bitbucket.org/repo/LXz7y4E/images/4217747168-request_presets.png)](https://docs.google.com/spreadsheets/d/1czwkfeaRJrFy_BA2Rb2uY-jgaCK4UscHJ3oZ-OJUWQI/edit?usp=sharing)

## standard ##

The software enters this mode once all data is requested and retrieved from the Device (HX Stomp). On purpose, the software leaves the mode to another state, eg. if the HX Stomp signals, that a module (slot) has changes. In such situation, it switches to the request_preset state to gather the complete preset from the Device. This behaviour is similar to what HX Edit does. The important part for switching the modes is implemented in helix_usb.py


```
#!python

	def switch_mode(self, mode_name="Standard"):
		if self.active_mode is not None:
			self.active_mode.shutdown()

		if mode_name == "Standard":
			'''
			self.connected = False
			self.reconfigured_x1 = False
			self.got_preset_name = False
			self.got_preset = False
			self.got_preset_names = False
			'''
			if self.connected is False:
				self.active_mode = Connect(self)
				self.active_mode.start()
			elif self.connected is True and self.reconfigured_x1 is False:
				self.active_mode = ReconfigureX1(self)
				self.active_mode.start()
			elif self.reconfigured_x1 is True and self.got_preset_name is False:
				self.active_mode = RequestPresetName(self)
				self.active_mode.start()
			elif self.got_preset_name is True and self.got_preset is False:
				self.active_mode = RequestPreset(self)
				self.active_mode.start()
			elif self.got_preset is True and self.got_preset_names is False:
				self.active_mode = RequestPresetNames(self)
				self.active_mode.start()
			else:
				self.active_mode = Standard(self, name="standard")
				self.active_mode.start()
		elif mode_name == "Connect":
			self.active_mode = Connect(self)
			self.active_mode.start()
		elif mode_name == "ReconfigureX1":
			self.active_mode = ReconfigureX1(self)
			self.active_mode.start()
		elif mode_name == "RequestPreset":
			self.active_mode = RequestPreset(self)
			self.active_mode.start()
		elif mode_name == "RequestPresetNames":
			self.active_mode = RequestPresetNames(self)
			self.active_mode.start()
		elif mode_name == "RequestPresetName":
			self.active_mode = RequestPresetName(self)
			self.active_mode.start()
		elif mode_name == "Standard":
			self.active_mode = Standard(self, name="standard")
			self.active_mode.start()
		else:
			log.error('Unknown mode: ' + mode_name)
```
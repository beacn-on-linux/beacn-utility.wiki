Setting up a Linux native dual PC setup with the BEACN Studio requires a little bit of work, but is perfectly achievable. This guide will detail all the steps required. This guide assumes you're running a recent Linux distribution such as Fedora, CachyOS, Arch, or an Ubuntu 26.04 derivative. Older distributions may require additional work, not covered here.

*Note*: Before continuing, you **MUST** follow [this guide](https://github.com/beacn-on-linux/beacn-utility/wiki/Beacn-Studio-Link-Configuration) on both your Gaming PC and your Streaming PC to prepare them to send and receive audio over the hardware link channels.

## Gaming PC
Plug the BEACN Studio USB1 port into your gaming PC. Linux should automatically identify and present the audio channels automatically (if you're not using KDE, a tool like `pwvucontrol` will help):


<img width="365" height="300" alt="image" src="https://github.com/user-attachments/assets/44e0ba5c-16b3-4c44-b26b-c62845fd8f65" />
<img width="204" height="300" alt="image" src="https://github.com/user-attachments/assets/fc1b934c-3225-4cff-8f7f-b2b40b898e17" />



If you are only seeing the Mic and Headphones, change the profile in your audio device manager to 'Beacn Studio with Link':

<img width="434" height="215" alt="image" src="https://github.com/user-attachments/assets/65699e60-6f7e-4cb2-a787-2420e69b3c25" />
<img width="338" height="215" alt="image" src="https://github.com/user-attachments/assets/7009499a-80cc-41f8-8cd6-e1b45e7727b6" />


### Installing the Beacn Utility

Install the Beacn Utility using the [automated installation](https://github.com/beacn-on-linux/beacn-utility#installation) method, once complete launch it from your Applications Menu. This app can be used to configure your BEACN Studio's microphone, as well as run a Mix or Mix Create if available. For now, under the Studio Settings (gear), make sure PC2 Compliancy Mode is turned off.

<img width="219" height="77" alt="image" src="https://github.com/user-attachments/assets/07ad8441-f6a6-46ab-bd60-f25fee2c682c" />

### Installing Pipeweaver

Pipeweaver is a mixer which provides application routing and audio handling under Linux. It's designed to be similar to the BEACN Mixer but does have some behaviours which are unique. Firstly, install it using the [automated installation](https://github.com/pipeweaver/pipeweaver/#automatic-installation) method, once complete you can launch it from your Applications Menu.

#### Initial Setup

The first thing we need to do is attach our Studio to the Audio Tree, and correctly configure the Defaults. On the Microphone Source flashing icon, select the Beacn Studio Mic, then on Headphones select the Beacn Studio Headphones:

<img width="535" height="506" alt="image" src="https://github.com/user-attachments/assets/2e904a8e-c8db-4bdf-9138-47fde0ac9f37" />
<img width="466" height="506" alt="image" src="https://github.com/user-attachments/assets/34735ec7-5916-4143-b179-77043beb6396" />

Then on the lower half 'Applications' tab, change the default devices to be Pipeweaver System, and Pipeweaver Chat Mic:

<img width="432" height="200" alt="image" src="https://github.com/user-attachments/assets/d21097bf-6ef7-4ccc-9f95-0ac6dd2b5729" />

#### Basic Channel Setup
Before we continue lets add a couple more Source channels. Click the + in the top right of the 'Sources' box and 'Add Virtual Device', give it a name (such as Discord, Chat, Music, Game, etc.) and hit OK. The channel will appear in the Sources list and on the Routing tab in the lower half. Rinse and repeat for as many sources as you may need. 

On the Target side, click the + and 'Add Physical Device'. This will be our audience mix that we're going to send to the Streaming PC, so give it a name (such as 'Stream Mix', 'Audience Mix', etc) and hit Ok. Once created it'll have a flashing yellow light over the menu button, give it a click and select 'Beacn Studio Link 1'.

So long as you've not gone too crazy, you should end up with something that looks a little like this:

<img width="1566" height="916" alt="image" src="https://github.com/user-attachments/assets/b147e5ad-f43b-43d9-a861-9a2628e28d21" />

#### Routing
Routing is pretty common across all applications of this type, so I wont spend too much time on it here. We have some channels, so need to send them to the right place. In the case of the above example, everything except Mic Monitoring should go to the Headphones, and everything should go to the Audience Mix. If you want a VOD track, you could add a second Physical Target, attach Studio Link 2 to it, and route it like this:

<img width="756" height="217" alt="image" src="https://github.com/user-attachments/assets/a54cea80-e9ca-4e4e-b4c3-d9a27f9285e6" />


If you want your audience to hear things at a different volume to your headphones, you can switch the target from A to B at the bottom, and the channels will follow the orange sliders.

If you have a Mix Create and the Beacn Utility is running, it should behave as it would on Windows, presenting all the channels, and supporting various Mute configurations.



## Streaming PC

Setting up on the Streaming PC is incredibly straight forwards. For the most part, you just plug it in and go, no software, no drivers. In OBS you need to configure the Link we created previously, but that's it. So open OBS, File -> Settings, then the Audio tab:

Disable all Global Audio Devices, then under 'Mic/Auxiliary Audio' select `BEACN Studio Link Link 1`, and that's it. The audio being sent to the 'Audience Mix' channel from the Gaming PC will now be received on the Streaming PC. If you want to add the VOD, you can add another Mic/Auxiliary channel (As above, I've done this with Link 2), then configure that as the twitch VOD channel.


# Advanced
#### Audio loopback from Streaming PC
Imagine you're in a situation where you'd like to use Discord on the Streaming PC, rather than the gaming PC. This would mean sending the Chat Mic to the Streaming PC, as well as receiving and routing discord audio. Fortunately, this is all quite simple.

On the 'Chat Mic' target, click the menu button, and under '*Duplicate Output To:*' select an unused Beacn Link channel. In my case `Beacn Studio Link 1` is 'Audience Mix' `Beacn Studio Link 2`' is 'VOD', so I'll select `Beacn Studio Link 3`. Once clicked, the Streaming PC will immediately start receiving Mic audio on it's own Link 3 channel.

On the 'Sources' panel, Click the + and 'Add Physical Device', call it `Discord In` or something similar, then hit Ok. In the Drop Down, select `BEACN Studio Link 3` (it technically doesn't have to be 3, but it's easier for consistency), and we'll now be receiving audio from the Streaming PC over Link Channel 3.

In the Router, make sure you route the Link In, so you can hear it on your Headphones, and so that it's sent to the Stream for your audience

When done, your routing should look a little like this (I've removed my original Discord channel, and replaced it with Discord In):
<img width="764" height="231" alt="image" src="https://github.com/user-attachments/assets/d9c9ac65-0465-426a-b833-3e486fd3bbd8" />


Then on the Streaming PC, connect Discord up to the Link channels we defined previously:

<img width="740" height="163" alt="image" src="https://github.com/user-attachments/assets/e3a847d6-3876-4da8-9cb7-8b33abdcbdc9" />

And that's it. Discord audio travels between the gaming and Streaming PC, but routing and volume is managed in Pipeweaver.
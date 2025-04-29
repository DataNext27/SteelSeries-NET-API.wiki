Here you'll find everything related to Sonar.  
It is separated in multiple categories, same as in code.  
  
# Mode
Mode refers to the two modes available on Sonar, the Classic and the Streamer mode
### Enums
They have their own enums ([Mode](#mode-1)):
```csharp
public enum Mode
{
    CLASSIC,
    STREAMER
}
```
### Methods
To get the currently used mode
```csharp
Mode Get();
```
To change the mode to a new one
```csharp
void Set(Mode);
```
> **Associated API Route**  
> `/mode`

# VolumeSettings
VolumeSettings regroups the volume and mute management for each Channels and Mixes.
### Methods
To get the volume of a [Channel](#channel) or a [Mix](#mix)
```csharp
double GetVolume(Channel);
double GetVolume(Channel, Mix);
```
To get the mute state of a Channel or a Mix
```csharp
bool GetMute(Channel);
bool GetMute(Channel, Mix);
```
To change the volume of a Channel or a Mix
```csharp
void SetVolume(double, Channel);
void SetVolume(double, Channel, Mix);
```
To mute or unmute a Channel or a Mix (true = mute, false = unmute);
```csharp
void SetMute(bool, Channel);
void SetMute(bool, Channel, Mix);
```
> **Associated API Route**  
> `/volumeSettings/classic` `/volumeSettings/streamer`

# ChatMix
ChatMix is the slider under the Game and Chat Channels.  
It can be active or inactive. It is active when the same Playback Device is set to Game and Chat channels.  
(active = true, inactive = false)  
### Methods
To get the current balance of ChatMix
```csharp
double GetBalance();
```
To get the current state of ChatMix
```csharp
bool GetState();
```
To change the balance of ChatMix (only works when ChatMix is active)
```csharp
void SetBalance(double balance);
```
> **Associated API Route**  
> `/chatMix`

# Configurations
Configurations _(or Audio Configurations)_ are the preset settings you can use for each channels.
### Record
They have their special object :  
```csharp
public record SonarAudioConfiguration(string Id, string Name, Channel AssociatedChannel);
```
* `Id` : String | The id of the Config
* `Name` : String | The name of the Config
* `AssociatedChannel` : [Enums](#enums-2) [Channel](#channel) | The Channel where the Config is usable
### Methods
To get all existing Configs
```csharp
IEnumerable<SonarAudioConfiguration> GetAllAudioConfigurations();
```
To get all Configs of a Channel or the one currently in use
```csharp
IEnumerable<SonarAudioConfiguration> GetAudioConfigurations(Channel);
SonarAudioConfiguration GetSelectedAudioConfiguration(Channel);
```
To get an audio config from its ID
```csharp
SonarAudioConfiguration GetAudioConfiguration(string configId);
```
To change the selected config of a channel. A config is designed for one channel, so just giving the ID is sufficient to find the channel.
```csharp
void SetConfig(string configId);
void SetConfig(SonarAudioConfiguration);
void SetConfigByName(Channel, string name);
```
> **Associated API Route**  
> `/configs` `/configs/selected`

# Playback Devices
Playback Devices _(or redirection devices)_ are Windows devices that Sonar outputs the sound to.  
This is the playback device of my Chat Channel  
![image](https://github.com/user-attachments/assets/a4c7519a-c852-4229-b743-d576fc4647bf)

### Record
They have their special object :  
```csharp
public record PlaybackDevice(string Id, string Name, DataFlow DataFlow, List<Tuple<Channel, Mode>> Channels, List<Mix> Mixes);
```
* `Id` : String | The id of the Windows device
* `Name` : String | The name of the Windows device
* `DataFlow` : [Enums](#enums-2) [DataFlow](#dataflow) | The direction of the data flow (Input or Output)
* `Channels` : [Enums](#enums-2) [Channel](#channel) [Mode](#mode-1) | The [channels](#channel) it is used on (also contains the streamer mode mic, that's why it is a tuple containing the [Channel](#channel) and the [Mode](#mode-1))
* `Mixes` : [Enums](#enums-2) [Mix](#mix) | The [mixes](#mix) channels it is used on

### Methods
To retrieve all the playback devices usable
```csharp
IEnumerable<PlaybackDevice> GetAllPlaybackDevices();
```
To retrieve all usable playback devices depending on their DataFlow
```csharp
IEnumerable<PlaybackDevice> GetOutputPlaybackDevices();
IEnumerable<PlaybackDevice> GetInputPlaybackDevices();
```
To retrieve the playback device of a Channel
```csharp
PlaybackDevice GetPlaybackDevice(Channel);
PlaybackDevice GetPlaybackDevice(Channel, Mode);
PlaybackDevice GetPlaybackDevice(Mix);
```
To retrieve a playback device from its id:
```csharp
PlaybackDevice GetPlaybackDevice(string deviceId);
```
  
To change the playback device of a Channel
```csharp
void SetPlaybackDevice(PlaybackDevice, Channel);
void SetPlaybackDevice(PlaybackDevice, Channel, Mode);
void SetPlaybackDevice(PlaybackDevice, Mix mix);
void SetPlaybackDevice(string deviceId, Channel);
void SetPlaybackDevice(string deviceId, Channel, Mode);
void SetPlaybackDevice(string deviceId, Mix);
```
> **Associated API Route**  
> `/audioDevices` `/classicRedirections` `/streamRedirections`

# Routed Processes
Routed Processes are audio processes that output their audio to a Sonar Channel.  
This is the Youtube Music app routed to the Media Channel  
![image](https://github.com/user-attachments/assets/62a9e1b2-e60c-4479-b5b3-25e74fe81d52)  
  
A Routed Process has a state, it can be either _Active_, _Inactive_, or _Expired_.  
It's possible that an Audio Process is routed to multiple Channels, but it is always active only on one of them.  
e.g. : Let's admit we routed Chrome to Game, the Aux by mistake and then Media to correct ourself. We would have : 
Channel | Routed Processes | State
--- | --- | ---
Game | Chrome | Inactive
Media | Chrome | Active
Aux | Chrome | Inactive  
  
Notice there is not the Chat Channel, because we didn't route chrome to Chat at least once.  
So each channel has an instance of a routed process but it is only active in one.  
  
**There is one exception to this! : The Mic Channel**  
One routed process, can be active at the same time in the Mic Channel and in any other Channel.  
e.g. : Let's take Discord as an example and let's admit you are connected to a discord channel :  
Channel | Routed Processes | State
--- | --- | ---
Game | Chrome, Discord | Inactive, Incative
Chat | Discord | Active
Media | Chrome | Active
Aux | Chrome | Inactive
Mic | Discord | Active  
  
Discord is an audio process that needs an Input and an Output, that's why the routed process can be active in 2 different Channels.
### Record
They have their special object :  
```csharp
public record RoutedProcess(int ProcessId, string ProcessName, string DisplayName, RoutedProcessState State, Channel Channel, string ProcessPath);
```
* `ProcessId` : String | The id of the audio process
* `ProcessName` : String | The name of the audio process (e.g. "steam.exe")
* `DisplayName` : String | The friendly name of the audio process (e.g. "Steam")
* `State` : [Enums](#enums-2) [RoutedProcessState](#routedprocessstate) | The state of the routed process on this Channel
* `Channel` : [Enums](#enums-2) [Channel](#channel) | The Channel of the routed process
* `ProcessPath` : String | The location of the exe of the routed process
### Methods
To retrieve all the Routed Processes or all the active routed processes
```csharp
IEnumerable<RoutedProcess> GetAllRoutedProcesses();
IEnumerable<RoutedProcess> GetAllActiveRoutedProcesses();
```
To retrieve the Routed Processes of a Channel
```csharp
IEnumerable<RoutedProcess> GetRoutedProcesses(Channel);
IEnumerable<RoutedProcess> GetActiveRoutedProcesses(Channel);
```
To retrieve the Routed Processes of an audio process by giving its ID
```csharp
IEnumerable<RoutedProcess> GetRoutedProcessesById(int processId);
IEnumerable<RoutedProcess> GetActiveRoutedProcessesById(int processId);
```
To route an audio process or reroute an existing Routed Process
```csharp
void RouteProcessToChannel(int processId, Channel);
void RouteProcessToChannel(RoutedProcess, Channel);
```
> **Associated API Route**  
> `/AudioDeviceRouting`

# Mixes
Mixes are the 2 seperates channels of each Channels in Streamer Mode  
This are the 2 Mix of the Game Channel.  
The Personal Mix on the left and the Stream Mix on the right.  
They are actually both activated as there is the green dot, and there icons aren't crossed out.  
![image](https://github.com/user-attachments/assets/1bb9c854-a2d9-4788-96ad-10f5356f8aca)  

### Enums
They have their own enums ([Mix](#mix)):
```csharp
public enum Mix
{
    PERSONAL,
    STREAM
}
```
### Methods
To get the current state of a mix (activated = true)
```csharp
bool GetState(Channel, Mix);
```
To change state to the one you want
```csharp
void SetState(bool newState, Channel, Mix);
```
Or
```csharp
void Activate(Channel, Mix);
void Deactivate(Channel, Mix);
```
> **Associated API Route**  
> `/streamRedirections`

# Audience Monitoring
Audience Monitoring is a Streamer Mode feature that allows the user to hear what the audience would hear.  
It is this button on the Master Channel  
![image](https://github.com/user-attachments/assets/2b82b75a-dec9-440f-a190-9161c4d6de48)  
Since it's either activated or deactivated => true or false

### Methods
To get the actual state of the Audience Monitoring (true = activated)
```csharp
bool GetState();
```
To change the state of the Audience Monitoring
```csharp
void SetState(bool);
```
> **Associated API Route**  
> `/streamRedirections/isStreamMonitoringEnabled`

# Enums
The list of usable enums to represent something

* #### `Mode`
  * **CLASSIC**
  * **STREAMER**
* #### `Channel`
  * **MASTER**
  * **GAME**
  * **CHAT**
  * **MEDIA**
  * **AUX**
  * **MIC**
* #### `Mix`
  * **PERSONAL**
  * **STREAM**
* #### `DataFlow`
  * **INPUT**
  * **OUTPUT**
* #### `RoutedProcessState`
  * **ACTIVE**
  * **INACTIVE**
  * **EXPIRED**

# Events
Here the list the differents events.  
They are called when a PUT request is made, so when you modify something on GG or by using a method od this library.  
So pay attention, some event comes from your code.
  
### `OnSonarModeChange`  
Called when the mode is changed.  
Returns a <ins>SonarModeEvent</ins> which contains :  
* `NewMode` : The new mode that is set
  
### `OnSonarVolumeChange`  
Called when the volume of a Channel or Mix is changed.  
Returns a <ins>SonarVolumeEvent</ins> which contains :  
* `Volume` : The new volume that is set
* `Mode` : The Mode in which the volume changement occured
* `Channel` : The Channel that got its volume changed
* `Mix?` : If in streamer mode, the mix that got its volume changed
  
### `OnSonarMuteChange`  
Called when a Channel or Mix gets muted or unmuted.  
Returns a <ins>SonarMuteEvent</ins> which contains :  
* `Muted` : The new muted state
* `Mode` : The Mode in which the mute changement occured
* `Channel` : The Channel that got muted or unmuted
* `Mix?` : If in streamer mode, the mix that got muted or unmuted
  
### `OnSonarConfigChange`  
Called when the Audio Config of a channel is changed.  
Returns a <ins>SonarConfigEvent</ins> which contains :  
* `ConfigId` : The id of the new config  
  
To get the associated channel, you can use `GetAudioConfiguration(string configId).AssociatedChannel;`
  
### `OnSonarChatMixChange`  
Called when the ChatMix Balance is changed.  
Returns a <ins>SonarChatMixEvent</ins> which contains :  
* `Balance` : The new balance in double
  
### `OnSonarPlaybackDeviceChange`  
Called when the Playback Device of a Channel or Mix is changed.  
Returns a <ins>SonarPlaybackDeviceEvent</ins> which contains :  
* `PlaybackDeviceId` : The ID of the new playback device
* `Mode` : The mode in which the changement occured
* `Channel?` : The Channel that got its playback device changed (Always MIC in streamer mode)
* `Mix?` : The mix that got its playback device changed
  
### `OnSonarRoutedProcessChange`  
Called when an audio process is routed to a new Channel.  
Returns a <ins>SonarRoutedProcessEvent</ins> which contains :  
* `ProcessId` : The ID of the new audio process
* `NewChannel` : The Channel that got the new audio process
  
### `OnSonarMixChange`  
Called when a Mix of a Channel gets activated or deactivated.  
Returns a <ins>SonarMixEvent</ins> which contains :  
* `NewState` : The new state of the mix (activated/deactivated => true/false)
* `Channel` : The Channel on which the event happened
* `Mix` : The mix that got activated or deactivated
  
### `OnSonarAudienceMonitoringChange`  
Called when Audience Monitoring feature gets activated or deactivated.  
Returns a <ins>SonarAudienceMonitoringEvent</ins> which contains :  
* `NewState` : The new state of the audience monitoring (activated/deactivated => true/false)
  

# Exceptions
Here is the list of every existing Exception with a little description  

***

```csharp
SteelSeriesNotRunningException
```  
Thrown when SteelSeries GG is not started/running  

***

```csharp
SonarNotRunningException
```  
Thrown when Sonar is not started or deactivated in the GG settings  
  
***

```csharp
ChannelNoStreamerSupportException
```  
Thrown when you tried to use a channel in a Streamer Mode Context/Method  
> (e.g. with `GetPlaybackDevice(Channel, Mode);`, you can only give `Channel.MIC` with `Mode.STREAMER` because it is meant to get the Playback device of the Streamer Mode Mic else, you'll get this Exception) 
  
***

```csharp
ChannelNotFoundException
```  
Thrown when you pass a Channel that doesn't exist as an argument. Should never happen unless you create a new Channel enum.

***

```csharp
ChatMixBalanceException
```
Thrown when you try to change the balance of ChatMix and you pass a too big number as an argument.

***

```csharp
ChatMixDisabledException
```
Thrown when ChatMix is disabled and you try to change the balance.  
(ChatMix is disabled when Game and Chat Channel's playback devices are not the same)

***

```csharp
ConfigNotFoundException
```
Thrown when no Audio Configurations are found using a specific ID, or when the ID is null.

***

```csharp
MasterChannelNotSupportedException
```
Thrown when you try to pass the Master Channel as an arg on a method that doesn't support the Master channel.  
(e.g. Configs, Playback devices, Routed Processes...)

***

```csharp
MixNotFoundException
```
Thrown when you pass a Mix channel that doesn't exist as an argument. Should never happen unless you create a new Mix enum.

***

```csharp
PlaybackDeviceDataFlowException
```
Thrown when you try to change a Playback Device with another that doesn't have the same DataFlow direction.  
(e.g. You try to set a Microphone (Input DataFlow) as the playback device of the Channel Game (Output DataFlow), this would make no sense)

***

```csharp
PlaybackDeviceNotFoundException
```
Thrown when no Playback Device is set on a Channel or when no Playback Device are found using a specific ID, or when the ID is null.

***

```csharp
RoutedProcessNotFoundException
```
Thrown when no Routed Processes are found using a specific ID, or when the ID is null.  
Can also be thrown when a Routed Process Event occurs and the Event can't find the Routed Process' Channel.

***

```csharp
SonarListenerNotConnectedException
```
Thrown when the Sonar Listener try to listen for event but the socket is not connected to the API. 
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
Wiki Coming Soon...
> **Associated API Route**  
> `/volumeSettings/classic` `/volumeSettings/streamer`

# ChatMix
Wiki Coming Soon...
> **Associated API Route**  
> `/chatMix`

# Configurations
Wiki Coming Soon...
> **Associated API Route**  
> `/configs` `/configs/selected`

# Playback Devices
Playback Devices _(or redirection devices)_ are Windows devices that Sonar outputs the sound to.

### Record
They have their special object :  
```csharp
public record PlaybackDevice(string Id, string Name, DataFlow DataFlow, List<Tuple<Channel, Mode>> Channels, List<Mix> Mixes);
```
* `Id` : String | The id of the Windows device
* `Name` : String | The name of the Windows device
* `DataFlow` : [Enums](#enums-1) [DataFlow](#dataflow) | The direction of the data flow (Input or Output)
* `Channels` : [Enums](#enums-1) [Channel](#channel) [Mode](#mode-1) | The [channels](#channel) it is used on (also contains the streamer mode mic, that's why it is a tuple containing the [Channel](#channel) and the [Mode](#mode-1))
* `Mixes` : [Enums](#enums-1) [Mix](#mix) | The [mixes](#mix) channels it is used on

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
Wiki Coming Soon...
> **Associated API Route**  
> `/AudioDeviceRouting`

# Mixes
Wiki Coming Soon...
> **Associated API Route**  
> `/streamRedirections`

# Audience Monitoring
Wiki Coming Soon...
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
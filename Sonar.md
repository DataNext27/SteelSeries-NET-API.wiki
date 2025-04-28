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
Coming Soon...
> **Associated API Route**  
> `/volumeSettings/classic` `/volumeSettings/streamer`

# ChatMix
Coming Soon...
> **Associated API Route**  
> `/chatMix`

# Configurations
Coming Soon...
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
Coming Soon...
> **Associated API Route**  
> `/AudioDeviceRouting`

# Mixes
Coming Soon...
> **Associated API Route**  
> `/streamRedirections`

# Audience Monitoring
Coming Soon...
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
Coming Soon...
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
# Mode
# VolumeSettings
# ChatMix
# Configurations
# Playback Devices
Playback Devices _(or redirection devices)_ are Windows devices that Sonar outputs the sound to.

Thay have their special object :  
```csharp
public record PlaybackDevice(string Id, string Name, DataFlow DataFlow, List<Tuple<Channel, Mode>> Channels, List<Mix> Mixes);
```
* `Id` : The id of the Windows device
* `Name` : The name of the Windows device
* `DataFlow` : The direction of the data flow (Input or Output)
* `Channels` :  The channels it is used on (also contains the streamer mode mic, that's why it is a tuple containing the Channel and the Mode)
* `Mixes` : The mixes channels it is used on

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
void SetPlaybackDevice(PlaybackDevice device, Channel channel);
void SetPlaybackDevice(PlaybackDevice device, Channel channel, Mode mode);
void SetPlaybackDevice(PlaybackDevice device, Mix mix);
void SetPlaybackDevice(string deviceId, Channel channel);
void SetPlaybackDevice(string deviceId, Channel channel, Mode mode);
void SetPlaybackDevice(string deviceId, Mix mix);
```
> **Associated API Route**  
>`/audioDevices`
>`/classicRedirections`
>`/streamRedirections`
# Mixes

# Audience Monitoring
# Enums
The list of usable enums to represent something

* `Mode`
  * **CLASSIC**
  * **STREAMER**
* `Channel`
  * **MASTER**
  * **GAME**
  * **CHAT**
  * **MEDIA**
  * **AUX**
  * **MIC**
* `Mix`
  * **PERSONAL**
  * **STREAM**
* `DataFlow`
  * **INPUT**
  * **OUTPUT**
* `RoutedProcessState`
  * **ACTIVE**
  * **INACTIVE**
  * **EXPIRED**
# Events
# Exceptions
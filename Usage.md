### Write out current song to yourself (Debug)   
```//echo -a $dll(spoton.dll,song,)```  

### Write out the version of the DLL-File. `$dll(spoton.dll,version,)`
```
x.x.x - DLL-File version
```
  
### Write out the creator of Spoton. `$dll(spoton.dll,creator,)`  
```
x - Made by  
```  

### Response from status. `$dll(spoton.dll,status,)`
```
0 = Spotify is not running
1 = Spotify is paused.
2 = Spotify is playing Advertisement.
3 = Spotify is playing a track.
```

### Execute Media Controls in Spotify. 
```
/dll spoton.dll control play - Plays the current track.
/dll spoton.dll control rplay - Replay current track.
/dll spoton.dll control pause - Pauses current track.
/dll spoton.dll control next - Play next track.  
/dll spoton.dll control prev - Play previous track.  
/dll spoton.dll control volup - Increase the volume.
/dll spoton.dll control voldown - Decrease the volume.
/dll spoton.dll control volmute - Mute or Unmute the sound. 
```
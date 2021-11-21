### Write out current song to yourself (Debug)   
```//echo -a $dll(spoton.dll,song,0)```  

### Response from status.
```
0 = Spotify is not running.
1 = Spotify is paused.
2 = Spotify is playing Advertisement.
3 = Spotify is playing a track.
```

### Execute play/pause and next and previous. 
```
/dll spoton.dll play - Plays the current track.
/dll spoton.dll rplay - Replay current track.
/dll spoton.dll pause - Pauses current track.
/dll spoton.dll next - Play next track.  
/dll spoton.dll prev - Play previous track.  
```
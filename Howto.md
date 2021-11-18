### This dll-file have been tested on:  
Windows 7 x64  
Windows 10 x64  

If you have tested this dll-file on any other version please write it inside Discussion.   

## Installation Steps

### First Step
1. You need to install **Microsoft Visual C++ Redistributable 2019** to use Spoton.

### Add Spoton to mIRC for XP, Windows vista, 7
1. First download spoton from [Releases](https://github.com/turbosmurfen/spoton/releases). Extract the archive.
2. Press the **WIN** key and then **R**.
3. Add inside the run textbar %APPDATA%\mIRC and press enter.
4. Copy spoton.dll and paste inside this folder. Now you can use Spoton.

### Add Spoton to mIRC for Windows 8, 8.1, 10
1. First download spoton from [Releases](https://github.com/turbosmurfen/spoton/releases). Extract the archive.
2. If you don't have mIRC open. Please open it now.
3. Write and run following code in mIRC: //noop $sfile($mircdir)
4. Copy spoton.dll and paste inside the opened folder. Now you can use Spoton.


## How to use SpotOn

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
/dll spoton.dll pause - Pauses current track.
/dll spoton.dll next - Play next track.  
/dll spoton.dll prev - Play previous track.  
```

### A script to make a Now Playing with Spoton
Please look so spoton alias **snp** is not triggered by other scripts. 
   
To add this script to mIRC. Click on **Scripts Editor** or **ALT + R**, Select Remote. Click on File > New.  
Copy the code below and paste inside the new Script file and save. Now you can use /snp in any channel or private messages.  
```mirc
alias snp {
  var %status $dll(spoton.dll,status,0)
  if (%status == 0) echo -a Spotify is not running.
  else if (%status == 1) echo -a Spotify is paused.
  else if (%status == 2) echo -a Spotify is playing Advertisement.
  else {
    say Spotify » $dll(spoton.dll,song,0)
  }
}
```

### Since SpotOn version 1.0.7. I have been coding on an addon for mIRC.  

Use the script named spoton.mrc. Paste this script in the same folder as spoton.dll.  
You only need to write /load -rs spoton.mrc inside mIRC.  
If you don't want to use the addon (maybe crap). Then simple write /unload spoton.mrc and it will be removed.  
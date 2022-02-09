### This DLL-file have been tested on x and works:  
Windows 7, 10, 11 x64

If you have tested this dll-file on any other device please write it inside Discussion.   

### Supported OS  
Windows vista, 7, 8.1, 10, 11  

## Installation Steps  

### First Step
Current versions of the Visual C++ Redistributable for Visual Studio 2015-2022 only support: Windows Vista, 7, 8.1, 10, and 11.  
So you need to install [Visual C++ Redistributable 2015-2022 x86/32bit](https://aka.ms/vs/17/release/vc_redist.x86.exe), If you don't have it installed already.

### Add Spoton to mIRC for Windows vista, 7
1. First download spoton from [Releases](https://github.com/turbosmurfen/spoton/releases). Extract the archive.
2. Press the **WIN** key and then **R**.
3. Add inside the run textbar `%APPDATA%\mIRC` and press enter.
4. Copy spoton.dll and paste inside this folder. Now you can use Spoton.

### Add Spoton to mIRC for Windows 8.1, 10, 11
1. First download spoton from [Releases](https://github.com/turbosmurfen/spoton/releases). Extract the archive.
2. If you don't have mIRC open. Please open it now.
3. Write and run following code in mIRC: `//noop $sfile($mircdir)`
4. Copy spoton.dll and paste inside the opened folder. Now you can use Spoton.


## How to use SpotOn

### Write out current song to yourself (Debug)   
```//echo -a $dll(spoton.dll,song,)```  

### Write out the version of the DLL-File. `$dll(spoton.dll,version,)`
```
x.x.x - DLL-File version
```

### Response from status. `$dll(spoton.dll,status,)`
```
0 = Spotify is not running.
1 = Spotify is paused.
2 = Spotify is playing Advertisement.
3 = Spotify is playing a track.
```

### Execute Media Controls in Spotify from mIRC.  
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

### A script to make a Now Playing with Spoton
Please look so spoton alias **snp** is not triggered by other scripts. 
   
To add this script to mIRC. Click on **Scripts Editor** or **ALT + R**, Select Remote. Click on File > New.  
Copy the code below and paste inside the new Script file and save. Now you can use /snp in any channel or private messages.  
```mirc
alias snp {
  var %status $dll(spoton.dll,status,)
  if (%status == 0) echo -a Spotify is not running.
  else if (%status == 1) echo -a Spotify is paused.
  else if (%status == 2) echo -a Spotify is playing Advertisement.
  else {
    say Spotify » $dll(spoton.dll,song,)
  }
}
```

### Since SpotOn version 1.1.0 I have been coding on an addon for mIRC.  

[Download & Installation](https://github.com/turbosmurfen/spoton/wiki/Spoton-mIRC-Addon-in-Beta) 
### First Step
1. You need to install **Microsoft Visual C++ Redistributable 2019** to use Spoton.

### Add Spoton to mIRC for Windows vista, 7
1. First download spoton from [Releases](https://github.com/turbosmurfen/spoton/releases). Extract the archive.
2. Press the **WIN** key and then **R**.
3. Add inside the run textbar %APPDATA%\mIRC and press enter.
4. Copy spoton.dll and paste inside this folder. Now you can use Spoton.

### Add Spoton to mIRC for Windows 8, 8.1, 10
1. First download spoton from [Releases](https://github.com/turbosmurfen/spoton/releases). Extract the archive.
2. If you don't have mIRC open. Please open it now.
3. Write and run following code in mIRC: //noop $sfile($mircdir)
4. Copy spoton.dll and paste inside the opened folder. Now you can use Spoton.

### Write out current song to yourself (Debug)   
```//echo -a $dll(spoton.dll,announce,0)```  

### Response from announce
```
0 = Spotify is not running.  
1 = Spotify is paused.  
2 = Spotify doesn't contain any title.  
3 = Spotify is playing Advertisement.  
Artist - Title = Spotify is running.  
```  

### A script to make a Now Playing with Spoton
Please look so spoton alias np is not triggered by other scripts.  
```mirc
alias np {
  var %np = $dll(spoton.dll,announce,0)
  if (%np == 0) echo -a Spotify is not running.
  else if (%np == 1) echo -a Spotify is paused.
  else if (%np == 2) echo -a Spotify doesn't contain a song.
  else if (%np == 3) echo -a Spotify is playing Advertisement.
  else {
    say Spotify > %np
  }
}
```
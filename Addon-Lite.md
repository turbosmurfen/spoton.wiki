### A script to make a Now Playing with Spoton
Please look so spoton alias **snp** is not triggered by other scripts. 
   
To add this script to mIRC. Click on **Scripts Editor** or **ALT + R**, Select Remote. Click on File > New.  
Copy the code below and paste inside the new Script file and save. Now you can use /snp in any channel or private messages.  
```mirc
alias snp {
  var %status $dll(spoton.dll,status,)
  if (%status == 1) echo -a Spotify is paused.
  elseif (%status == 2) echo -a Spotify is playing Advertisement.
  elseif (%status == 3) say Spotify » $dll(spoton.dll,song,)
  else echo -a Spotify is not running.
}
```
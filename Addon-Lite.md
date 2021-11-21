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
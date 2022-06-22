### Most common errors.  

**If you get this error:** ``$dll: unable to open 'C:\Users\USERNAME\AppData\Roaming\mIRC\spoton.dll``  
This can show up for 2 reasons:  
  
0) You need to install [Visual C++ Redistributable 2015-2022 x86/32bit](https://aka.ms/vs/17/release/vc_redist.x86.exe)  
1) You have put the DLL-File somewhere else.     

**If you get this error:** ``/echo: insufficient parameters``   
This can show up for 2 reasons:  
   
0) You are using version 1.1.1 of Spoton. You need to upgrade to at least 1.1.2 or later of Spoton.  
1) You are trying to announce when Spotify is paused, playing advertisement, or is turned off. (This is fixed in 1.1.4 or later of Spoton).    

**If you get this error:** ``Artist - ??? ?????? ???``  
You are using an old version of Spoton. UTF8 is only supported in Spoton version 1.1.3 or later. 
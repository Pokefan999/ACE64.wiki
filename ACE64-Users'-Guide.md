# _How to use ACE64 (Final) distribution package_
1.  Backup your current ACE64 files
2.  Create a clean and empty ACE64 folder e.g. E:\ACE64  
**DO NOT** replace individual files unless you know what you are doing
3.  Unzip latest ACE64 rarfile to your newly created ACE64 folder
4.  Restore your customized settings(if any) for ACE64.cht , A64Core.ini, ACE64Aud.ini, 
      MyROM_Properties.ini, MyGlide64.ini and ACE64Input.ini
5.  For recommended customization, see below:

Note:
---
* v5.0.0 and higher uses new ACE64Core.ini and ACE64.cht  
* v7.0.0 and higher need an additional ACE64Aud.ini  
* v9.6.0 and higher need an additional ACE64Emu.ini  

## _Initial Setup & Customization_  
What are the recommended plugins and game settings for ACE64 v5.0.0 and higher?  
* as included in the distribution package
  * MyGlide64.dll, MyGlideHQ.dll, MyGlide3x.dll (**default**)  
  * Shunyuan SoftGraphic_1.5.0  
  * ACE64Aud.dll (**default**)  
  * Shunyuan HleAudio_1.8.2  
  * ACE64Input.dll (**default**)  
* MyROM_Properties.ini, ACE64Aud.ini and MyGlide64.ini  
  * default ini setting (**recommended**)  
* 1280x720 using 16:9 aspect ratio (**recommended**)  
* use matching windowed & fullscreen resolution if 4:3 or 16:9 aspect ratio is used  

What is the recommended minimum system requirement?  
* Intel Core 2 Duo CPU @2.5GHz or higher  
* 32-bit Windows Vista or higher (works on 64-bit Windows 8.1 with issues)  
* Memory : 4GB or higher  
* System Type : 32-bit (**recommended**) or 64-bit operating system  
* Graphics card : nVidia medium grade quality or higher (**IGP not recommended**)  
* Video Ram : 512 MB or higher (**discrete memory**)  

How to customize emu window size on 1st startup?  
* click the emu window maximize button and close emu  
  * emu window will auto resize to maximized window size  
* start the emu, click the emu window restore button and close emu  
  * it will auto resize emu to maximum normal window size  
* restart the emu and you can use the maximum emu window size in normal or maximized window  

How to configure MyGlide64 setting on 1st startup?  
* configure your MyGlide64 settings as follow :  
  * “Basic settings” tab -  "Auto detect VRAM size"  
    * uncheck and set an appropriate size for your video card  
    * 200Mb (**recommended**) or ½ of available VRAM  
  * "Texture enhancement" tab - "Texture cache”  
    * 200Mb (**recommended**) or the maximum 300Mb  

What is the recommended fullscreen mode resolution setting?  
* set "Full screen resolution" to the same one set in "Windowed resolution" under MyGlide64 "Basic settings"   

## _Tips & Tricks_  
How to use  MyGlide64 new ini options for specific game?  
* xy_factorplus – fine tune xy scale factor, default is 100
  * e.g. Evangelion, Perfect Dark, Quake II, Tarzan, V-Rally, VPW2, WWF games etc
* ghq_ghirs – set to 1 for specific game to use hi-res texture pack
  * e.g. TSUMI TO BATSU, The Legend of Zelda, Super Mario, Mario Kart etc
* anisotropic – fix far plane moving texture, default is 1
  * e.g. 64 OHZUMOU2, Chameleon Twist2, Densha de Go, DUKE NUKEM ZERO HOUR, GOLDENEYE, ISS64, Quake 64, Perfect Dark, Syd2k USA etc
* fbo – set to 1 to use framebuffer objects, replacing the global option
  * e.g. SuperRobotSpirits, Rally Challenge 2000 etc
* vsync – set new timing value, replacing the global option
* clip_wmin – set to 1 to fix certain missing texture
  * e.g. Doraemon 3, Mystical Ninja, F1 Pole Position, Paper Mario etc  

How to use “Gfx I/O” or “Audio I/O” options?  
* Gfx I/O default is 0, allows fine tuning of countdown value and fps
  * starts from 10 onwards, moves current CF value to next CF value
    * e.g. fix Hybrid Heaven random popping audio and sync gfx with audio
* Audio I/O default is 0, allows fine tuning of audio value
  * MusyX default = 4, Non-MusyX default = 7
    * increment using 1 or higher OR
    * decrement using -1 or lower  

How to use ACE64Aud.ini to customize audio settings?  
* [**Audio**] section  
  * for ACE64 emu core and development purpose, and debugging  
* [**PlayBack**] section  
  * user can set audio playback settings  
* [**Buffer**] section  
  * default buffersize = 0x2000  
  * set buffersize > 0x2000 will help to fix or reduce popping or cracking sound  
    * e.g. Paper Mario, Command&Conquer etc  
    * VI/s may decrease slightly  
  * set buffersize < 0x2000 can help fix random hang and increase VI/s  
    * e.g. Re-Volt, Harvest Moon64, Dinosaur Hunter, All-Star Baseball games  

How to use ACE64Emu.ini to customize core settings?
* [**SIDMA**] section
  * for ACE64 emu core and development purpose, and fine tune game
* [**SIIO**] section
  * for ACE64 emu core and development purpose, and fine tune game
* [**GFXAUDIO**] section
  * for ACE64 emu core and development purpose, and fine tune game
* [**Update**] section  
  * setting game update to 1 helps to stabilize gfx ~ audio sync  
    * e.g. Paper Mario  
    * revert back to old gfx ~ audio sync logic from new experimental logic  
* [**VIcount**] section  
  * allows fine tuning of game speed and helps to fix random game hang  
    * e.g. GoldenEye depot mission, Spiderman 2nd comic cutscene etc  
  * default VIcount is 1504(NTSC) and 1536(PAL)  
  * lower VIcount will decrease gamespeed and may improve VI/s  
  * higher VIcount will increase gamespeed and may lower VI/s  
* [**MUL**] section  
  * for ACE64 emu core and development purpose, and fine tune game  
* [**DIV**] section  
  * for ACE64 emu core and development purpose, and fine tune game  
* [**DIVU**] section  
  * for ACE64 emu core and development purpose, and fine tune game  
* [**DDIV**] section  
  * for ACE64 emu core and development purpose, and fine tune game  
* [**DDIVU**] section  
  * for ACE64 emu core and development purpose, and fine tune game  
* [**DMULT**] section  
  * for ACE64 emu core and development purpose, and fine tune game  
* [**DMULTU**] section  
  * for ACE64 emu core and development purpose, and fine tune game  

How to use ”Extra VI Timing” option?  
* fix incorrect VI interrupt timing that causes random game slowdown of VI/s resulting in popping audio  
  * e.g. 1080 SnowBoarding, ShadowGate64, NBA Hangtime etc  
* fix random game hang by slowing down gameplay speed and increase VI/s  
  * e.g. All-star Baseball games etc  

How to increase VI/s for games running below its max VI/s or too slow?  
* try the E or PAL version **OR**  
* uncheck “_Read every frame_” from “**MyGlide64 settings**” under “**Emulation settings**” tab while the game is running **OR**  
* remove “_fb_read_always = 1_” from the game ini setting in MyGlide64.ini **OR**  
* use “_Delay AI_” or “_Delay MusyX_” timing if sound is not affected **OR**  
* use “**Extra VI Timing**” if gamespeed and audio is still acceptable **OR**  
* uncheck “**Sync Audio**” if it is checked or use Shunyuan Audio **OR**  
* set “**Assume 32bit**” to YES if gfx display is not affected **OR**  
* use a lower audio buffersize if sound is not affected e.g. 0x1000 **OR**  
* lower VIcount to increase VI/s and reduce gamespeed & vice-versa **OR**  
* set “**Max VI Limit**” to 50(PAL) or 60(NTSC) **OR**  
* set “**Counter Factor**” to 2 or 3 **OR**  
* use a smaller "**Windowed resolution**" under MyGlide64 "**Basic settings**" **OR**  
* any of the above combinations  

How to reduce VI/s for games running above its max VI/s or too fast?  
* set "**Timing Control**" to "_No Delay_" **OR**  
* set "**Max VI Limit**" to "_Auto Sync_" **OR**  
* select “_Yes_” for “**ACE64 Audio Sync**” under ROM properties option and/or check “**Reverse Stereo**” option **OR**  
* set “**User RegCache**” to 1 **OR**  
* set "**Link Code Blocks**” to Yes **OR**  
* set “**Assume 32bit**” to NO **OR**  
* increase audio buffersize if sound is not affected e.g. 0x4000 **OR**  
* increase VIcount to decrease VI/s and increase gamespeed & vice-versa **OR**  
* use the max "**Windowed resolution**" under MyGlide64 "**Basic settings**" allowed on your computer **OR**  
* any of the above combinations  

How to get rid of frame black bars surrounding the image display?  
* alter rendering codes can help to remove frame black bars for a wider image display  
  * e.g. 40 Winks, Bomberman64U/E, Battlezone, Mystical Ninja, WinBack, Indy Racing 2000  
  * some black side bars are unavoidable due to programming and how image is rendered on pc compared to TV monitor  
* select a resolution that match the game aspect ratio under   
  * “**Basic settings**” tab of “**MyGlide64 settings**”  
    * 1280 x 960 or 1024 x 768 for 4:3 aspect ratio  
    * 1280 x 720 or 1600 x 900 or 1920 x 1080 for 16:9 aspect ratio  
  * **OR** select “_Stretch_” under “**Emulation settings**” tab of “**Glide64 settings**” if the selected resolution doesn’t match 4:3 or 16:9 aspect ratio  
  * **OR** set aspect = 2 in MyGlide64.ini for specific game to ignore aspect ratio and maximize the playing display window  
  * recommended to use same resolution for windowed and fullscreen mode    
  * always use a resolution timing supported by your pc **OR**  
    * add a custom resolution timing and test before use (**NOT recommended**)  

How to fix certain gfx corruption or noisy audio?  
* set “User RegCache” to 1  
  * fix QBC 98 distorted player gfx image  
  * fix Re-Volt noisy audio at tracks select screen  

How to achieve the best sound quality for gameplay?  
* always use ACE64 Audio(sync) for best sound quality unless the game is too slow  
  * i.e. game is running > 20% below its max VI/s  
* **OR** use Shunyuan Audio to fix most of the popping sound  

How to fix audio popping/cracking?  
* set "**Timing Control**" to "_No Delay_" or “_Delay SI_” or “_Delay AI_”  
* use Shunyuan Audio e.g. Mystical Ninja  
* set a custom audio buffersize in ACE64Aud.ini for the game e.g. buffersize > 0x2000  
* set “**User RegCache**” to 1  
* any of the above combinations  

How to fix certain texture timing issues?  
* Set “**Max VI Limit**” to “_No limit_”   
  * fix Pokemon Snap(U) PKMN ALBUM label "jumping"  
  * fix Derby Stallion  
    * “jumping” framebuffer effect e.g. month 6 day 1 race  
    * extra flickering lines on announcement / result text  
  * fix Pokemon Stadium(U)  
    * e.g. Charizard random drop off the screen using “FLY” attack  
  * fix Rally Challenge 2000  
    * car will stop at side of track after a short REPLAY of the race  
  * fix V-Rally 99 Edition, F1 WGP II  
    * Car will stop at side of track after a short intro cutscene  

How to set timing control for MusyX games?  
* set "**Timing Control**" to "_Delay MusyX_" for MusyX games  
  * e.g. Hydro Thunder, TWINE, Tarzan, Gauntlet Legends, Resident Evil II  

How to decide if PAL or NTSC version run better on ACE64?  
* follow the general rule below unless explicitly stated in “Game Notes”  
  * use E or PAL version if you CANNOT achieve max VI/s for E and U version  
  * use U or NTSC version if you CAN achieve max VI/s for E and U version  

How to load hi-res texture package?  
* set ghq_ghirs = 1 in MyGlide64.ini for specific game  
  * start emulator, start rom e.g. Zelda OOT and it will start to load hi-res texture into cache e.g. THE LEGEND OF ZELDA_HIRESTEXTURES.dat  
  * when you start a new rom, it will clear hires texture memory if rom name differs from previous rom using hires texture  
  * new game will take a while to start if previous caching is large e.g. Zelda community package (~500MB) – wait for 1-2 minutes (depends on your hardware)  

## Clean your ACE64 registry entries after trying many different build of ACE64  
* Windows Vista users  
  * open "regedit"  
  * goto "[**HKEY_CURRENT_USER\Software\Microsoft\DirectInput**]"  
  * delete all entries with "ACE64.EXE...."  
  * goto "[**HKEY_CURRENT_USER\Software\Microsoft\Internet Explorer\LowRegistry\Audio\PolicyConfig\PropertyStore**]"  
  * delete the entry with "....ACE64.exe...." in its Data field  
  * reboot your system  

How to fix  emulator crash when closing specific rom on Windows Vista?  
  * select "Compatibility" tab on your ACE64.exe properties (**NOT recommended**)  
    * tick the "Run this program in compatibility mode for:" option  
    * on the dropdown box, select "Windows XP (Service Pack 2)"  

How does the Boxart feature works in ACE64?  
* emu will scan your default boxart directory for boxart images when started  
* valid extension for boxart images are  bmp or jpg or gif  
* it uses the default N64logo if there is no boxart image for the rom  
* use your rom filename as your boxart image name  
* it will automatically matches and assign boxart image to rom  
* if you want to use different boxart image using different name or from location  
  * right click & assign your preferred boxart for that rom and it will use it  
  * right click & remove assignment if you want emu to scan for available & matching boxart image for that rom again  
Welcome to the **uos** wiki!
***
**uos** unifies the best open-source audio libraries. 
***
With **uos** you can:

. Listen to mp3, ogg, wav, flac,... audio files.

. With 16, 32 or float 32 bit resolution.

. Record all types of input into file.

. Add DSP effects and filters, however many you want and record it.

. Listen to multiple inputs and outputs.

***
**uos** uses the PortAudio, SndFile and Mpg123 audio libraries.

Included in the package: Examples and binary libraries for Linux 32/64, Windows 32/64, Mac OSX 32.

***
Here some examples how to use **uos** :

First : add **uos.pas** in your **uses** section.

Then load libraries with:

  **LoadLib;**            
             

***

_-Let's play a sound file..._

 **Player1 := TUOS_Player.Create(True,self);** 
    
**Player1.AddIntoDevOut;**               //// Output into OUT Device

 **Player1.AddFromFile('MySong.mp3');**    //// Input from audio file 

_And lets play it..._

 **Player1.Play;**                         //// Play the song...

***

_-Let's play a sound file with some dsp effect:_

 **Player1:=TUOS_Player.Create(True,self);** 
   
 **Player1.AddIntoDevOut;**             //// Output into OUT Device

 **Player1.AddFromFile('MySong.ogg');**  //// Input from audio file 

 **Player1.AddDSPIn(1);**                //// Add how many dsp you want

 **Player1.AddDSPIn(2);**

_And lets play it..._

 **Player1.Play;**                         //// Play the song with DSP effect...


***

_-Listen to your mic into your loudspeakers :_

 **Player1:=TUOS_Player.Create(True,self);** 
    
 **Player1.AddIntoDevOut;**               //// Output into OUT Device

 **Player1.AddFromDevIn;**                //// Input from IN Device

_And lets play it..._

 **Player1.Play;**                        //// Listen to your mic in your loudspeakers...


***

_-Now, ear your mic, listen to a mp3, apply some effects and record the mic into wav file at same time:_

 **Player1:=TUOS_Player.Create(True);** 
 
 **Player1.AddIntoDevOut;**                  //// Output into OUT Device

 **Player1.AddIntoFile('Myrecord.wav');**    //// Output into OUT Device

 **Player1.AddFromDevIn;**                   //// Input from IN Device

 **Player1.AddDSPIn(1);**                     //// Add how many dsp you want

 **Player1.AddDSPIn(2);**

 **Player1:=TUOS_Player.Create(True);**

 **Player2.AddFromFile('MySong.mp3');**        //// the background audio file

 **Player2.AddIntoDevOut;**                   //// Output into OUT Device;

_And lets play it..._

 **Player1.Play;**             //// Listen your mic with DSP effects and record it ...

 **Player2.Play;**            //// Listen to mp3 together with recording


***

Here are the basic **uos** procedures : Each procedure has his equivalent with argument for custom parameters...

  _Init Procedures :_

   **LoadLib;**                 //// Load dynamic libraries

  _Output Procedures:_

    AddIntoDevOut();       //// Output into OUT Device
    AddIntoFile();         //// Output into Wav File

  _Input Procedures:_

    AddFromDevIn();         //// Input from IN device
    AddFromFile();          //// Input from Audio File
    InputLength();          //// Lenght of Input in samples
    InputPosition();        //// Get position
    Seek();                 //// Change position

  _Player Procedures:_ 
  
    Play;                   //// Start playing
    RePlay;                 //// Resume playing after pause
    Stop;                   //// Stop playing and free thread
    Pause;                  //// Pause playing

 _DSP Procedures :_  
             
    AddDSPIn()              //// DSP procedure for input
    AddDSPOut()             //// DSP procedure for output
    SetDSPin()              //// Set DSP In
    SetDSPout()             //// Set DSP out





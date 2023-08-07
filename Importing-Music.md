## Table of Contents
* [Prerequisites](#prerequisites)
* [Locating an existing track](#locating-an-existing-track)
* [Looping your custom track](#looping-your-custom-track)
* [Finishing steps](#finishing-steps)

## Prerequisites
This guide will walk you through the steps required for importing your own custom music (.mab file) along with proper looping into Final Fantasy XV Windows Edition. before proceeding to the next section, make sure to download and install the tools that are listed under the _**Required tools**_ sub section.

### **Required tools**
* [AudioMog](https://github.com/Yoraiz0r/AudioMog/releases) - download the latest version's _**Release**_.zip file from this page
* [Audacity](https://www.audacityteam.org/download/)
* [Wavosaur](https://www.wavosaur.com/download.php)
* [010 Hex editor](https://www.sweetscape.com/010editor/)

## Locating an existing track
1. Extract the file that you would have downloaded from the AudioMog tool's releases page. as of writing this guide, the file should be called _**Release.zip**_ and you can extract this file using 7zip or WinRar software. 

2. We will need to get an existing track which we have to use as the base, to add in our custom track into the game. we will use the music file "_**bgm_gs1.win.mab**_" located in the following directory inside your game's root folder:
<br>`datas\sound\resources\20001music2\jp\`

3. Take a backup of this music file somewhere and then drag and drop the music file onto the _**AudioMog.exe**_ file. this should open a command prompt window and should extract the music track(s) stored in this music file, into a folder. the music file name will be the name of the folder and there will be a _Project appended at the end of the folder name. for the music file that we just extracted here, we should get a folder called **bgm_gs1.win_Project**.

4. Inside this extracted folder, we should find two `.wav` files. the first file is the one that we need to replace and so we will take note of the filename and this name would be `bgm_gs1.win_000`.

## Looping your custom track
1. Install audacity if you haven't already and open the app after its done installing. then in the app's top left corner, click on _**File**_ option, then _**Import**_ and then select the _**Audio...**_ option. this should open a small window in which you have to locate your custom music file.

2. Once audacity has loaded in your file, click on the same _**File**_ option as before and this time select the _**Export**_ option. then select the _**Export as WAV option**_ and this should bring in a small window in which you have to specify the path where you want to store the WAV file. 

3. In the bottom of this small window, ensure that the Encoding is set to _Signed 16-bit PCM_ and after you are done selecting a path and name for your WAV file, click on the Save button to save the file.

4. After audacity has finished exporting the audio, click on File option and select the Close option. this will bring in a dialog box asking whether to save the project before closing. select the No option and this will empty the project window.

5. Now click on the same set of options that you had used before to import in the audio i.e File>Import>Audio... and in the small window that opens, select the WAV audio that you had exported and saved before. this will open the WAV file in audacity.

6. Change the Time toolbar to display samples. 
![img_2](https://github.com/Kizari/Flagrum/assets/43111452/9ee8d36d-326f-43d5-9304-daa9562f9bbb)

<br>7. You can now start testing out loop points with the audio file. to get an idea on how this process works with audacity, I will give a short explanation on some of the UI elements required for this process. you can skip this if you are already familiar with using audacity.

* If you click on the Play button, you will see the Seek bar that would move as the music is being played. this would indicate the area or part of the music that is being played and if you click on the Stop button, this bar disappears. also notice how the Time toolbar displays and updates the samples constantly as the music is playing. it resets to zero if we click on the Stop button.
<br>Playback preview:
![img_3](https://github.com/Kizari/Flagrum/assets/43111452/f22d8db5-c2f6-45a6-9965-1bf2044ca69f)

* We will need to use this seek bar as a guide for us to mark the area from where you want the music to begin repeating after it has played once. for getting the seek bar to not disappear, we will need to use the Pause button instead of the Stop button as the former will keep the cursor frozen in place when the music is not playing. this button will also freeze the sample value too in the Time Toolbar and so with this we can see what sample we are at when paused.

* When paused or during playback, try clicking on the blue color waveform and you will see another bar appear. this is the start position cursor and if you want to make the music start from a specific area inside audacity then you can use this cursor to make the music start from that area after it has finished playing. 

* This is the Timeline area (highlighted) inside which you can click to quickly jump through parts of the music when it is playing.
<br>Timeline preview:
![img_4](https://github.com/Kizari/Flagrum/assets/43111452/2c99c843-619d-44db-88bf-718c92c925d7)


(data yet to be added)

## Finishing steps


(data yet to be added)


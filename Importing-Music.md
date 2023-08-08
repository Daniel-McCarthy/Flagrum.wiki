## Table of Contents
* [Prerequisites](#prerequisites)
* [Locating an existing track](#locating-an-existing-track)
* [Looping your custom track](#looping-your-custom-track)
* [Finishing steps](#finishing-steps)
* [Optional Section](#optional-section)

## Prerequisites
This guide will walk you through the steps required for importing your own custom music (.mab file) along with proper looping into Final Fantasy XV Windows Edition. before proceeding to the next section, make sure to download and install the tools that are listed under the _**Required tools**_ sub section.

### **Required tools**
* [AudioMog](https://github.com/Yoraiz0r/AudioMog/releases) - download the latest version's _**Release**_.zip file from this page
* [Audacity](https://www.audacityteam.org/download/)
* [Wavosaur](https://www.wavosaur.com/download.php)
* [010 Hex editor](https://www.sweetscape.com/010editor/) - Optional

## Locating an existing track
1. Extract the file that you would have downloaded from the AudioMog tool's releases page. as of writing this guide, the file should be called _**Release.zip**_ and you can extract this file using 7zip or WinRar software. 

2. We will need to get an existing track which we have to use as the base, to add in our custom track into the game. we will use the music file "_**bgm_gs1.win.mab**_" located in the following directory inside your game's root folder:
<br>`datas\sound\resources\20001music2\jp\`

3. Take a backup of this music file somewhere and then drag and drop the music file onto the _**AudioMog.exe**_ file. this should open a command prompt window and should extract the music track(s) stored in this music file, into a folder. the music file name will be the name of the folder and there will be a _Project appended at the end of the folder name. for the music file that we just extracted here, we should get a folder called **bgm_gs1.win_Project**.

4. Inside this extracted folder, we should find two `.wav` files. the first file is the one that we need to replace and so we will take note of the filename and this name would be `bgm_gs1.win_000`.

## Looping your custom track
1. Install audacity if you haven't already and open the app after its done installing. then in the app's top left corner, click on _**File**_ option, then _**Import**_ and then select the _**Audio...**_ option. this should open a small window in which you have to locate your custom music file.

2. Once you have located and opened the file inside audacity, click on the same _**File**_ option as before and this time select the _**Export**_ option. then select the _**Export as WAV option**_ and this should bring in a small window in which you have to specify the path where you want to store the WAV file. 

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

8. Once you are familiar with audacity, we shall now proceed to setting up a loop point. play your music file in audacity and try to identify an part or area where the music can start from after it has finished playing. once you have located it, click on the waveform of that area for the start position cursor to appear and then stop playing the music. 

9. The sample value of the music at that particular area should appear in the Time toolbar and this sample value would be our loop point. 

## Finishing steps
1. Now that you have a loop point, you would now need to use Wavosaur to mark the loop point on your custom music file. make sure to extract the zip file that you would have gotten from the Wavosaur download page and open the application.

2. Click on the File option and select Open.... . this should open a small window in which you have to locate your custom music file.

3. Once you have located and opened the file inside Wavosaur, press the L key on your keyboard and this should mark in two loop points for your track. 

4. Click on the Tools option and select Loop. then select the Properties option and this should open the Loop properties window.
![img_5](https://github.com/Kizari/Flagrum/assets/43111452/78368c02-d5dd-4de4-b548-62db2a8c6712)

5. In the Properties window and inside the Start sample box, type in the sample value that you made a note of from audacity in the previous step. once you are done typing, click on the OK button to close the properties window and then press the Ctrl and S keys together on your keyboard, to save the loop point inside your custom music file.

6. Remember the `bgm_gs1.win_000` filename that you took note off from the **bgm_gs1.win_Project** folder? you will now need to rename your custom music file to be the same name as that file. rename your file with this filename and copy it inside the **bgm_gs1.win_Project** folder. you will be prompted by windows whether to replace the file or not and so allow the replace of the file.

7. We are almost done. now come to folder where the AudioMog.exe file is present and in the location bar, type in cmd and press the Enter key.
![Screenshot 2023-08-08 211304](https://github.com/Kizari/Flagrum/assets/43111452/1b049103-f29a-4603-bb3e-17adb8a58f21)

8. In the Command Prompt window, type in ``AudioMog.exe "bgm_gs1.win_Project\RebuildSettings.json"``. basically we are running the AudioMog tool with the RebuildSettings.json file, that was present inside the folder where you had copied in the custom music file. 
<br>It should look like something like this once you have finished typing:
![Screenshot 2023-08-08 211858](https://github.com/Kizari/Flagrum/assets/43111452/43ec1629-718c-45cb-b7ad-4ba66787c64d)

9. Press the Enter key and AudioMog should begin the repacking process. once its done repacking, close the command prompt window and go into the **bgm_gs1.win_Project** folder. here you will notice a new "_**bgm_gs1.win.mab**_" file. 

10. And that's it!. this will be your custom music file which you can now copy this file inside the `datas\sound\resources\20001music2\jp\` directory that can be accessed from your game's root folder.

# Optional Section


<h2>Introduction</h2>
<p>Sometimes you want to edit part of the game, but don't know where to start. It can really help you find a place to start if you are able to find a relevant keyword or path inside a specific script file. This guide will cover how to search all script files in the game at once for a specific search term.</p>
<p><strong>This guide assumes:</strong></p>
<ul>
  <li>You have Final Fantasy XV Windows Edition installed</li>
  <li>You have Flagrum installed and your game files indexed</li>
</ul>
<p>&nbsp;</p>
<h2>Exporting all Scripts</h2>
<p>The first step in this process is to export every script in the game to human-readable XML so that they can be easily searched for certain words.</p>
<p>Inside Flagrum's Asset Explorer, make sure you are in Game View and in the <code>data://</code> folder.</p>
<p>Click the “Export Folder” icon from the top of the folder explorer.</p>
<figure class="image image_resized" style="width:68.48%;"><img src="Images/SearchScripts/export_folder.jpg"></figure>
<p>&nbsp;</p>
<p>This will bring up the option to export all files of a certain type from the game. The interface looks a little daunting, but the quick presets can be used to ignore the large panel on the right.</p>
<ol>
  <li>Click the “Scripts” quick preset, as only script files will be needed</li>
  <li>Ensure “Also export from subdirectories recursively” is checked so that scripts from all folders are exported</li>
  <li>Click the “Export” button to continue</li>
</ol>
<p>&nbsp;</p>
<figure class="image image_resized" style="width:68.42%;"><img src="Images/SearchScripts/export_folder_modal.jpg"></figure>
<p>&nbsp;</p>
<p>Finally, select a folder where you would like to export all the scripts. Somewhere with a short path would be ideal to ensure the paths of scripts nested deep in the game files aren't too long.<br>For example, you could select a folder like <code>C:\Modding\Scripts</code></p>
<p>This process could take anywhere from 30 seconds to many minutes depending on your system hardware. Just be patient and don't touch Flagrum again until it is complete.</p>
<p>When it is complete, you will have many folders inside the folder you exported to, and if you check through them, you will find many XML files.</p>
<p>&nbsp;</p>
<h2>Searching the Exported Scripts</h2>
<p>There are many ways to approach this, but for the purpose of this guide, Visual Studio Code will be used.</p>
<p>The reason for this is that Visual Studio Code is free, lightweight, highly extensible, supports localisation, and supports XML and file searching out of the box. It will even show syntax errors in XML files when you edit game scripts, so it can be useful for catching bugs before they end up being put back into the game. You may use whatever tool you like here, but if you would like to use Visual Studio Code, you can find it here:</p>
<p><a href="https://code.visualstudio.com/">https://code.visualstudio.com/</a></p>
<p>First, open Visual Studio Code, then select “Open Folder” from the File menu.</p>
<figure class="image image_resized" style="width:68.44%;"><img src="Images/SearchScripts/open_folder.jpg"></figure>
<p>&nbsp;</p>
<p>Next, select the folder where you exported the scripts (e.g. <code>C:\Modding\Scripts</code>).</p>
<p>You should see the following folders in the left panel:</p>
<figure class="image image_resized" style="width:68.5%;"><img src="Images/SearchScripts/folders.jpg"></figure>
<p>&nbsp;</p>
<p>Now to search all the scripts, simply follow the steps below.</p>
<ol>
  <li>Click the Search tab on the far left</li>
  <li>Enter the text you wish to search for then hit enter</li>
  <li>From the results that appear, you can see which files contain the desired text. Click on any of the lines in the result to open the file at that point</li>
  <li>View the script to see if it gives you a place to start</li>
</ol>
<p>&nbsp;</p>
<figure class="image image_resized" style="width:68.67%;"><img src="Images/SearchScripts/results.jpg"></figure>
<p>&nbsp;</p>
<p>&nbsp;</p>
<h2>Wrapping Up</h2>
<p>And that's all there is to it! You can now search every script in the game whenever you like. Whether that's a path (or partial path) to an asset like the example above, a keyword that you think may be interesting to look into, the name of a character, or even a random guess as to a script construct that may or may not exist. Have fun exploring the scripts and finding a starting point for your next mod!</p>
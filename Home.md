# Glam Desktop Player

### Quick Start
Follow these steps to setup Glam on your computer:

1. **(Optional)** Download and install [.NET 4.5](https://www.microsoft.com/en-us/download/details.aspx?id=30653) or higher if you don't think you already have it installed.
1. Download the [latest release of the Glam Desktop Player](https://github.com/kesac/gw2lam/releases) and extract the contents of the downloaded zip file into its own folder. There is no installer that needs to be run.
1. Add your custom soundtrack to the *music* folder. See the [Customizing Your Soundtrack](https://github.com/kesac/gw2lam/wiki/_new#customizing-your-soundtrack) section for more information.
1. Start Guild Wars 2 and ensure your music volume is set to 0. (Your background music will come from Glam.)
1. Start the Glam Desktop Player. 

Your custom soundtrack will play once you've entered a map.

### Customizing Your Soundtrack
Inside the Glam Desktop Player folder is a directory called *music*. To add music for a specific map:

1. Create a subdirectory in *music* with the same name as the map. The folder name is case-sensitive!
1. Place your music files or playlists inside that subdirectory.

Currently, only the following audio formats are supported: mp3, wav, ogg. Only the following playlist type is supported: m3u. Files should only contain ASCII characters in their filenames. Multiple playlists will be aggregated into a single playlist with individual music files added. 

As an example, say you want to customize the music of Divinity's Reach. Create a subfolder called *Divinity's Reach* inside *music* then place all your audio files and playlists inside the new subfolder. The next time you enter Divnity's Reach inside the game you will hear your music play.

Music can be customized while both GW2 and Glam are running. You will need to exit and re-enter a map to hear the changes however.

### Advanced Customization
Glam also allows you to define your custom soundtrack in an XML file for a greater degree of control. Create a file called *music.xml* inside the *music* folder with a "glam" tag as the root node. An example file is provided below:

    <glam>
        <folder name="Adventurous" type="fallback"/>
        <folder name="Capitals">
            <map name="Divinity's Reach"/>
            <map name="Rata Sum"/>
            <map name="The Grove"/>
        </region>
        <folder name="Peaceful">
            <map name="Queensdale"/> 
            <map name="Caledon Forest"/> 
        </region>
    </glam>

In the example above, the maps Divnity's Reach, Rata Sum, and The Grove get their custom music from a subfolder called *Capitals* located in the usual *music* folder. The maps Queensdale and Caledon Forest get their music from a different subfolder called *Peaceful*, which also resides in the *music* folder. All other maps not explicitly defined in the file derive their custom music from a subfolder called *Adventurous* as indicated by the *fallback* tag.

In the setup above, all maps in the game will have custom music.

Folders defined in *music.xml* can be used in conjunction with the normal map name subdirectories described in [Customizing Your Soundtrack](https://github.com/kesac/gw2lam/wiki/_new#customizing-your-soundtrack).

### Customizing Visuals
If you resize the Glam window to something greater than the default size, a static image will be displayed to fill up the empty space. You can customize the pictures displayed by adding your image files to a subfolder called *visuals*. Currently, only the following image types are supported: png and jpg.
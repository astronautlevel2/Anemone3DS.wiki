## That's great and all, but how can I actually use it?

Anemone3DS is very beginner-friendly and easy to use.
First, you'll have to decide what theme or splash to use.
Don't worry, there's plenty to choose from! A good source for themes and splashes is [Theme Plaza](https://themeplaza.eu).

Once you've decided what to use, you need to put them on your 3DS' SD card. There are two ways to do so:

### Putting the files on your SD card with an adaptor / FTP

If you want to put them on your SD card with either an adaptor or via FTP, you need to have two folders on the SD card:
`\Themes` and `\Splashes`. Once those are created (Anemone automatically creates them on first run), just drag and drop your theme and splash ZIP files into their respective folders. After that, insert the SD back into your 3DS and run Anemone.

### Scanning a QR code

If you want to put them on your SD card via a QR code (Theme Plaza supports that!), just press 'R' to open the QR scanner in Anemone and then 'L' to scan.

### Single installation

To install a theme, simply press 'A' whilst having the theme you want to install selected. To install only the BGM for a theme, press 'X'.
On the other hand, to install a splash screen, press 'L' to switch to splashes mode and then 'A' to install. Press 'X' to delete your current splash screen (if you want to avoid rebooting to the Luma3DS config for whatever reason).

Press 'Y' in either section to preview how a theme/splash will look on your screen.

### Shuffle installation

In shuffle mode, your current theme will change to one of up to 10 different themes on every boot.
To set this up, press 'B' to put a theme onto the shuffle list, and 'B' again to remove it from the list. The number of currently selected shuffle themes (that is, the ones you've selected **on this run**) is shown at the top of the bottom screen, and as previously stated, you can only have up to 10 at a time selected.
Once you've selected between 2 and 10 themes (inclusive), press Select to install the themes as a shuffle.

### Known bugs

* Scanning a theme QR as if it were a splash and vice versa are both possible. Attempting to install either as if it were the other will cause bizarre behaviour such as crashes.
* If you scan a QR code whilst having shuffle themes selected, the shuffle count won't reset and attempting to shuffle install will corrupt your theme extdata. To fix this bug, 
    1. Navigate to the following folder on your SD card: `/Nintendo 3DS/(32 Character ID)/(32 Character ID)/extdata/00000000/`
    2. Delete the corresponding folder for your region:
    * USA: `0000008f`
    * EUR: `00000098`
    * JPN: `00000082`
    * KOR: `000000A9`
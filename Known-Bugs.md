## Known bugs

* Scanning a theme QR as if it were a splash and vice versa are both possible. Attempting to install either as if it were the other will cause bizarre behaviour such as crashes.
* If you scan a QR code whilst having shuffle themes selected, the shuffle count won't reset and attempting to shuffle install will corrupt your theme extdata. This can also occur in rare circumstances seemingly at random. To fix this bug, 
    1. Navigate to the following folder on your SD card: `/Nintendo 3DS/(32 Character ID)/(32 Character ID)/extdata/00000000/`
    2. Delete the corresponding folder for your region:
    * USA: `0000008f`
    * EUR: `00000098`
    * JPN: `00000082`
    * KOR: `000000A9`
* Sometimes shuffle themes will not work, at all - if this is the case, create shuffle management extdata by selecting the stock 'Shuffle Default Themes' setting in Home Menu (see [issue #89](https://github.com/astronautlevel2/Anemone3DS/issues/89)).
* For a currently unknown reason, using shuffle causes BGM to not loop. This can sometimes break BGM on your theme completely, which can be (reportedly) fixed using [Looping Audio Converter](https://github.com/libertyernie/LoopingAudioConverter).
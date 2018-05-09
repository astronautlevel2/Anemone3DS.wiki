## Known bugs

* Scanning a theme QR as if it were a splash and vice versa are both possible. Attempting to install either as if it were the other will cause bizarre behaviour such as crashes.
* In seemingly random (at this point) circumstances, your theme management extdata can become corrupt and your console will boot to a black screen. To fix this, 
  1. Navigate to the following folder on your SD card: `/Nintendo 3DS/(32 Character ID)/(32 Character ID)/extdata/00000000/`
  2. Delete the corresponding folder for your region:
     * `USA: 000002cd`
     * `EUR: 000002ce`
	 * `JPN: 000002cc`
* Sometimes shuffle themes will not work, at all - if this is the case, create shuffle management extdata by selecting the stock 'Shuffle Default Themes' setting in Home Menu (see [issue #89](https://github.com/astronautlevel2/Anemone3DS/issues/89)).
* ~~For a reason currently under investigation, shuffled themes won't loop their BGM. This can sometimes break BGM on particular themes entirely, which can be (reportedly) fixed using [Looping Audio Converter](https://github.com/libertyernie/LoopingAudioConverter).~~  
Note: this has been fixed as of the next release (note added 2018-05-09).

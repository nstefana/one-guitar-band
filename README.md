# One Guitar Band

One Guitar Band is a real-time stand alone application that allows the user to produce complete musical arrangements using only a guitar and a computer.
The system incorporates several sound production functionalities, including that of a looper. At each repetition of the loop, the user can interact with either one of the following sound production mechanisms:

* Guitar production: perform a mono or stereo recording of the guitar sound.
* Drum production: stimulate the guitar through percussive gestures to produce drum samples (or cymbals) and arrange them in time to compose the rhythmic part.
* Bass production: single notes played on the first 3 strings of the guitar (covers the range from E2 to A3) are transformed into bass sound.
* Modulation: a prerecorded guitar layer can be modulated in amplitude and/or in frequency, so as to produce rhythmic and melodic patterns of unique sonic character.



The main interface of One Guitar Band:



<p align="center">

&#x20; <img src="screenshots/GUI_dec2026.png" width="700">

</p>



## Important attributes

* The program works with any ordinary acoustic or electric guitar.
* Up to 4 different Guitar, Modulation, Drums and Bass layers can be generated.
* The sound of Drums, Cymbals and Bass can be customized to a large degree through wavetable selection and sound synthesis parameter tuning.
* Post processing: optionally the user can correct any temporal inaccuracies by quantizing the produced Drums and Bass sequence.
* Load and save functionalities: the user can save all system settings and recorded/produced instruments. At a later point, he/she can recall that data to continue working on the composition.
* Exporting to DAW: selected layers from selected instruments can be exported as .wav files. The user can then import these files in the DAW of his/her preference to work towards the final production.
* Song Sections: The song arrangement can be instantly modified with the click of a single button on the GUI or from an external MIDI device.
* Drum model customization: through a simple training procedure, the user can specify custom gestures for the drum production model.
* Flexibility: All functionalities can be controlled from the GUI, most important functionalities can be triggered also from an external MIDI controller.

## Requirements

* Windows 10/11 (64-bit) or macOS (Intel and Apple Silicon)
* An audio interface with at least two inputs and two outputs
  * Windows: ASIO-compatible audio driver
  * macOS: Core Audio-compatible audio interface
* Sampling rate of 48000 or 44100 Hz
* Buffer size of 64 samples or higher


## One Guitar Band Version 1.0

This repository contains a first release of One Guitar Band as a standalone WINDOWS or macOS application.  The application will run with limitations, but we can offer a completely unlocked version to a limited number of users for FREE. This offer is for a limited number of users and a first-come first-served approach will be followed.

## Trial limitations

* Trial expires on: March 31, 2027
* Short muting occurs every 18 seconds
* Export and Save functionalities are disabled

## Download for WINDOWS (no installation required)

* Download "OGB_WINDOWS.zip".
* Unzip the folder and save it somewhere on your hard disk, e.g. in C:/. Avoid placing the OGB folder inside C:/Program Files or other protected system directories, as Windows may restrict the application's ability to write files and save user data.
* Double click **OneGuitarBand.exe** inside the **OGB** folder to run the program.
* **Note:** Windows may display a security warning when OGB is launched for the first time. If this occurs, select **More info** and then **Run anyway** to allow OGB to launch.

## Download for macOS (no installation required)

* Download "OGB_macOS.zip".
* Unzip the folder and save it somewhere on your hard disk, e.g. in your home folder. Avoid placing the OGB folder inside protected system directories, as macOS may restrict the application's ability to write files and save user data.
* Double click **OneGuitarBand.app** inside the **OGB** folder to run the program.
* **Note:** macOS may display a security warning when OGB is launched for the first time. If this occurs, go to **System Settings → Privacy & Security**, scroll down to the Security section and select **Open Anyway** to allow OGB to launch.
* When prompted, allow OGB to access the microphone. This permission is required for OGB to receive audio from your guitar through your audio interface.


## Access to the unlimited version

* At the lower left corner of the GUI your machine ID will be printed. Copy the machine ID and send it to us at onegtrband@gmail.com.
* Within 24h you will be notified by email to download OneGuitarBand once more and use it to replace the existing one in your hard disk. The application will then run without any limitations.

## User Guide

[Download the User Guide](docs/userGuide_ENG.pdf)

## Watch video demos

[One Guitar Band YouTube Channel](https://www.youtube.com/@oneguitarband)

## Third party libraries

One Guitar Band incorporates and relies on several excellent open-source libraries:

* JUCE – Cross-platform C++ framework used for audio processing, user interface development, and audio device management.
* RTNeural – Lightweight neural network inference library used for real-time machine learning processing.
* Signalsmith Stretch – High-quality time-stretching and pitch-shifting library used for audio transformation.


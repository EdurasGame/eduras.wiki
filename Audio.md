About
=====

Sounds and music are very relevant parts of the game even if that amount of impact is not always directly noticed. This document explains how to use audio in the game.

Audio files
===========

For sound- and musicfiles we use the free [Ogg vorbis](http://de.wikipedia.org/wiki/Vorbis) format. All sound files are located in `/res/audio` folder and are divided into music and sound effects.

If you want to include audio that is not in ogg-format, you can use the free [SoundConverter](http://soundconverter.org/) tool to convert it.

> **Important**
>
> Make sure you only use files you own or have rights to use. If files require a license or some acknowledgement, please put it into the `license.txt` file in the audio folder.

Sound effects
=============

add a sound file
----------------

To be able to be played, each soundfile must have a corresponding enum-value in `SoundMachine.SoundType`. So, create an enum-value and give it the filename of the sound as parameter.

Play
----

The `ClientEffectHandler` is responsible for triggering client-side audiovisual effects. To play a sound effect, simply call one of the three static methods of the `SoundMachine` class there.

-   `play(SoundType)` - plays a sound with default settings.

-   `play(SoundType, float)` - plays a sound with given [pitch](http://en.wikipedia.org/wiki/Pitch_%28music%29)

-   `play(SoundType, float, float)` - plays a sound with given pitch and volume.

Music
=====

coming soon

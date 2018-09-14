# Text-to-speech using Mary TTS

The blend shapes used by the MaryTTSController are generated during the YALLAH setup, in Blender, and all of them start with the `phoneme_` prefix.
The Blender code generating the phonemes is in `BlenderScripts/addons/yallah/features/MaryTTS/Setup.py`.

At run-time, in Unity, the text-to-speech functionality uses a remote [MaryTTS](http://mary.dfki.de/) server.

You must run an instance of MaryTTS locally on your machine or on a server of your choice.
The Mary TTS sever is used through an HTTP interface.
You can test if the MaryTTS server works by opening the web interface with your browser, e.g.: http://mary.dfki.de:59125/.

The text-to-speech is implemented using Haxe code and a C# adapter.

The C# adapter is in the Unity project `YALLAH/Scripts/tts/MaryTTSController.cs`. The adapter takes a text as input and sends two requests to the MaryTTS server, to get:

* The `realised_durations` table;
* The WAV audio file.

The adapter will:

* start playing the audio using the Unity API;
* ask the tts _core logic_ to parse the realised_duration table in order to compute the weights of the blend shapes of the mouth.

The core logic is found in `YALLAH/Scripts/haxe_lib/MaryTTSBlendSequencer`. It is a translation of the original haxe file `SharedHaxeClasses/MaryTTSBlendSequencer.hx`.

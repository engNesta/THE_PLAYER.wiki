Welcome to the THE_PLAYER wiki!

Here I'm sharing the process for my future self. 

Process on building the player:

1. Standalone App creation with Audio Functionalities (Classes: Component & AudioAppComponent)
2. Plugin Loading (Classes: FileChooser)
3. Plugin Info Check (Classes: PluginDescription)
4. Plugin Hosting (Classes: AudioPluginFormatManager, std::unique_ptr<AudioPluginInstance>,  OwnedArray, AudioPluginFormat, KnownPluginList)
5. Plugin Gui Visibility (Classes : AudioProcessorEditor)
6. Plugin Audio output (Classes: ) - Methods: prepareToPlay, getNextAudioBlock, releaseResources
7. Plugin events output (Classes: MidiInput , MidiInputCallback , MidiMessageCollector)


# Music and Sound Effects

## Format

All games support using the [Archimedes Tracker](https://github.com/libxmp/libxmp/blob/master/docs/formats/archimedes_tracker.txt) module format for music and sound effects.

Some later games use a custom variant of ArcTracker that allows compression of individual chunks. Each compressed element is contained within a "COMP" chunk. The chunk contains a single word that describes the method used. This is followed by the chunk header for the decompressed chunk, and finally the compressed data. The following compression methods are known to exist:

- Method 1 uses LZW compression.
- Method 2 uses [GSM](https://wiki.multimedia.cx/index.php/GSM) compression.
- Method 3 generates a blank sample. No chunk follows.
- Method 4 uses [IMA ADPCM](https://wiki.multimedia.cx/index.php/IMA_ADPCM) compression. No header is provided in the ADPCM data - 0 is used for the initial state values and the data is decompressed in one go.

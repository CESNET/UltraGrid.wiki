You can use some predefined capture filters to modify captured audio. Basic usage is following:

`uv --audio-filter <filter>[:<params>][#<filter>[:<params>]]... -s <audio_cap> <receiver>`


delay
-----

Adds a delay, specified in milliseconds, to captured audio. Sample usage:

`uv --audio-filter delay:1000`

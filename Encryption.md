You can encrypt both video and audio with 128-bit AES CTR encryption. Use is simply to pass `--encryption` option:

`uv -t `<vidcap>` -s `<audcap>` --encryption `<key_material>` `<receiver>

And to receiver to pass the same password

`uv -d `<display>` -r `<audio_playback>` --encryption `<key_material>` `<sender>

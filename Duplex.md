It is also possible to use one machine for both sending and receiving via UltraGrid. This is viable either for synchronous communication (Videoconferencing...) or testing purposes (Later).

To use ultragrid as both, simply use both sender and receiver parameters.

Either with the same card as sender and receiver (please note that not all models support duplex operation):

`./uv -d somecard -t somecard:0:4:RGB example.com`

Or with a different card for different actions.

`./uv -d somecard -t someothercard:0:4:RGB example.com`

If you need just to test UltraGrid locally - you can use it as a self-loop - one machine can act as a sender and receiver of the SAME DATA. This way, you can test whether your machine is capable of handling UltraGrid without having to hassle with actual network link.

This is done simply by inserting the testing machine IP in place of the remote IP:

`./uv -d gl -t somecard:0:4:RGB `<this_machine_IP>

# Multi-Channel Call Recording
NGMS (7.3+) supports multi-channel call recording, enabling fine and powerful Speech and A.I. processing post calls.

## Number of channels
Currently, up to 16 channels can be used, however it is recommended to use only 2 (or a maximum of 4) channels to avoid unnecessary CPU overhead.

* Number of channels selection - by program: 

  When starting a new record, indicate the number of channels using the Channels parameter.

  &gt;&gt; Sample request to record using 2 channels:
  ```
  { "method":"POST", "path":"/calls/{callId}/recordMedias", "body": { "Uri":"test.m3u8", "Channels":2 } }
  ```

## Channel selection
When using multiple channels, it is possible to assign the channel used by each participant of a conference call.

The channel is a 1-based index.

* Channel selection - by program:

  When starting a new outgoing call, when accepting or answering an incoming call, indicate the recording channel using the RecordChannel parameter.

  &gt;&gt; Sample request to create a new outgoing call using the recording channel #1:
  ```
  { "method":"POST", "path":"/calls", "body": { "ToUri":"callto:2001", "RecordChannel":1 } }
  ```

  The recording channel can also be changed at any time, with a recordMediaSetChannel request, indicate the recording channel using the RecordChannel parameter.

  &gt;&gt; Sample request to use the recording channel #2:
  ```
  { "method":"POST", "path":"/calls/{callId}/recordMediaSetChannel", "body": { "RecordChannel":2 } }
  ```

## Mono Tracks tagging
When recording using multiple channels, the WAVE segments generated include the WAVEFORMATEXTENSIBLE extension with dwChannelMask set to 0 to tag the channels as representing multiple mono tracks rather than the speaker positions of a spatialized sound. This tagging is helpful when playing back audio files, because if the file needs to be converted to mono, the volume adjustment of each channel is performed differently whether channels represent multiple mono tracks or the speaker positions (Stereo, Dolby Surround, ...).

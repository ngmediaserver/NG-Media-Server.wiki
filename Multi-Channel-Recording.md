# Multi-Channel Call Recording
NGMS (7.3+) supports multi-channel call recording, enabling fine and powerful Speech and A.I. processing post calls.

## Number of channels
Currently, up to 16 channels can be used, however it is recommended to keep the numbers of channels as low as possible to avoid unnecessary CPU overhead. Typically, 2 channels are necessary for phone calls, to track the voice of each participant. This number can be increased to 3 if we consider including a separate channel for call whispering or for possible audio prompts. And to 4 if we include both.

* Number of channels selection - by configuration: 

  In the Administration UI (Media Store > ) or in the configuration database (media_store.json, FormatAudioChannels), the default number of Audio Channels can be set to 1 (Mono, default value) or 2 (Stereo). 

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

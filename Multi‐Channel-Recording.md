# Multi-Channel Call Recording
NGMS (7.3+) supports multi-channel call recording. When recording, it is possible to assign the channel used by each participant of a conference call, enabling more powerful Speech and A.I. processing on recorded conversations.

Currently, up to 16 channels can be used, however it is recommended to use only 2 (or a maximum of 4) channels to avoid unnecessary CPU overhead.

When recording using multiple channels, the WAVE segments generated include the WAVEFORMATEXTENSIBLE extension with dwChannelMask set to 0 to tag the channels as representing multiple mono tracks rather than multiple speaker positions of a spatialized sound. This tagging is helpful when playing back audio files, because if the file needs to be converted to mono, the volume adjustment of each channel is performed differently when channels represent multiple mono tracks or multiple speaker positions (Stereo, Dolby Surround, ...).

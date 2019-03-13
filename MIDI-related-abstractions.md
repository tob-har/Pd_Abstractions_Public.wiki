## MIDI Related Abstractions
***

[--- DOWNLOAD ALL pd ABSTRACTIONS ---](https://github.com/tob-har/Pd_Abstractions_Public/archive/master.zip)

***

### Documentation

1. [midi_cc_relative_arturia_beatstep.pd](https://github.com/tob-har/Pd_Abstractions_Public/blob/master/midi_cc_relative_arturia_beatstep.pd)

Read out the relative mode #1 from Arturia Beatstep controllers. Works for other relative mode MIDI CC controllers, too. 


2. [midi_poly_aftertouch_arturia_beatstep.pd](https://github.com/tob-har/Pd_Abstractions_Public/blob/master/midi_poly_aftertouch_arturia_beatstep.pd)

Read out polyphonic aftertouch note per note as stream of 0 to 127 values. So it is easy to use single notes aftertouch values as MIDI CC controller or otherwise.

3. [midi_note_dispatcher.pd](https://github.com/tob-har/Pd_Abstractions_Public/blob/master/midi_note_dispatcher.pd)

Take MIDI Note input (Note Nr & Velocity) from one MIDI channel and distribute to several different output channels. With this tool you can, for example spread notes between different synths listening to different MIDI channels, or play different layers of one instrument-rack (or sth. similar).
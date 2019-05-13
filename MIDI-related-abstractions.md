## MIDI Related Abstractions
***

[--- DOWNLOAD ALL pd ABSTRACTIONS and help files ---](https://github.com/tob-har/Pd_Abstractions_Public/archive/master.zip)

***

### Documentation

1. [ctlin_rel_64.pd](https://github.com/tob-har/Pd_Abstractions_Public/blob/master/ctlin_rel_64.pd)

Read out relative MIDI CC values. This example features relative mode #1 from Arturia Beatstep controllers, but works for other relative mode MIDI CC controllers, too.


[ctlin_rel_127.pd](https://github.com/tob-har/Pd_Abstractions_Public/blob/master/ctlin_rel_127.pd) features Arturia Beatsetp Relative Mode #2.

[ctlin_rel_16.pd](https://github.com/tob-har/Pd_Abstractions_Public/blob/master/ctlin_rel_16.pd) features Arturia Beatstep Relative Mode #3.

2. [polyin_to_ctlout.pd](https://github.com/tob-har/Pd_Abstractions_Public/blob/master/polyin_to_ctlout.pd)

Read out polyphonic aftertouch note per note as stream of 0 to 127 values. So it is easy to process or output single notes aftertouch values as MIDI CC controller.

3. [midi_note_dispatcher.pd](https://github.com/tob-har/Pd_Abstractions_Public/blob/master/midi_note_dispatcher.pd)

Take MIDI Note input (Note Nr & Velocity) from one MIDI channel and distribute to several different them output channels. With this tool you can, for example spread notes between different synths listening to different MIDI channels, or play different layers of one instrument-rack (or sth. similar).
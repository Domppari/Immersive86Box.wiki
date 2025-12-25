# Adding floppy drive sample set to 86box

You're in correct place if you're keen to write and new floppy disk (FDD) sounds sample set for the 86box! The following things need to happen for it to succeed. I will later elaborate each section in more detail.

## Creation of an FDD sample set requires
1. FDD sound recordings from an actual drive
2. Edit the FDD sound samples by cutting only the relevent parts and save/export to disk
3. Add new sample set to assets/sounds/fdd/fdd_audio_profile.cfg configuration

## 1. Recording FDD sounds from a real drive

86box sample set requires following samples to be present.
- Seek samples from track 0 to 1 to 2 to 3...to 78 to 79. (on a 80 track drive)
- Seek samples from track 79 to 78 to 77...to 0. (on a 80 track drive)
- Spindle motor startup sample
- Spindle motor stopping sample
- Spindle motor running sample
- Optional: BIOS POST FDD test specific samples

Sample recordings can be in any format that your audio editor accepts. **The final edited samples need to be in Signed 16-bit PCM WAVE format in 48000Hz and preferably mono.**

Best tool to produce all the required FDD seeks from the real drive is PCDoctor v1.7 or v1.9. PCDoctor will go through various FDD tests, but we only need the high/low seek test and funnel seek test. The high/low seek test seeks from bottom track to maxtrack and back. We'll get the 0->79 and 79->0 from this test. The funnel tests does seek from 0 up to 79, 79 down to 1, 1 up to 78, 78 down to 2 and so on until the up/down seeks meet in the middle and go in the other direction and eventually get back 78 down to 1, 1 up to 79 and finally 79 down to 0. In this test we get all the samples we need.

As an option, you can also record BIOS POST test specific samples if you want to get really authentic.


## 2. Editing the samples for 86box

Following screenshot contains first two tests from a PCDoctor recording and indicates the sections we're interested in.
<img width="1838" height="258" alt="image" src="https://github.com/user-attachments/assets/4d546164-c5fe-4aed-a185-8a4d9d9ed214" />

First lets get the 0->79 and 79->0 samples. Following screenshots a section the 0-79 and 79-0 seeks are zoomed in to the view and split into separate clips.
<img width="1586" height="200" alt="image" src="https://github.com/user-attachments/assets/21474645-084c-4588-8b90-98d772af5872" />

Usually at this point I create a separate track where I copy and paste all the seek clips and name the clips "79up", 79down". Then I start clipping the funnel test samples. I'll skip the first 0->79 and start from 79->1, 1->76 and so on. I'll clip the samples and name them.
<img width="2556" height="152" alt="image" src="https://github.com/user-attachments/assets/84e411bc-d3d9-49e2-b41b-30d5e230832e" />

After a splitted track to seek clips and named the clips, I usually edited each clip so that excess audio is removed and then used "Fade Out"-effect at the end of the clip to fade out last maybe couple of milliseconds. The idea here is that we don't want to cut too much as the track seek sound has small echo and if we cut the clip too short the resulting sample also sounds like it was cut in the end. Fading out also helps to reduce the "hard cut".

Here I've cut and removed excess parts of the seek clips.
<img width="1826" height="180" alt="image" src="https://github.com/user-attachments/assets/6943b27a-c776-41f8-8fda-22633a268f7c" />

And applied the Fade out -effect at the end of each clip.
<img width="1814" height="180" alt="image" src="https://github.com/user-attachments/assets/4918744c-f8c6-4791-a24a-915c4361cc8f" />

After each clip sounds good and I'm happy with all the clips I'll export each clip separately (haven't found a better solution for this) by selecting the clip and hitting CTRL+SHIFT+E. Name the clip preferably in this format:   
[MAKE]_[DISKSIZE]_[MODEL]_[CAPACITY]_[MAXTRACKS]tracks_[TRACKSEEKCOUNT][SEEKDIRECTION].wav

For Example:
- MAKE: Epson
- DISKSIZE: 3.5/5.25
- MODEL: SD-800
- CAPACITY: 2.88M/1.44M/1.2M/720k...
- MAXTRACKS: 40/80
- TRACKSEEKCOUNT: 1...79
- SEEKDIRECTION: up/down

"Epson_3.5_SD-800_1.44M_80tracks_78down.wav"

Notice also the settings in the export dialog:

<img width="648" height="664" alt="image" src="https://github.com/user-attachments/assets/e50ad62a-dc6a-45ef-97e8-b8c0b915f21b" />

Similarly you can clip the spindle motor starting sound, stopping sound and running sound. The running sound being the most important of these as you need to set the loop-mode active in Audacity and hear it by ear. The motor loop sound should not be too short - as it will start to sound really monotone and repeating, and not too long. Length from one second to maybe 1.5 seconds usually is a good choice.

Spindle motor start and stop sound are typically much shorter.

Ready sample clips should be stored to "assets/sounds/fdd/[similar folder name as in filename]"
E.g. "assets/sounds/fdd/Epson_3.5_SD-800_1.44M_80tracks/"

## 3. Adding samples to the FDD audio profile configuration file

After you have all the samples ready you can start to add a new audio profile in the fdd_audio_profiles.cfg found in "/assets/sounds/fdd/". Add a new Profile section with running number identifier and fields as follows:
<img width="2754" height="300" alt="image" src="https://github.com/user-attachments/assets/a1f5a1c8-82e6-4541-9a50-ea2373bb6e9a" />
...
<img width="2674" height="125" alt="image" src="https://github.com/user-attachments/assets/f17c0a18-9cfd-47a3-adbf-4ed9572d6be4" />
<img width="300" height="60" alt="image" src="https://github.com/user-attachments/assets/93fb9f7e-848e-48b4-93b2-fb328a297c33" />

...

<img width="300" height="75" alt="image" src="https://github.com/user-attachments/assets/ff23c5a1-0c61-47b3-a198-d05e7bd89f49" />

Add new Profile with unique (counter) id  
```
[Profile "9"]  
id = 9  
```

Add full name and internal name for your profile  
```
name = Alps Electric Co Ltd DF354H148F 3.5" 1.44MB 80 tracks  
internal_name =  Alps_3.5_80t  
```

Add paths to spindle motor audio samples and set desired volume levels  
```
spindlemotor_start_file = assets/sounds/fdd/[Folder]/[Filename]  
spindlemotor_start_volume = 2.0  
spindlemotor_loop_file = assets/sounds/fdd/[Folder]/[Filename]  
spindlemotor_loop_volume = 2.0  
spindlemotor_stop_file = assets/sounds/fdd/[Folder]/[Filename]  
spindlemotor_stop_volume = 2.0  
```

Volume levels can be set to 1.0 if you edit the samples to have to "correct" volume that sound right, but if you're lazy you can change the volume of each sample in the configuration file.  

Add paths to seek samples and set volume levels  
```
seek_up_1track_file = assets/sounds/[Folder]/[Filename]  
seek_up_1track_volume = 2.0  
seek_down_1track_file = assets/sounds/[Folder]/[Filename]  
seek_down_1track_volume = 2.0  
...  
seek_up_79track_file = assets/sounds/[Folder]/[Filename]  
seek_up_79track_volume = 2.0  
seek_down_79track_file = assets/sounds/[Folder]/[Filename]  
seek_down_79track_volume = 2.0  
```

Add seek times for each track
```
seek_1track_time_ms = 30.0
seek_2track_time_ms = 35.0
seek_3track_time_ms = 40.0
...
seek_77track_time_ms = 420.0
seek_78track_time_ms = 430.0
seek_79track_time_ms = 435.0
total_tracks = 80
```

The total_tracks is set to how many samples the profile contains. It can be 40 or 80. The behaviour is undefined, if using other values. Might work, or might not. Feel free to test it out, if you need to have drives with different track sizes.

Now, the setting the seek times for each track is a bit tricky, as the same seek time is used for both up and down seek and their length may vary slighty +-10% on a real drive. What I did was, I opened each up/down sample in Audacity and compared their length and set the seek time maybe 10% shorter of the shorter sample. E.g. If the shorter up sample is 150ms and down sample was 160ms, I would set seek_xxtrack_time_ms = 140ms.

This seek time does not dictate how long the sample is played. The sample is always fully played to the end regardless on what seek time ms setting is set in profile configuration. This seek time ms tells only the FDD to wait that amount of time, before interrupt is returned as the seek is complete and next FDD operation can continue. **Warning: Setting not optimal values here, might break FDD handling on some OS'ses or systems.** So it would be good to test new fdd audio profiles with various systemns, from original IBM PC, PCJr to later systems and also different OS installation, like OS/2, Linux FDD installation medias.

So, why would we allow the next FDD action to continue when the previous seek sample is not yet finished. Usually the rest of the sample is more like vibrations and echoes from the FDD housing, thus next seek operation can continue - it will also take same time for the OS to ask for next seek operation. The time varies up to 15ms - might be even higher on some systems. In the real drive the seek complete signal is given out, even when the actual audio is still echoing in the drive.

There's also optional BIOS POST test specific seek samples.
<img width="2936" height="150" alt="image" src="https://github.com/user-attachments/assets/48f3ddf8-e3dd-40ab-88d2-35ffbf7dff21" />

Possible vendors are:
- amibios
- award
- phoenix
- ibm
- compaq

Although only Award and AMIBIOS have been tested. The BIOS detection relies on finding the string from BIOS ROM.

So why would we need special samples for BIOS POST FDD test scenario. It turns out that the FDD is in very different settings during the system startup or reset, until OS initializes the device. E.g. BIOS POST test might not wait BIOS single seek step test at all, and launch the next seek immediadely after the previous seek is finished, when OS might wait as long as 15ms after the last seek was complete - probably due to stability reasons. This means that using normal single seek sample wouldn't sound correct. BIOS POST specific sample can be set to any track in the limits of the drive.

Note for e.g. AMIBIOS the single seeks are so quick that the samples recorded from the real device are fused together and it's not easy to reproduce the same sound with single seeks. This being the case, the AMIBIOS has special path in the code where when it does 48 track up and 38 tracks down, then it does 10 single seeks down, but in the 86box implementation only the sample for 10->9 track is played and that sample plays actually the whole 10->0 track seek sound. Rest of 9...0 seeks don't play anything, are skipped by the code. So, just to keep in mind that some BIOS POST test sounds cannot be reproduced just be setting single seek samples and call it a day. Hopefully most of them can be reproduced digitally just by using the seek samples from real FDD without any tricks.

Note: Default behaviour for the 86box FDD implementation regarding the BIOS POST test samples are, that if they cannot be found - regular seek samples are used as a fallback. The AMIBIOS only has special tweaks.
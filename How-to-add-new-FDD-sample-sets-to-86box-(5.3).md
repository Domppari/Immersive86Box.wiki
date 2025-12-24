# Adding floppy drive sample set to 86box

You're in correct place if you're keen to write and new floppy disk (FDD) sounds sample set for the 86box! The following things need to happen for it to succeed. I will later elaborate each section in more detail.

## Creation an FDD sample set requires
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
- Optional: BIOS POST tes specific samples

Sample recordings can be in any formet that your audio editor accepts. **The final edited samples need to be in PCM WAVE format, 16-bit, 48000Hz and preferably mono.**

Best tool to produce all the required FDD seeks from the real drive is PCDoctor v1.7 or v1.9. PCDoctor will go through various FDD tests, but we only need the high/low seek test and funnel seek test. The high/low seek test seeks from bottom track to maxtrack and back. We'll get the 0->79 and 79->0 from this test. The funnel tests does seek from 0 up to 79, 79 down to 1, 1 up to 78, 78 down to 2 and so on until the up/down seeks meet in the middle and go in the other direction and eventually get back 78 down to 1, 1 up to 79 and finally 79 down to 0. In this test we get all the samples we need.

As an option, you can also record BIOS POST test specific samples if you want to get really authentic.


## 2. Editing the samples for 86box

Following screenshot contains first two tests from a PCDoctor recording and indicates the sections we're interested in.
<img width="1838" height="258" alt="image" src="https://github.com/user-attachments/assets/4d546164-c5fe-4aed-a185-8a4d9d9ed214" />

First lets get the 0->79 and 79->0 samples. Following screenshots a section the 0-79 and 79-0 seeks are zoomed in to the view and split into separate clips.
<img width="1586" height="200" alt="image" src="https://github.com/user-attachments/assets/21474645-084c-4588-8b90-98d772af5872" />

Usually in this point a create a separate track where I copy and paste all the seek clips and name the clips "79up", 79down". Then I start clipping the funnel test samples. I'll skip the first 0->79 and start from 79->1, 1->76 and so on. I'll clip the samples and name them.
<img width="2556" height="152" alt="image" src="https://github.com/user-attachments/assets/84e411bc-d3d9-49e2-b41b-30d5e230832e" />

After a splitted track to seek clips and named the clips, I usually edited each clip so that excess audio is removed and then used "Fade Out"-effect at the end of the clip to fade out last maybe couple of milliseconds. The idea here is that we don't want to cut too much as the track seek sound has small echo and if we cut the clip too short the resulting sample also sounds like it was cut in the end. Fading out also helps to reduce the "hard cut".

Here I've cut and removed excess parts of the seek clips.
<img width="1826" height="180" alt="image" src="https://github.com/user-attachments/assets/6943b27a-c776-41f8-8fda-22633a268f7c" />

And applied the Fade out -effect at the end of each clip.
<img width="1814" height="180" alt="image" src="https://github.com/user-attachments/assets/4918744c-f8c6-4791-a24a-915c4361cc8f" />

After each clip sounds good and I'm happy with all the clips I'll export each clip separately (haven't found a better solution for this) by selecting the clip and hitting CTRL+SHIFT+E. Name the clip preferably in this forma:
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

Similarly you can clip the spindle motor starting sound, stopping sound and running sound. The running sound being the most important of these as you need to set the loop-mode active in Audacity and hear it by ear. The motor loop sound should not be too short - as it will start to sound really monotone and repeating, and not too long. Lenth from one second to maybe 1.5 seconds usually is a good choice.

Spindle motor start and stop sound are typically much shorter.

Ready sample clips should be stored to "assets/sounds/fdd/[simuiar folder name as in filename]"
E.g. "assets/sounds/fdd/Epson_3.5_SD-800_1.44M_80tracks/"

## 3. Adding samples to the FDD audio profile configuration file

After you have all the samples ready and can add new audio profile in the fdd_audio_profiles.cfg found in "/assets/sounds/fdd/". Add a new Profile section with running number identifier and fields as follows:

`code`

[Profile "9"]
id = 9
name = Alps Electric Co Ltd DF354H148F 3.5" 1.44MB 80 tracks
internal_name = Alps_3.5_80t
spindlemotor_start_file = assets/sounds/fdd/3.5_Alps_Electric_Co_Ltd_DF354H148F_1.44M_80tracks/3.5_Alps_Electric_Co_Ltd_DF354H148F_1.44M_80tracks_motor_start.wav
spindlemotor_start_volume = 2.0
spindlemotor_loop_file = assets/sounds/fdd/3.5_Alps_Electric_Co_Ltd_DF354H148F_1.44M_80tracks/3.5_Alps_Electric_Co_Ltd_DF354H148F_1.44M_80tracks_motor_loop.wav
spindlemotor_loop_volume = 2.0
spindlemotor_stop_file = assets/sounds/fdd/3.5_Alps_Electric_Co_Ltd_DF354H148F_1.44M_80tracks/3.5_Alps_Electric_Co_Ltd_DF354H148F_1.44M_80tracks_motor_stop.wav
spindlemotor_stop_volume = 2.0
seek_up_1track_file = assets/sounds/fdd/3.5_Alps_Electric_Co_Ltd_DF354H148F_1.44M_80tracks/3.5_Alps_Electric_Co_Ltd_DF354H148F_1.44M_80tracks_1up.wav
seek_up_1track_volume = 2.0
seek_down_1track_file = assets/sounds/fdd/3.5_Alps_Electric_Co_Ltd_DF354H148F_1.44M_80tracks/3.5_Alps_Electric_Co_Ltd_DF354H148F_1.44M_80tracks_1down.wav
seek_down_1track_volume = 2.0
seek_up_2track_file = assets/sounds/fdd/3.5_Alps_Electric_Co_Ltd_DF354H148F_1.44M_80tracks/3.5_Alps_Electric_Co_Ltd_DF354H148F_1.44M_80tracks_2up.wav
seek_up_2track_volume = 2.0
seek_down_2track_file = assets/sounds/fdd/3.5_Alps_Electric_Co_Ltd_DF354H148F_1.44M_80tracks/3.5_Alps_Electric_Co_Ltd_DF354H148F_1.44M_80tracks_2down.wav
seek_down_2track_volume = 2.0
...
seek_up_77track_file = assets/sounds/fdd/3.5_Alps_Electric_Co_Ltd_DF354H148F_1.44M_80tracks/3.5_Alps_Electric_Co_Ltd_DF354H148F_1.44M_80tracks_77up.wav
seek_up_77track_volume = 2.0
seek_down_77track_file = assets/sounds/fdd/3.5_Alps_Electric_Co_Ltd_DF354H148F_1.44M_80tracks/3.5_Alps_Electric_Co_Ltd_DF354H148F_1.44M_80tracks_77down.wav
seek_down_77track_volume = 2.0
seek_up_78track_file = assets/sounds/fdd/3.5_Alps_Electric_Co_Ltd_DF354H148F_1.44M_80tracks/3.5_Alps_Electric_Co_Ltd_DF354H148F_1.44M_80tracks_78up.wav
seek_up_78track_volume = 2.0
seek_down_78track_file = assets/sounds/fdd/3.5_Alps_Electric_Co_Ltd_DF354H148F_1.44M_80tracks/3.5_Alps_Electric_Co_Ltd_DF354H148F_1.44M_80tracks_78down.wav
seek_down_78track_volume = 2.0
seek_up_79track_file = assets/sounds/fdd/3.5_Alps_Electric_Co_Ltd_DF354H148F_1.44M_80tracks/3.5_Alps_Electric_Co_Ltd_DF354H148F_1.44M_80tracks_79up.wav
seek_up_79track_volume = 2.0
seek_down_79track_file = assets/sounds/fdd/3.5_Alps_Electric_Co_Ltd_DF354H148F_1.44M_80tracks/3.5_Alps_Electric_Co_Ltd_DF354H148F_1.44M_80tracks_79down.wav
seek_down_79track_volume = 2.0
seek_1track_time_ms = 30.0
seek_2track_time_ms = 35.0
...
seek_77track_time_ms = 420.0
seek_78track_time_ms = 430.0
seek_79track_time_ms = 435.0
total_tracks = 80

Optional BIOS vendor specific BIOS POST test samples, e.g. AMIBIOS:
amibios_post_seek_up_48track_file = assets/sounds/fdd/3.5_Alps_Electric_Co_Ltd_DF354H148F_1.44M_80tracks/3.5_Alps_Electric_Co_Ltd_DF354H148F_1.44M_80tracks_post48up.wav
amibios_post_seek_up_48track_volume = 2.0
amibios_post_seek_down_38track_file = assets/sounds/fdd/3.5_Alps_Electric_Co_Ltd_DF354H148F_1.44M_80tracks/3.5_Alps_Electric_Co_Ltd_DF354H148F_1.44M_80tracks_post38down.wav
amibios_post_seek_down_38track_volume = 2.0
amibios_post_seek_down_1track_file = assets/sounds/fdd/3.5_Alps_Electric_Co_Ltd_DF354H148F_1.44M_80tracks/3.5_Alps_Electric_Co_Ltd_DF354H148F_1.44M_80tracks_post10-0.wav
amibios_post_seek_down_1track_volume = 2.0
amibios_post_seek_48track_time_ms = 300.0
amibios_post_seek_38track_time_ms = 250.0
amibios_post_seek_1track_time_ms = 10.0
`code`


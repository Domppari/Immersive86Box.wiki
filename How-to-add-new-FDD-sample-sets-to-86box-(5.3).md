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




- From 0...79 up
- From 79...0 down
- Spindle engine startup
- Spindle engine shutdown
- Spindle engine running
- Optionally BIOS specific POST test samples

- So you basically end up with 79 up samples and 79 down samples, which is 158 samples.
- These samples need to be in WAV format, 16-bit, 48000KHz PCM preferably mono samples

TODO: Record with PCDoctor 1.7/1.9
- Full-seek
- Funnel-test

TODO: Editing the recording with Audacity
- Cut all seek samples to individual clips
- Name clips: up79, down78, up77...etc.
- Fine-tune all clips to correct length
- Possible fade-out effects per clip
- Cut FDD motor sound to separate clip and verify it's a good loop
- Export each clip to a WAV file with a proper name DrivePhysSize_DriveModel_DriveMake_DriveCapacity_DriveTracks.wav
  - E.g. Panasonic_JU256_1.2MB_80tracks_seek_up1.wav
- Add the exported clips to "assets/sounds/fdd/DrivePhysSize_DriveModel_DriveMake_DriveCapacity_DriveTracks" -folder

TODO: Update audio profiles configuration file
- Add new profile with proper full name and internal name
- Add correct paths to sample files and set volume levels
- Add correct track count
- Update seek_track#_time_ms, check length of each clip and set the ms to around 10% smaller value
  - E.g. if seek_10up/seek_10down clips are around 80ms length, value on seek_track10_time_ms should be aroun 70ms-75ms

TODO: Add screenshots of each step



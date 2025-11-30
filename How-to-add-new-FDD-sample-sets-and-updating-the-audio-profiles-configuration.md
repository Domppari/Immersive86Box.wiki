Coming...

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



Welcome to the mupaduw/DelugeFirmware wiki

first build with globally disabled timestretch ....

 - FIRMWARE_4P1P4_MUPADUW_TS

## TEST TODO (7 SEG only)

### T1 with FIRMWARE_4P1P4_MUPADUW_TS record two short but different length audio tracks in, then
 - check:
    - neither is stretched
    - BPM detection works on both but has no impact on TS of either
 - check: 
    - file reversal works
    - loop trimming works

### T2 with Official 4.0.1 7SEG
 - check stretching active as expected (one or both are stretched, depending on chosed BPM)
 - what happens with track length change (using first audio track??)
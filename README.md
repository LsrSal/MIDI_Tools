# MIDI_Tools

So far only couple tools:
- midi_time_code_mtc_generator.html is a precision MTC generator. Can be used for deep testing of MTC issues, and to run the whole show. It has unique feature of using Windows look-ahead message scheduling for MIDI adapters, yielding much tighter MTC clock than most other software solutions. **This is the only software MTC generator (that I am aware of) that let very picky MOTU MTP (*, I, II, AV) to lock on MTC.** (if your hardware is capable at all)
- MTC+SPP reader.html is a full screen MTC and SPP display. Studio/session helper?

- Another one of my projects is MIDI adapter throughput performance tester, for low level technical details: https://github.com/LsrSal/MIDI_throughput

I run all WebMIDI tools in Edge on Windows from local file. Other platforms or browsers may have some limitation. 

<img width="1604" height="1641" alt="Screenshot" src="https://github.com/user-attachments/assets/dfc7c40f-92bc-4b52-a588-608c1fb764b8" />






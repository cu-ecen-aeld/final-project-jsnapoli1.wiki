# Overview
This page provide's an overview of Jack Napoli's contribution to the AESD Final Project

# Video Outline
See [Video Here](https://youtu.be/Q0ivzpGNUCY)

The video demonstrates:
- Required items for the PageSpeak system
- Proper setup of camera with respect to content
- Operation of the system
  - Press button
  - See green light on camera
  - wait a few moments and hear audio of page read
- Challenges
- Lessons Learned

# Challenges
My most difficult challenge when implementing this project were:
- The audio from espeak seems to be borderline unreasonable. I could not figure out how to improve the OCR -> TTS. This issue was not displayed on Muthuu's system which made things confusing to debug.
- Certain packages were stated to be included in Yocto but actually were not. Debugging mounted volumes was interesting, but Claude Code helped discover bugs that would have taken much longer for me to find by hand.
# Lessons Learned
The most important topics I learned from this project were:
- The value of working on a team using a platform like GitHub Projects, where two users need to be in constant communication to ensure visibility.
- How unpredictable some builds are based on architecture. Everything can work perfectly in Qemu but then fail on hardware
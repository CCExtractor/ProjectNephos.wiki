## High level overview

We have, in a Spanish university, a number of TV channels that are broadcast to the whole university via IPTV. We want to use these broadcasts, which are freely available to anyone in the university, to record some interesting programs (with multicat), compress them (with FFMpeg), generate subtitles (with CCExtractor) and upload everything to a long term repository somewhere else.

### Base requirements:

a) A way to define what to record (currently we use cron, which to be
honest sucks)  
b) The actual recording and processing, which is  
b.1) [[Record with multicat (this is just "call a program")]]  
b.2) Compress, with ffmpeg  
b.3) Extract subtitles, with ccextractor  
b.4) Run 2 or 3 more tools that adjust the recordings (I will provide this)  
b.5) Upload the generated files via FTP  
b.6) Delete uploaded files  
c) Proper logging and monitoring (specifically, watch out for 
available disk space, errors in capture, errors in upload and so on)  

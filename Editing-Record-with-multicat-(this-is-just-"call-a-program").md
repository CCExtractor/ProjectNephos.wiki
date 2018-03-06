## Using multicat to record a stream

This is trivial. Multicat will read the multicat stream and save a transport stream (.ts) file that can later by processed with FFmpeg, or played with VLC, or have the subtitles extracted with CCExtractor, etc. 

multicat is already installed in the server, and anyway it's now packaged with most linux distributions.  

A simple usage:

```
multicat -u @239.255.20.1:1234 /tmp/TVE1.ts
```

-u is mandatory for all streams (means "source has no RTP header", which is the case here).  

239.255.20.1:1234 => Multicast stream IP and port  
/tmp/TVE1.ts => Output file  

It's safe to stop multicat with kill. The generated .ts file will be valid. So this:

```
timeout 600 multicat -u @239.255.20.1:1234 /tmp/TVE1.ts
```

Produces a 10 minute recording of the channel TVE1.  
Note that multicat has its own parameter to define recording length but it's specified on 27 MHz units which is quite inconvenient for us).  



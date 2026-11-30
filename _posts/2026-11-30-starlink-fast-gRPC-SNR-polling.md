---
date: 2026-11-30 01:13:00
layout: post
title: "Starlink Engineering Close to the Shannon Limit. Ultra-Fast gRPC SNR Polling Reveals Terminal Handover and Other Infos"
thread: 2026113065
categories: starlink
tags:  Starlink Spectrum-Efficiency Shannon-Limit Channel-Capacity SpaceX Satellite Downlink Terminal SNR gRPC Signal-to-Noise-Ratio firmware
---

In April 2025, Starlink terminal firmware removed the gRPC field phyRxBeamSnrAvg, which reported the received signal-to-noise ratio (SNR). 
In November 2026, Oleg reported that a new OTA firmware update had restored SNR reporting, this time through the signalQuality field. 
Values between 0 and 1 correspond to SNR values between 0 and 10 dB.

I think, The 10 dB value is only a reporting limit. It does not necessarily mean that the actual maximum SNR is 10 dB.

Here is why.

From my previous series analyzing Starlink's OFDM patents, we know that Starlink's max spectral efficiency of approximately 5 bit/s/Hz.

According to the Shannon channel capacity formula:C =B log2(1+S/N) ,
When the SNR is 10 dB, the theoretical channel capacity is only 3.46 bit/s/Hz. 
To achieve the patent's target spectral efficiency of 5 bit/s/Hz, the theoretical SNR must be approximately 31, or 14.91 dB.

Of course, even with capacity-approaching LDPC codes similar to those used in 5G, practical implementation losses can range from fractions of a decibel to several decibels. 
Therefore, achieving peak downlink throughput should require an SNR of at least 15 dB.

Interestingly, early SNR recordings published in a video from the open-source project LEOViz show a peak downlink SNR of approximately 15.x dB.

![](../media/starlink-ut-rx-snr-leoviz-before-2025-April.png)

This peak SNR of 15.x dB is an excellent match for the theoretical analysis above, based on the Shannon channel capacity and Starlink's 5 bit/s/Hz spectral efficiency. 
It provides further evidence that Starlink's engineering implementation may operate relatively close to the Shannon limit in ideal case.

Since the November 2026 firmware update has new way to report SNR, although the new signalQuality field does not appear to provide the same direct received-SNR measurement 
available before April 2025, it is still worth investigating.

Using AI-assisted vibe coding, a gRPC polling program with a GUI called dishy_monitor has been developed. You can download it here (to save your token):

https://github.com/JiaoXianjun/starlink

A demonstration video of the program is also available.

<video controls preload="metadata" playsinline
       style="width: 100%; max-width: 900px; height: auto;">
  <source src="/media/starlink-ut-SNR-polling-1-worker-1GEther.mp4"
          type="video/mp4">
  Your browser does not support HTML5 video.
  <a href="/media/starlink-ut-SNR-polling-1-worker-1GEther.mp4">Download the video</a>.
</video>

[starlink-ut-SNR-polling-1-worker-1GEther.mp4](../media/starlink-ut-SNR-polling-1-worker-1GEther.mp4)

In this blog post, I use the program dishy_monitor's SNR-focused mode (`--mode snr`) to achieve extremely fast SNR polling.

The principle is simple: the host calls the Starlink terminal's gRPC services as frequently as possible. 
Multiple workers can also be used in parallel (`--snr-workers 10`), creating multiple gRPC connections to increase the polling rate.

Because the Starlink terminal's gRPC get_status response does not provide a timestamp, the program uses the host's local Linux clock to timestamp each measurement.

It records the local Linux time right before the gRPC request is sent and the local Linux time after the response is received from the Starlink terminal. 
The average of these two timestamps is used as the estimated timestamp of that polling measurement.

Single worker case (Over 1Gbps Ethernet):

With a single worker using a 1 Gbps Ethernet connection to poll the Starlink terminal, the distribution of time intervals between consecutive measurements is as follows.
Many polling intervals fall around 60, 80, and 100 ms, with occasional intervals shorter than 10 ms.

![](../media/starlink-gRPC-polling-1-worker-1GEther-ts-diff-dist.png)

10 worker case (Over Wi-Fi):

I then connected to the Starlink terminal through an old ALFA Network Wi-Fi adapter using a Realtek RTL8180/8187 chipset. This was one of the simplest 
Linux-driver-based Wi-Fi adapters I found and studied during the early development of openwifi. I increased the polling configuration to 10 parallel workers.
The results showed that polling intervals were frequently below 10 ms, with some even reaching 1 ms. Many intervals clustered around 20 and 40 ms, 
with fewer around 10 and 30 ms. I am not sure whether this distribution in multiples of 10 ms is related to some characteristics of the host computer 
or to certain high-priority periodic tasks inside the Starlink terminal.

![](../media/starlink-gRPC-polling-10-worker-rtl8180-ts-diff-dist.png)

Using this ultra-fast gRPC polling method, I made four interesting observations from the 10-worker test records:

1 . SNR resolution is 0.1 dB.

2 . The reported SNR briefly drops to zero every 15 seconds. This is consistent with the widely observed switching and scheduling-update behavior occurring at 
approximately 15-second intervals. My guess is that this does not necessarily represent a real SNR of 0 dB. 
Instead, zero may be a default value during some kind of state transition.

3 . Within each 15-second period, the SNR sometimes fluctuates between 0 and 10 dB, with an apparent fluctuation period of approximately 1 second.

4 . The reported SNR often stays at the maximum value of 10 dB within each 15-second period. Whether the actual SNR is 12 dB, 14 dB, or something else remains unknown. 
In theory, however, it should be possible to estimate it using downlink throughput, spectral efficiency, and Shannon channel capacity.

The following figure shows a 120-second SNR recording obtained with 10 workers.

![](../media/starlink-gRPC-polling-10-worker-rtl8180-snr-log-120s.png)

The periodic drops to zero every 15 seconds are clearly visible. Within each 15-second interval, the SNR either stays at the maximum reported value of 10 dB or 
fluctuates, increasing and decreasing over time.

Next, I divided the entire 30-minute recording into 120 segments of 15 seconds each and plotted them together in a single figure.

![](../media/starlink-gRPC-polling-10-worker-rtl8180-snr-log-15s-repeat.png)

The cluster of longer vertical lines near the center represents the SNR dropping to zero every 15 seconds.

The other patterns show SNR fluctuations within each 15-second interval. The fluctuation period appears to be approximately 1 second, represented by the shorter 
vertical-line clusters between the prominent 15-second transitions.

An enlarged view clearly shows both the 0.1 dB SNR resolution and the approximately 1-second fluctuation period.

![](../media/starlink-gRPC-polling-10-worker-rtl8180-snr-log-15s-repeat-zoom-in.png)

<div id="disqus_thread"></div>
<script type="text/javascript">
    /* * * CONFIGURATION VARIABLES: EDIT BEFORE PASTING INTO YOUR WEBPAGE * * */
    var disqus_shortname = 'jiaoxianjun'; // required: replace example with your forum shortname

    /* * * DON'T EDIT BELOW THIS LINE * * */
    (function() {
        var dsq = document.createElement('script'); dsq.type = 'text/javascript'; dsq.async = true;
        dsq.src = '//' + disqus_shortname + '.disqus.com/embed.js';
        (document.getElementsByTagName('head')[0] || document.getElementsByTagName('body')[0]).appendChild(dsq);
    })();
</script>
<noscript>Please enable JavaScript to view the <a href="http://disqus.com/?ref_noscript">comments powered by Disqus.</a></noscript>


<!-- Global site tag (gtag.js) - Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-01GGQ8JZW7"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-01GGQ8JZW7');
</script>

<script async src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=ca-pub-1542618827905251"
     crossorigin="anonymous"></script>

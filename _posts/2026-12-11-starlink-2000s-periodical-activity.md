---
date: 2026-12-11 02:13:00
layout: post
title: "What Is Starlink Doing Every 2,000 Seconds? (25-hour monitoring without obstruction)"
thread: 2026121145
categories: starlink
tags:  Starlink SpaceX Satellite Terminal SNR gRPC Signal-to-Noise-Ratio Beam-Switch Satellite-Switch
---

With the Starlink terminal placed on a windowsill, where only half of the sky is visible, I continuously monitored its SNR for approximately 1.5 hours, with a sampling interval of a few tens of milliseconds. The resulting measurement is shown below.

![](../media/dishy-window-half-sky-snr-log.png)

The dense clusters of SNR drops to zero correspond to the well-known 15-second periodic behavior. However, at a larger timescale, if we treat these zero-SNR drops as individual clusters, another pattern seems to emerge: a periodic behavior with a period of approximately 2,000 seconds.

Let's zoom in.

![](../media/dishy-window-half-sky-snr-log-big.png)

Zooming further into a local segment of one of these zero-SNR clusters, we can still clearly observe the SNR dropping to zero every 15 seconds.

![](../media/dishy-window-half-sky-snr-log-zoom-in.png)

Next, I placed the Starlink terminal under an unobstructed, open sky and recorded its SNR continuously for approximately 5.5 hours. The results are shown below.

![](../media/dishy-full-sky-clear-snr-log-big-20000.png)

The clusters of SNR drops recurring every 2,000 seconds are still clearly visible. Within each cluster, the 15-second periodic behavior remains. See the figure below.

![](../media/dishy-full-sky-clear-snr-log-big-20000-zoom-in.png)

I then extended the monitoring period to approximately 25 hours. The SNR measurements are shown below.

![](../media/dishy-full-sky-clear-snr-log-big-91000.png)

A closer examination of the intervals between SNR-drop clusters confirms that the period is still remarkably close to exactly 2,000 seconds. Each cluster lasts approximately 500 seconds (±50 seconds?). Within each cluster, the 15-second periodic behavior persists. See the figure below.

![](../media/dishy-full-sky-clear-snr-log-big-91000-zoom-in.png)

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

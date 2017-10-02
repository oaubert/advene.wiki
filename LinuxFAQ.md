---
title: LinuxFAQ
layout: wiki
---

Linux FAQ
=========

How to run Advene?
------------------

Advene is packaged as a debian package, with dependencies on a recent
vlc. If you do not run Debian or do not have the required version of
Debian (testing), you can run Advene from its sources (in python, so
no compilation is required), as described in the
[INSTALL.txt file](https://github.com/oaubert/advene/blob/master/INSTALL.txt).


The video is not displayed (black screen)
-----------------------------------------

First, check in the log file $HOME/.advene/advene.log which mediaplayer
is used, and if there is any error message. If no specific message is
displayed, it may come from the video output driver. Try to specify the
X11 output driver instead of the XVideo output driver, through the
Player/Configure player/Video output item.

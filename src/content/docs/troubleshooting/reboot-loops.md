---
title: Reboot Loops
slug: troubleshooting/reboot-loops
sidebar:
  order: 3
---


If mqtt stays disconnected after many tries (about 50 reconnect attempts, 3 seconds apart) the device will reboot (`Too many reconnect attempts; Restarting`). If Wifi is disconnected it will reboot as well, and if it can't connect within the WiFi timeout (`wifi_timeout`, default 60 seconds) it will go into the Wifi Portal. The Wifi Portal will stay up until the node has been running for 5 minutes (`portal_timeout`, default 300 seconds) and then reboot and it'll try it all over again. A node will also reboot itself if it runs out of memory for 60 seconds (`Out of memory for 60s` / `Heap too fragmented for 60s`) or if the Bluetooth controller seems stuck. The best way to tell what is going on is to connect the device to this computer and use [this](/troubleshooting/logs#esp32-via-serial).

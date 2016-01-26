# Operanter

Operanter is free software for controlling operant conditioning protocols. Although developed at QMUL for avian Go/No-Go conditioning with the Raspberry Pi, it was designed to be flexible and easy to modify.

Operanter is written in Java but only requires simple XML files to input experimental procedures. It outputs a CSV log of all activity.

A single auditory operant setup with a dedicated computer, touchscreen display and necessary hardware can cost as little as £250. 

## What does it do?

* **Controls automated operant conditioning protocols.** To date, Operanter has been tested with a Go/No-Go paradigm, but schemes for operant preference testing, ABX, 2AFC and oddball paradigms are provided. Alternative protocols and shaping schemes are simple to implement with XML.

* **Automatically backs up log file.** The user can set the backup time and Operanter will save the day’s log to a folder. Linux scripts are provided in this Wiki that force the Raspberry Pi to email or upload to Dropbox the day’s log. Logs can also be saved manually whenever necessary.

* **Provides basic progress data.** The Statistics page provides basic stats about progress (i.e. Number of Rewarded stimuli, number of Punished stimuli) to help experimenters and animal caretakers assess the progress without having to analyse the log.

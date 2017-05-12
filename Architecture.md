# The Basic Concepts #

## Overview ##

The central part of our host management solution is maestro[1] (maestro.sh for the moment, but will probably be maestro.py one day).

Maestro gets parameterized by a reclass[2] backend.


A visualization could look like this:

            BACKEND0 (meta-data):              BACKEND1 (concrete-data):
                ,---------.                         ,---------.
               |`----------'--.                    |`----------'--.
               |  reclass0 |---'--.                |  confix0  |---'--.
               |           |s1 |---'               |           |1  |---'<--.
                `---------'    |.. |                `---------'    |.. |   |
                    `---------'    |                    `---------'    |   |
                        \---------'                     /   `---------'    |
                          \| _______________________  |/                   |
                           ,'                       `.                     |
           CONNECTOR:     (       m a e s t r o       )                    |
                           `._______________________,'\                    |
                              /     /      |   _        \                  |
                             V     V   _   V  |C| ____    \                |
                         __________   | | ___ |F||Temp|     \              |
                        (=========='  |d||   ||E||late|       \            |
       CONFIGURATION    |\ Ansible |  |e|| S ||n||    |        |(plain     |
       MANAGEMENT:      || \       |  |b|| a ||g|| j2 | _____  | files)   /
                        ||  |~~~~~ |  |o|| l ||i|| .. || ... | |        /
                        ||  |~~~~~ |  |p|| t ||n||    || ... | |      /
                        ||  |~~~~~ |  |s||   ||e||    || ... | |    /
                        (|  |______| .|_||___||_||____||_____| |  /
                         \  |                                /  /
                           \| |      |      |  |   |       /  /
                              |      |      |  |   |     /  /
                              V      V      V  V   V    V /
        MACHINES:         [ host0 ][ host1 ] ... [ hostN ]


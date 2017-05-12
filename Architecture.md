# The Basic Concepts #

## Overview ##

The central part of our host management solution is maestro[1] (maestro.sh for the moment, but will probably be maestro.py one day).

Maestro gets parameterized by one or more reclass[2] backends.

It supports a second backend type, which are simply plain config files, that can be stored in a repository (e.g. VCS).

To get the parameters set, actions taken or config files copied to the respective host(s), maestro uses a third party configuration management solution. So why bother? Actually everything could also be done without maestro and/or reclass! Well, this solution here provides a common interface to multi project, heterogenous, situations: even if more than one configuration management solution are at place or when several projects have to be managed, many details can be managed quickly with one interface and on top become comparable and sharable.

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



## Parameters in Classes and Nodes ##

Maestro[1] uses Reclass[2] to store the host parameters.

Reclass is organized in classes and nodes, where nodes may reference classes and classes may reference other classes.

Please find here a simple overview of how the classes can be structured (and how they are structured in more or less all of our projects) with reusability in mind. In fact we are using a public repo called commo-inv[3] both to show an example structure of a backend and for all the meta data that is not confidentail and generic (for example the application classes).


                  C L A S S   O R G A N I Z A T I O N
                  ===================================


                             location
             admin
                             ^
                 ^          /               service -----> application
                  \        /
                   \      /                   ^
                                             /
                    projects
                                         roles
                            ^
                             \          ^
                              \        /

                                 (Node) -------> host (node + resources)

                                   |
                                   |
                                   v

                                manager

## Configuration Management ##

Maestro[1] primarily uses Ansible[4] to get tasks done. Ansible is very simple and and has a minimum of requirements on the client side. Maestro has Ansible fully integrated with the 



[[1] https://github.com/inofix/maestro](https://github.com/inofix/maestro)

[[2] http://reclass.pantsfullofunix.net/](http://reclass.pantsfullofunix.net/)

[[3] https://github.com/inofix/common-inv/](https://github.com/inofix/common-inv/)

[[4] https://www.ansible.com/](https://www.ansible.com/)
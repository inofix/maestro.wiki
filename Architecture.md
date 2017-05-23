# The Basic Concepts #

## Overview ##

The central part of our host management solution is [maestro](https://github.com/inofix/maestro)[^1](https://github.com/inofix/maestro/wiki/Architecture/#footnote) (maestro.sh for the moment, but will probably be maestro.py one day).

Maestro gets parameterized by one or more [reclass](http://reclass.pantsfullofunix.net/)[^2](https://github.com/inofix/maestro/wiki/Architecture/#footnote) backends.

It supports a second backend type, which simply consists of plain config files, that can be stored in a repository (e.g. VCS). (See Pic. 1 for a visualization.)

To get the parameters set, actions taken or config files copied to the respective host(s), maestro uses a third party configuration management solution.

>> So why bother with this extra layer, as everything could also be done without maestro and/or reclass?

> Well, the solution here provides a common interface to multi project, heterogenous, situations: even if more than one configuration management solution is at place or when several projects have to be managed, with the little extra effort done once, many details can be managed quickly with one interface and on top the projects/hosts become comparable and sharable!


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
**Pic. 1:** A visualization of how the elements fit together



## Parameters in Classes and Nodes ##

[Maestro](https://github.com/inofix/maestro)[^1](https://github.com/inofix/maestro/wiki/Architecture/#footnote) uses [Reclass](http://reclass.pantsfullofunix.net/)[^2](https://github.com/inofix/maestro/wiki/Architecture/#footnote) to store the host parameters.

Reclass is organized in classes and nodes, where nodes may reference classes and classes may reference other classes. Classes can be seen as groups of nodes.

Please find here a simple overview of how the classes can be structured with reusability in mind -- this is pretty much the way they are structured in all of our projects. In fact we are using a public repo called [commo-inv](https://github.com/inofix/common-inv/)[^3](https://github.com/inofix/maestro/wiki/Architecture/#footnote) both to show an example structure of a backend and for all the meta data that is not confidentail and generic (for example the application classes).


                  C L A S S   O R G A N I Z A T I O N
                  ===================================


                             location
             admin
                             ^
                 ^          /               service -----> application
                  \        /
                   \      /                   ^
                                             /
                    project
                                         role
                            ^
                             \          ^
                              \        /

                                 (Node) -------> host (node + resources)

                                   |
                                   |
                                   v

                                manager
**Pic. 2:** Top-level classes and their relation to the 'node'


## Configuration Management ##

### Theory: Integration ###

[Maestro](https://github.com/inofix/maestro)[^1](https://github.com/inofix/maestro/wiki/Architecture/#footnote) primarily uses [Ansible](https://www.ansible.com/)[^4](https://github.com/inofix/maestro/wiki/Architecture/#footnote) to get tasks done. Ansible is very simple and has a minimum of requirements on the client side.

Maestro has Ansible fully integrated with the [common-playbooks](https://github.com/inofix/common-playbooks)[^5](https://github.com/inofix/maestro/wiki/Architecture/#footnote) repository. This repository is actually thought to just store the plain playbooks which can then include whatever role it should (e.g. [debops](https://debops.org/)[^6](https://github.com/inofix/maestro/wiki/Architecture/#footnote) role can be used). It is also possible to use more than one playbook repository equally.

On some of our projects we have integrated [salt](https://saltstack.com/)[^7](https://github.com/inofix/maestro/wiki/Architecture/#footnote) too, this is not a direct integration though: salt could use a reclass backend, we have defined transformation rules.

An old project that was started with [cfengine2](https://cfengine.com/)[^8](https://github.com/inofix/maestro/wiki/Architecture/#footnote) was also integrated with maestro, here just the config files are organized via maestro.

### Reality: Ansible Playbooks shared on GitHub ###

For the moment we have this interface between maestro and some ansible roles ready for the public eye: [common-playbooks](https://github.com/inofix/common-playbooks)[^5](https://github.com/inofix/maestro/wiki/Architecture/#footnote).

The playbooks here should only call the roles needed and translate the reclass parameters for them. The recommendation is that the playbooks know only parameters starting with: "ansible_", "services__", and "app__".



----
##### footnote #####
[[1] https://github.com/inofix/maestro](https://github.com/inofix/maestro)

[[2] http://reclass.pantsfullofunix.net/](http://reclass.pantsfullofunix.net/)

[[3] https://github.com/inofix/common-inv/](https://github.com/inofix/common-inv/)

[[4] https://www.ansible.com/](https://www.ansible.com/)

[[5] https://github.com/inofix/common-playbooks](https://github.com/inofix/common-playbooks)

[[6] https://debops.org/](https://debops.org/)

[[7] https://saltstack.com/](https://saltstack.com/)

[[8] https://cfengine.com/](https://cfengine.com/)
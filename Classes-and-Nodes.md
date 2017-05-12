# Parameters in Classes and Nodes #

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







[[1] https://github.com/inofix/maestro](https://github.com/inofix/maestro)

[[2] http://reclass.pantsfullofunix.net/](http://reclass.pantsfullofunix.net/)

[[3] https://github.com/inofix/common-inv/](https://github.com/inofix/common-inv/)
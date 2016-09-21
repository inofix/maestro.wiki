#architecture

##overview
    BACKEND0 (meta-data):                  reclass0
                                            reclass1
                                                :
                                               |
    CONNECTOR:                               maestro
                                        /   /    |     \
    CONFIGURATION MANAGER:      ansible  salt  cfengine  plain-files ...
                                      |   |     |     |    |
    BACKEND1 (concrete data):    [templates, configfiles, settings..], ...
                                      |   |     |     |    |
    MASCHINES:                       [host0][host1][host2][host3]...
#roadmap
## create maestro
* transform the current conductor.sh script plus the private servers-reclass-env into maestro, a bash script and a public reclass repo, covering the non-critical metadata (just the basics for now).
* The new maestro is workdir oriented..
* The private info is to be stored in one or more private repos, thus support for multiple reclass repos must be added.

## split up the current reclass-env
* split up private and public meta-data

## create the repos for concrete config data
* some configs are kept as complete files - split up public/project-specific and give access to all repos to maestro

## connect to config management
* connect to
 * ansible
 * debops
 * salt
 * ..
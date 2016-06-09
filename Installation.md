# Installation

Make sure, that rsync, ssh and find are installed correctly on server and clients.

Make sure, that the backup user can login from backup server to the client host[s] without 
password (using public key authentication)

clone the repository and build *kind* using

- make dep
- make

in the directory src. Copy kind to a directory on server (e.g. /usr/sbin)

or

copy the statically linked binary (for x86-64) from directory bin to the server.

To use man as help for kind:

- copy man/kind.8 to /usr/share/man/man8
- copy man/kind.conf.5 to /usr/share/man/man5

# The large files of PodPort

[PodPort](https://podport.nl) is an open-world browser game in which every Pod is a real Linux process.
The game gets its large files from here: the disk of its Linux system, the program that runs Linux in the
browser, and the container images of its Catalogue.

Each file is cut into parts of 4 MiB, which are numbered from 0. The game knows the SHA-256 of each 256 KiB
of them, and it does not use other bytes.

These files hold free software under many licences, such as the GPL, the LGPL, the MPL, the MIT licence and the
Apache License 2.0:

- the list of all parts with their licences: <https://podport.nl/licences.html>
- the source of all parts under the GPL, the LGPL and the MPL: on the same page, each of these parts links to the
  files that it was built from
- the texts of these licences: the folder [licences](licences)
- the copyright notices of all makers: [licences/notices.txt](licences/notices.txt)

PodPort is not connected to Kubernetes, Docker or Podman.

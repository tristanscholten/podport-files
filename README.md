# The large files of PodPort

[PodPort](https://podport.nl) is an open-world browser game in which every Pod is a real Linux process.
The game gets its large files from here: the disk of its Linux system, the program that runs Linux in the
browser, and the container images of its Catalogue.

Each file is cut into parts of 4 MiB, which are numbered from 0. The game knows the SHA-256 of each 256 KiB
of them, and it does not use other bytes.

These files hold free software under many licences, such as the GPL, the LGPL, the MPL, the MIT licence and the
Apache License 2.0:

- the parts, their licences and the copyright notices: <https://podport.nl/licences.html>
- the source of all parts under the GPL, the LGPL and the MPL: the same page links to it, under
  <https://podport.nl/source/>

PodPort is not connected to Kubernetes, Docker or Podman.

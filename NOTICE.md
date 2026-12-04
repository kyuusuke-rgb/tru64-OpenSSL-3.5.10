# Third-Party License Notice

This repository documents and distributes compatibility work for
OpenSSL 3.5.10 on Tru64 UNIX V5.1B / Alpha.

## OpenSSL

OpenSSL 3.5.10 and OpenSSL-derived source code are distributed under
the Apache License 2.0.

A copy of the OpenSSL 3.5.10 upstream license is included at:

    licenses/OPENSSL-LICENSE.txt

The compatibility patches in `patches/` describe modifications to
OpenSSL source files. The underlying OpenSSL source remains subject to
the applicable OpenSSL license.

## GCC Runtime Library

The runtime archive includes:

    /usr/local/ssl35/lib/tru64-runtime/libgcc_s.so.1

This file was built as part of GCC 4.8.5 and is included to satisfy the
runtime dependency of the OpenSSL Legacy Provider on Tru64.

Relevant GNU license documents are included at:

    licenses/GCC-GPLv3.txt
    licenses/GCC-RUNTIME-LIBRARY-EXCEPTION.txt

The GCC Runtime Library Exception is an additional permission to the
GNU General Public License version 3 for covered GCC runtime-library
files.

## Repository Documentation and Validation Records

README files, validation notes, test classifications, build records,
and technical reports in this repository document the Tru64/Alpha port,
its build environment, compatibility findings, and validation results.

Third-party software contained in or described by this repository
retains its respective upstream copyright and license terms.

## Runtime Release Archive

The runtime release archive:

    openssl-3.5.10-tru64-alpha-runtime.tar.gz

contains the installed OpenSSL 3.5.10 prefix together with the GCC
runtime library described above.

The corresponding license texts in `licenses/` should be preserved
alongside redistributed copies of the runtime package.

OpenSSL source is available from the official OpenSSL project.

GCC source and licensing information are available from the GNU Project.

See `README.md`, `reports/`, and `checksums/SHA256SUMS` for build,
validation, installation, and integrity information.

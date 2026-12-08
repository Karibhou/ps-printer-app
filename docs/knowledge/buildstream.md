# BuildStream and fsdk-containers

- The native image is built with BuildStream 2 inside the pinned FSDK `bst2`
  container. Use the `just` wrapper rather than a host-installed `bst`:
  `just validate` resolves the graph, `just build` prepares the verified
  runtime parent and builds the OCI image, and `just verify` runs the contract,
  image, and IPP checks.
- `elements/fsdk-containers.bst` pins the `projectbluefin/fsdk-containers`
  junction. Its `printing/base.bst` is the single provider for CUPS,
  cups-filters, libcupsfilters, libppd, Ghostscript, Avahi printing, PAPPL,
  and pappl-retrofit. Do not add a second FSDK junction, local CUPS element,
  or local BuildStream patch.
- The junction provides a devel-time stack. The runtime compose excludes
  devel/debug/doc/static content, then `elements/oci/ps-printer-app.bst`
  applies the shared slim-printing recipe and removes this appliance's
  unwanted files before building the OCI layer.
- For a slow or failed build, inspect cheaply first: run `just bst show` or
  `just validate`, then inspect an element with `just bst artifact log` or
  `just bst artifact list-contents`. A failed artifact is cached; remove it
  with `just bst artifact delete <element>` before retrying.

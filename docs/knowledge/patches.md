# Why `patches/` exists

- `patches/cups-dnssd-backend-socket-only.patch` is the legacy Snap/Rock
  packaging patch. It changes CUPS DNS-SD browsing to look only for
  `_pdl-datastream._tcp`, avoiding duplicate discovery of the same printer
  through IPP, IPPS, LPD, and raw-printer service records.
- The patch is used by `rockcraft.yaml` and `snap/snapcraft.yaml`; it is not
  staged by any BuildStream element. The native BuildStream image receives
  the corresponding patched printing stack from the pinned
  `fsdk-containers` printing base.
- Do not copy this patch into an element or add a second local CUPS source.
  The contract test deliberately rejects local BuildStream patch staging and
  duplicate CUPS providers.

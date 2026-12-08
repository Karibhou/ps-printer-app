# Printer-specific behavior

- This image is PostScript-only. It keeps the generic PostScript PPD and
  Foomatic PostScript PPDs, while the OCI recipe removes cups-filters'
  generic PDF/PCL-XL PPDs so pappl-retrofit does not select the wrong generic
  driver.
- Network printing uses the CUPS socket backend through pappl-retrofit.
  Socket and IPP/DNS-SD behavior should be tested with a real IPP job reaching
  a socket sink; a successful synthetic command is not enough.
- USB printers should have the device node passed into the container writable
  and accessible to UID 65532. A read-only `/dev/bus/usb` mount has not been
  tried with this image; see `docs/state-and-device-isolation.md`.
- Multiple containers on one host need distinct `PRINTER_APP_INSTANCE` values
  and printer names. DNS-SD names are persisted in state, so changing the
  environment variable does not rename an existing advertised instance until
  its saved `DNSSDName` is changed or the state is recreated.
- OEM PostScript queues may require the PPD's locked print JCL for PIN jobs;
  `just verify-pin` covers that path.

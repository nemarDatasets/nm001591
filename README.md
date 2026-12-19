[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001591-blue)](https://doi.org/10.82901/nemar.nm001591)

# EEG Dataset for Imagined Handwriting of the English Alphabet

Full-duration scalp EEG recordings during imagined handwriting, converted from Harvard Dataverse release 1.0 to BrainVision binary_float32.

Source: https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/WODCWA&version=1.0
DOI: https://doi.org/10.7910/DVN/WODCWA (version 1.0).
License: CC0-1.0 (CC0 1.0 Universal).

Scope: all 405 CSV recordings from all 15 participants were converted. Each recording retains the 32 EEG signal columns listed in the source channels table, at the documented acquisition and deposited rate of 256 Hz, in microvolts. The measured total is 32.722925347222 hours (30157448 samples across recordings). No filtering, re-referencing, resampling, baseline removal or segmentation was applied during conversion. Device interpolation is retained and flagged in events when present. Hardware filtering and reference details are not specified in the source metadata reviewed.

Subject labels retain the source participant codes S1 through S15. Task labels imaginedwritinga through imaginedwritingz identify the corresponding letter conditions; donothing identifies the source do_nothing non-writing condition. These labels describe whole-recording assignments, not trial onset times. Recordings include preparation, baseline and rest. The nominal task timeline in the upstream README is not tied reliably to file-relative time, so no synthetic trial boundaries were created. Session labels were not inferred.

Nonzero source marker fields are preserved as raw numeric events with column names and undocumented meanings. EEG.Interpolated spans are labeled device_interpolated. Absolute timestamps, original timestamps, telemetry, contact-quality scores, EEG-quality scores, motion and spectral-power columns were excluded. Native CSVs, archives and source documentation are not included; consult the pinned source release. No participant demographics or dates were copied.

Ethics, quoted verbatim from the source record: All experimental protocols were approved by the University of Florida Institutional Review Board (IRB202301691) and conducted in accordance with the relevant guidelines and regulations.

Related publication: https://doi.org/10.1038/s41598-025-24972-y

Verification: every EEG value was checked for finiteness before and after export; all 405 recordings were read back to verify channel order, sample count, rate and numerical agreement. Recording hashes were checked for duplicates.

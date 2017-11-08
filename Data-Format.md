# Data Format structure

----
From the discussion on November 7th 2017, we agreed on this HDF5 data structure:


- One group "Cameras"
    - Group LSTCam
        - Dataset Calibrated integrated images = 1D arrays stacked
        - Dataset Mean arrival Time = 1D arrays stacked
        - Dataset EventId
        - Dataset Run Number
        - Dataset telescopeId
    - Group Nectar
        - Same datasets for all cameras
    - Group Flash
    - Group SCT
    - Group ASTRI
    - Group DC
    - Group GCT

- One group shower_metadata
    - Dataset Energy
    - Dataset Altitude
    - Dataset Azimuth
    - Dataset ShowerId
    - Dataset run_number
    - Dataset height_first_interaction

- One group event_metadata
    - Dataset eventId
    - Dataset run_number
    - Dataset impact_point_position

- One group Telescope_infos
    - Dataset telescopeId
    - Dataset telescope_position
    - Dataset pixels_position
    - Dataset telescope_focal


We need also to store the simtel files names or input card for the provenance of the files we used to create the HDF5 and the calibration algorithm/config.
We might also want a HDF5 version number.
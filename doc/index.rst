.. _camera-ufxc:

UFXC
----

Introduction
````````````

The UFXC is a hybrid pixel photon counting detector developed at SOLEIL, based on the UFXC32k readout chip (128 * 256 pixels of 75µm * 75µm per chip, two counters per pixel).
The detector is driven by a DAQ board: the configuration is done through a TCP connection and the images are received through one or more UDP links (SFP).

The Lima plugin supports the following models:

 - U2C   -> 2 chips (horizontal counters placement), 1 Gbit/s SFP links
 - U2COS -> 2 chips (vertical counters placement), 1 Gbit/s SFP links
 - U8DEM -> 8 chips (2 lines of 4 chips), 10 Gbit/s SFP links

The plugin is based on the UFXCLib SDK, which manages the detector configuration, the UDP reception and the image decoding.

Prerequisite
````````````

Host OS is Linux. The UFXCLib library (``ufxclib`` package, version 2.x) must be available.
The host must have one network interface for the TCP configuration link and one network interface per SFP link, with a sufficient UDP receive buffer size.

Installation & Module configuration
```````````````````````````````````

Follow the generic instructions in :ref:`build_installation`. If using CMake directly, add the following flag:

.. code-block:: sh

 -DWITH_UFXC=ON

If using Conan, enable the camera with the following option:

.. code-block:: sh

 -o 'limadetector/*:with_ufxc=True'

For the Tango server installation, refers to :ref:`tango_installation`.

Initialization and Capabilities
```````````````````````````````

Implementing a new plugin for new detector is driven by the LIMA framework but the developer has some freedoms to choose which standard and specific features will be made available. This section is supposed to give you the correct information regarding how the camera is exported within the LIMA framework.

Camera initialization
......................

The camera is created with the detector model label, the TCP configuration link, the list of SFP links and the acquisition parameters:

.. code-block:: cpp

	Camera(const std::string& Ufxc_Model,                       // "U2C", "U2COS" or "U8DEM"
	       const std::string& TCP_ip_address, unsigned long TCP_port,
	       const std::vector<std::string>& SFP_ip_addresses,    // one entry per SFP link
	       const std::vector<unsigned long>& SFP_ports,         // one entry per SFP link
	       unsigned long SFP_MTU,
	       unsigned long timeout_ms,
	       unsigned long pixel_depth,
	       std::string counting_mode);

Both SFP vectors must have the same size, with one entry per SFP link used by the DAQ board (3 links on the current U2C and U8DEM setups).
Each SFP link is received by its own UDP listener: a missing link leads to lost packets and failed acquisitions.
The hardware registers names used by the SDK are selected according to the model.

Std capabilities
................

This plugin has been implemented in respect of the mandatory capabilites but with some limitations according to some programmer's choices.
We only provide here extra information for a better understanding of the capabilities of the UFXC camera.

* HwDetInfo

 - Max image size depends on the model, the counting mode and the geometrical correction. It is given by the UFXCLib SDK.
 - Supported image types: Bpp2, Bpp4, Bpp8, Bpp14, Bpp28 and Bpp32 (set by the counting mode)
 - Pixel size: 75µm * 75µm
 - Detector type: UFXC

* HwSync

 Supported trigger types are:

 - IntTrig
 - ExtTrigSingle
 - ExtTrigMult (pump and probe mode only)

 The available trigger types depend on the counting mode:

 - Continuous_2, Continuous_4, Continuous_8, Continuous_14, Standard_14, LongCounter_28 -> IntTrig, ExtTrigSingle
 - PumpProbeProbe_32 -> ExtTrigMult

Optional capabilities
........................

* HwBin

 - There is no hardware binning.

* HwRoi

 - There is no hardware ROI.

* HwShutter

 - There is no shutter control.

* Counting mode

 The counting mode defines the pixel depth of the images:

 - Continuous_2      -> 2 bits
 - Continuous_4      -> 4 bits
 - Continuous_8      -> 8 bits
 - Continuous_14     -> 14 bits
 - Standard_14       -> 14 bits
 - LongCounter_28    -> 28 bits
 - PumpProbeProbe_32 -> 32 bits

* Thresholds

 This plugin provides the ability to manage the low and high thresholds of each chip.

* Geometrical correction

 This plugin provides the ability to enable or disable the geometrical correction of the images (inter-chip gaps).

* Detector temperature

 - Available on U2C and U2COS.
 - Not available on U8DEM (slow-control readouts are not supported by the U8DEM DAQ).

Configuration
`````````````

The DAQ board must be reachable from the host:

 - TCP configuration link (default port 8888)
 - One UDP link per SFP, each one with its own IP address and port. The MTU of the host interfaces must match the ``SFP_MTU`` parameter.

No specific hardware configuration is needed.

How to use
``````````

The following set of functions is used to configure and use the UFXC detector.
Code can be found in the UfxcCamera.cpp file.

.. code-block:: cpp

	get_lib_version();				// Get the UFXCLib version
	get_firmware_version();				// Get the DAQ firmware version
	get_detector_temperature();			// Get the detector temperature (not available on U8DEM)
	set_detector_config_file();			// Load the detector configuration file
	set_threshold_Low();				// Set the low threshold of a chip
	get_threshold_Low();				// Get the low threshold of a chip
	set_threshold_High();				// Set the high threshold of a chip
	get_threshold_High();				// Get the high threshold of a chip
	setCountingMode();				// Set the counting mode (pixel depth)
	getCountingMode();				// Get the counting mode
	setGeometricalCorrection();			// Enable or disable the geometrical correction
	getGeometricalCorrection();			// Get the geometrical correction state
	set_pump_probe_trigger_acquisition_frequency();	// Set the trigger frequency of the pump and probe mode
	get_pump_probe_trigger_acquisition_frequency();	// Get the trigger frequency of the pump and probe mode
	set_pump_probe_nb_frames();			// Set the number of frames of the pump and probe mode
	get_pump_probe_nb_frames();			// Get the number of frames of the pump and probe mode
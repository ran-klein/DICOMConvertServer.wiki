# Background
DICOM volume images can be tedious to read into [Matlab](https://www.mathworks.com/) due to lack of support for all the vendor produced DICOM flavors. Furthermore, reading can be slow when hundreds of files comprise the DICOM series. The DICOM Convert Server is intended as a server-like application to convert DICOM volume images into a convenient MatLab format. It does so by monitoring an incoming directory, parsing the files to determine their order, stitching them together and saving them into a single .mat file for each DICOM series. The code is intended to be modifiable so that individuals (or as a community) support for various formats can be developed.
While DCS is running a log screen is presented. When the screen is closed DCS terminates. When DCS is restarted it continues where it left off using intermediate files that are saved in the temp directory. A log is also kept in the log directory in a text file format.
# How it works
DICOM Convert Server (DCS) runs a reoccurring timer that starts the process of looking for new files in the incoming directory. These files are read in a loop and matched by series unique identifier (UID). Based on data available in the DICOM header, DCS determines the type image series (i.e. static, gated or dynamic) and which header fields can be used to sort each file in the slice and time dimensions (3rd and 4th dimensions respectively). After all the files of a series are parsed, and it is determined that no files are missing to from the complete series, the files are loaded in order and stitched together. The final image is saved as a single .mat file with the following variables:
* vol – a binary 4-dimensional image with dimension order x, y, z, and time. Each element encodes a single pixel intensity in 2 byte integer, that can be converted to native image unit by multiplying by a corresponding scaling factor (hdr.quant_dynamic(n)) for the time frame, n. 
* hdr – in the image header and is a structure with the following fields:
  * nativefile – the original image filename (before conversion to .mat)
  * filename – name of current filename (after conversion to .mat)
  * nframes – number of time frames (4th image dimension)
  * nplanes – number of image planes (3rd image dimension)
  * ydim – number of pixels in y-dimension (2nd image dimension)
  * xdim – number of pixels in x-dimension (1st image dimension)
  * pix_mm_xy – pixel size in mm in x- and y-dimensions
  * pix_mm_z – pixel size in mm in z-dimension
  * resolution – estimated image resolution (based on reconstruction parameters) in mm
  * image_offset_mm – image position offset in x, y and z dimensions in mm
  * reconstruction – text description of image reconstruction type
  * frame_start – time of start of each time frame (relative to beginning of scan) in ms
  * frame_len – length of each time frame in ms
  * quant_dynamic – scaling factor for each time frame image to convert from 2-byte integer format to floating point.
  * image_units – pixel intensity units (e.g. Bq/cc, HU)
  * PETTotalCounts – total number of PET counts in each time frame
  * PrimaryPromptsCountsAccumulated – number of accumulated prompt counts for each time frame
  * ScatterFractionFactor – scatter fraction factor for each time frame
  * DeadTimeFactor – system dead time factor for each time frame
  * patient_name – patient name
  * patientID – patient identification number
  * model_num – imaging system model
  * tracer – imaging tracer
  * study – study description
  * date – series date and time
  * patientDOB – patient date of birth
  * patientSex – patient sex
  * patientHeight – patient height in cm
  * patientWeight – patient weight in kg
  * injectedActivity – amount of tracer activity injected in MBq
  * studyID – study identifier number
  * examType – type of exam (e.g. rest, stress)
  * modality – imaging modality type (e.g. PT, NM, CT, MR)
  * image_type – image type (e.g. static, gated, dynamic)
  * transverseRotation – degrees rotation applied to the image data during conversion
  * longitudinalFlip – whether a longitudinal (z-dimension) flip was applied to the image during conversion
* dcm – DICOM header structure of the first file that was read (see hdr. Nativefile) during conversion.

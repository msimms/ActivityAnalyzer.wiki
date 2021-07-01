This project implements a single web page that parses and analyzes activity files in GPX, TCX, and FIT file formats.

# Where To Find Compatible Files

## GPX
[GPX](https://en.wikipedia.org/wiki/GPS_eXchange_Format) (GPX eXchange) is an XML-based file format for describing tracks (i.e. GPS points recorded during an activity) and routes (location information that is not specific to an activity).

## TCX
[TCX](https://en.wikipedia.org/wiki/Training_Center_XML) (Garmin Training XML) is an XML-based file format. It is slightly more complicated than the GPX format with support for multiple activities. It also has native support for heart rate, cycling power, and cadence information.

## FIT
FIT (Flexible and Interoperable Data Transfer) is a binary file format and is commonly used to record data on fitness tracking devices, such as smart watches and bike computers.

Though FIT files can often be downloaded from a vendor's cloud service (i.e. Garmin Connect), they can often be found by connecting the device directly to your computer. Some devices (i.e. Coros and Wahoo watches and bike computers) come with companion phone apps that allow to export an activity's FIT file directly to a cloud file service, such as Dropbox or the iCloud Drive.

FIT files have the potential to contain much more information that either GPX or TCX files. In addition things that are typically expected, such as location data, heart rate, and cycling power/cadence, FIT files can contain information from various other devices, such as electronic shifters, radar units, and glucose monitors. 

# Basic Usage
Select a single file of a supported file type and click the **Analyze File(s)** button.

# Using From a Mobile Browser

# Comparing Files
To compare files, just select multiple files and click the **Analyze File(s)** button. A summary of each file will be displayed followed by graphs comparing power, heart rate, etc. Finally a map will show each track.

# Exporting Data
Data can be exported in either GPX or TCX format. A FIT file exporter has not been developed (yet).

The **Export** button will be displayed near the top of the screen after file analysis is complete.

# Splitting a File
An example of when you would want to split a file would be if a single file contains multiple activities, for example, recording an entire triathlon as a single run. You may also want to split a file if it starts or ends with a large amount of junk, such as when you forget to stop a device after crossing the finish line, etc.

A split option will be displayed along with the **Export** button after file analysis is complete. When choosing to split the file for export, two links will be generated and appended to the page. You must click these links to download the files, due to browser security limitations.

# Merging Files
If you analyze multiple files, a **Merge** button will replace the usual **Export** button. Pressing the **Merge** button will export a file that contains the concatenation of each file. Data with the same timestamp will be averaged together (i.e., two different heart rate measurements taken at the same time, from different devices, will be averaged together in the merged file).

# Privacy
The page is a combination of HTML, Javascript, CSS, and WebAssembly compiled from Rust. It runs entirely in the local web browser and does not transmit anything about the file(s) being analyzed.

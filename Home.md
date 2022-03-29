어떻게 하면 괜찮을지 잘 모르겠네요~ -awholeneworld
# 1. Project Introduction
## Concept
### inspiration
This project is a series of systems designed for learning.
The DICOM and PACS systems, which have made innovative changes in the system in the modern healthcare system, have helped hospitals and the medical community a lot.
We tried to establish a system to find similar medical data by querying patient medical data for learning in that system.

### structure
![image](https://user-images.githubusercontent.com/64694919/160282166-c1c9e504-6670-42b2-81ef-1545666767a8.png)

The Dicom viewer runs in an Android environment and sends the Dicom file to PACS as a query.
The program produced through Python checks the newly sent DICOM query to PACS and compares the DICOM with the pre-learned "Image Retrieval algorithm" to find the most similar DICOM to the six representative organs. The DICOM found is the DICOM stored in the PACS, which is sent to the mobile DICOM viewer to help users learn.

## PARTS
### mobile dicom viewer
The application was created in JAVA language through Android Studio.
You can read and check the dicom file stored on the device through this application.
You can also send the dicom file to PACS to search for similar dicom and compare it.
Additionally, when checking DICOM files in the application, it includes highlights according to magnification, movement, and depth.
### Developed based on the following open sources.  
- https://github.com/hannesa2/Dicom-Viewer  
which is again based on https://github.com/krris/Dicom-Viewer  
- https://github.com/yy1300326388/droid-dicom-viewer  
which is again based on https://github.com/nelsonjchen/droid-dicom-viewer  
- https://github.com/binarno/Imebra-V5-Android-Simple-Dicom-Viewer  
- https://imebra.com/


### PACS
![image](https://user-images.githubusercontent.com/64694919/160282783-7691ec38-1e5c-446b-a177-73718b70097f.png)

PACS is a server that provides management and storage of medical information, including DICOM.
We used Xnat pacs for the project.
We adopted it because it is an open source PACS and the various management functions we provide.
The link to xnat is as follows.

Home page: https://www.xnat.org/

github: https://github.com/orgs/NrgXnat/repositories

Recommended Installation Method in Windows

## Image Retrieval algorithm
We used Content-based Medical Image Retrieval.

We compared Euclidean simplicity to Cosine simplicity and adopted Cosine simplicity.
A method designed to learn on datasets without labels, i.e. unsupervised learning.
Convolutional structure gives a strong prior on the input signal.
We use unsupervised manner Because there are not many annotations in medical data, and annotations cost a lot.
It went through deep clustering and fine tuning processes and explores by comparing six major organs.
Please check the project below for more information.
https://github.com/catsaveearth/Deep-Clustering-based-CBMIR/wiki
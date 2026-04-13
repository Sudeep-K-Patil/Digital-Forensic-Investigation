# 🛩️ Drone Forensics Investigation (DJI Phantom 3)

## 📌 Overview

This project demonstrates a **digital forensic investigation of a DJI Phantom 3 drone**.
The analysis is performed on a forensic image of the drone’s microSD card to extract evidence such as media files, GPS location, deleted data, and timeline of events.

The goal is to perform investigation while maintaining **evidence integrity** and following standard forensic procedures.

---

## 🎯 Objectives

* Analyze drone data as digital evidence
* Verify integrity using hash values (MD5, SHA1)
* Recover images and videos from forensic image
* Extract GPS metadata from media files
* Identify deleted/hidden data using file slack
* Perform timeline analysis of drone activity

---

## 🧰 Tools Used

* **FTK Imager** – Forensic image analysis
* **ExifTool** – Metadata extraction
* **Autopsy** – Timeline analysis
* **Hash Tools (MD5/SHA1)** – Integrity verification
* **Google Maps** – GPS visualization

---

## 📂 Dataset

* Source: NIST CFReDS Drone Dataset
* Drone Model: DJI Phantom 3
* Evidence File:

  ```
  DF001_microsd_external.001
  ```

---

## ⚙️ Methodology

1. Load forensic image into FTK Imager
2. Verify hash values to ensure evidence integrity
3. Analyze file system and recover media files
4. Extract metadata using ExifTool
5. Identify GPS coordinates and map location
6. Analyze file slack for deleted data
7. Perform timeline analysis using Autopsy
8. Generate forensic report

---

## 🔄 Workflow

```
Drone → SD Card → Forensic Image → FTK Imager
                                 ↓
                            File Recovery
                                 ↓
                             ExifTool
                                 ↓
                           GPS Location
                                 ↓
                          Google Maps
                                 ↓
                             Autopsy
                                 ↓
                             Timeline
                                 ↓
                        Forensic Report
```

---

## 📊 Results

* ✅ Forensic image successfully analyzed
* ✅ Hash values verified (evidence integrity maintained)
* ✅ Media files recovered (JPG, MOV)
* ✅ GPS coordinates extracted from metadata
* ✅ Drone location identified using Google Maps
* ✅ Deleted data detected in file slack
* ✅ Timeline of events reconstructed

---

## 🔍 Key Concepts

* **Forensic Image (.001):** Bit-by-bit copy of storage device
* **Hash Value:** Digital fingerprint for integrity verification
* **Metadata:** Information like GPS, date, and time
* **File Slack:** Hidden/deleted data in storage
* **Timeline Analysis:** Sequence of events reconstruction

---

## 🎤 Demo Explanation

This project performs forensic analysis of a drone SD card image.
We verify evidence integrity using hash values, extract GPS metadata from media files, analyze deleted data, and reconstruct the drone’s activity timeline using forensic tools.

---

## 📁 Project Structure

```
DroneForensics/
│── Evidence/
│   └── DF001_microsd_external.001
│
│── Extracted_Images/
│── Extracted_Video/
│── Flight_Log/
│── Metadata/
│── Timeline/
│── Report/
```

---

## 🧾 Conclusion

The project successfully demonstrates how drone data can be analyzed as digital evidence.
Using forensic tools, we extracted GPS location, recovered files, identified deleted data, and reconstructed the sequence of drone activity.

---

## 📚 References

* https://exiftool.org
* https://www.autopsy.com
* NIST CFReDS Dataset
* Digital Forensics Resources

---

## 👨‍💻 Author

**Ravi**
Final Year Engineering Student

---

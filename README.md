# 🛩️ Drone Forensics Investigation (DJI Phantom 3)

![Status](https://img.shields.io/badge/Project-Completed-brightgreen)
![Domain](https://img.shields.io/badge/Domain-Digital%20Forensics-blue)
![Tools](https://img.shields.io/badge/Tools-FTK%20%7C%20Autopsy%20%7C%20ExifTool-orange)
![Level](https://img.shields.io/badge/Level-Final%20Year-important)

---

## 📌 Overview

This project demonstrates a **digital forensic investigation of a DJI Phantom 3 drone** using a forensic image of its microSD card.

We analyze drone data to extract:

* 📍 GPS location
* 🖼️ Media files
* 🧩 Deleted data (file slack)
* ⏱️ Timeline of events

All analysis is performed while maintaining **forensic integrity**.

---

## 🎯 Objectives

* Analyze drone data as digital evidence
* Verify integrity using hash values (MD5, SHA1)
* Recover media files (JPG, MOV)
* Extract GPS metadata
* Identify deleted/hidden data
* Reconstruct timeline of events

---

## 🧰 Tools Used

| Tool        | Purpose                 |
| ----------- | ----------------------- |
| FTK Imager  | Forensic image analysis |
| ExifTool    | Metadata extraction     |
| Autopsy     | Timeline analysis       |
| Hash Tools  | Integrity verification  |
| Google Maps | GPS visualization       |

---

## 📂 Dataset

* Source: NIST CFReDS Drone Dataset
* Drone Model: DJI Phantom 3

**Evidence File:**

```
DF001_microsd_external.001
```

---

## ⚙️ Methodology

1. Load forensic image into FTK Imager
2. Verify hash values
3. Recover media files
4. Extract metadata using ExifTool
5. Identify GPS location
6. Analyze file slack
7. Perform timeline analysis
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

* ✅ Evidence integrity verified
* ✅ Media files recovered
* ✅ GPS location identified
* ✅ Deleted data detected
* ✅ Timeline reconstructed

---

## 📸 Screenshots

### 🔹 FTK Evidence Analysis

(Add screenshot here)

### 🔹 Metadata Extraction (ExifTool)

(Add screenshot here)

### 🔹 GPS Location (Google Maps)

(Add screenshot here)

### 🔹 Timeline Analysis (Autopsy)

(Add screenshot here)

---

## 🧠 Key Concepts

* **Forensic Image (.001)** → Bit-by-bit copy
* **Hash Value** → Evidence integrity
* **Metadata** → GPS, time, altitude
* **File Slack** → Deleted/hidden data
* **Timeline Analysis** → Event reconstruction

---

## 📁 Project Structure

```
DroneForensics/
│── Evidence/
│── Extracted_Images/
│── Extracted_Video/
│── Metadata/
│── Timeline/
│── Report/
```

---

## 🎤 Demo Explanation

This project analyzes a drone SD card forensic image.
We verify integrity using hash values, extract GPS metadata, identify deleted data, and reconstruct drone activity timeline using forensic tools.

---

## 🧾 Conclusion

This project demonstrates how drone data can be used as **digital evidence**.
It highlights forensic techniques such as metadata analysis, file recovery, and timeline reconstruction.

---

## 📚 References

* https://exiftool.org
* https://www.autopsy.com
* NIST CFReDS Dataset

---

## 👨‍💻 Author

**Ravi**
Final Year Engineering Student 🚀

---

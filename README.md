# NTFS Alternate Data Streams (ADS) - Practical Lab

**Environment:** Windows Command Prompt in Oracle VirtualBox
**Topic:** Digital Forensics / Malware Analysis
**Author:** Unclesam Chituru Gbere

## Objective
Demonstrate how to create, hide, and retrieve data using NTFS Alternate Data Streams.

## Steps

cd Desktop
mkdir ADS+Lab
cd ADS+Lab
echo election result will be announced at midnight > confidential.txt
echo we will be alert by 2027 > secret.txt
type secret.txt > confidential.txt:secret.txt
del secret.txt
dir
dir /r
more < confidential.txt:secret.txt:$DATA

## Observation
- Normal `dir` showed only confidential.txt, the stream was hidden
- `dir /r` revealed the hidden stream
- `more < confidential.txt:secret.txt:$DATA` retrieved: "we will be alert by 2027"

## Why This Matters
ADS can be used to hide malware / data. Forensics analysts must check `dir /r` when investigating files.

## Full Report
See PDF: ADS_Practical_Lab_Report_Unclesam_Chituru_Gbere.pdf

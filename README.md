# Storage Estimator -Main Version

## Purpose
This Python program estimates the total storage used by a set of files and the ideal time needed to upload them at a given speed. It converts storage from MB to GB and transfer time from seconds to minutes.

## Requirements
- Python 3

## How to run
```
python lab_10_estimator.py
```
On Windows, you can also use `py lab_10_estimator.py`.

## Example input and output
The program asks for four values:

| Prompt | Example value |
|---|---|
| Enter your name | Aliyan |
| Enter number of files | 10 |
| Enter average file size in MB | 25 |
| Enter upload speed in Mbps | 50 |

Output:
```
Student: Aliyan
Total storage (MB): 250.0
Total storage (GB): 0.24
Ideal transfer time (seconds): 40.0
Ideal transfer time (minutes): 0.6666666666666666
```

## How it works
- Total storage in MB = number of files × average file size
- Total storage in GB = total MB ÷ 1024
- Transfer time in seconds = (total MB × 8) ÷ upload speed in Mbps
- Transfer time in minutes = seconds ÷ 60

## Author
- Name: Syed Muhammad Aliyan Ali
- CMS ID: 585981
- Section: BESE-17A
- Group: [add group details if your instructor asked for them]

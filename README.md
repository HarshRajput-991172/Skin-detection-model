# Skin Detection Model (MobileNetV2)

A skin disease classification project trained in WSL2 (`tf-gpu`) using **MobileNetV2** with two-stage fine-tuning and calibration, synced to Windows, and currently hosted on GitHub.

## Repository Contents

* `Model_Skin_disease_training.ipynb`: Training, fine-tuning, calibration, and evaluation notebook
* `models/skin_disease_final_75.keras`: Final calibrated model checkpoint (`75.32%` validation accuracy, `0.6883` validation loss)

## Model Integrity

* **Verified SHA-256:** `0188d13581a267e4f9390ccdf94c94d7a7c186330b0675f6d3a34c7634409fb7`

Verify locally in Windows PowerShell:

```powershell
$file = "C:\Users\Harsh singh\Desktop\Skin disease dataset\models\skin_disease_final_75.keras"
$actual = (Get-FileHash -Path $file -Algorithm SHA256).Hash.ToLower()
$expected = "0188d13581a267e4f9390ccdf94c94d7a7c186330b0675f6d3a34c7634409fb7"
$actual -eq $expected

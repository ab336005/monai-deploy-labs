# Lab 1 - Simple Imaging App

## 1. 實驗目的
使用 MONAI Deploy 執行官方影像處理範例，了解 Operator 與資料流，並修改 Gaussian 平滑參數。

## 2. 原始流程
Input Image
    |
    v
SobelOperator (out1)
    |
    v
MedianOperator (in1 -> out1)
    |
    v
GaussianOperator (in1 -> out1)
    |
    v
final_output.png

## 3. 修改內容
將 gaussian_operator.py 中的 sigma_default 從 0.2 修改為 2.0。

原始輸出：117 KB
修改輸出：60 KB

## 4. Git 版本
原始 Commit：b37d094
修改 Commit：0882032

## 5. 問題回答
若改成 AI Inference，哪些 Operators 可以保留？

可以保留影像讀取功能，並依模型需求保留 Median 或 Gaussian 等前處理功能，但必須符合模型訓練時的前處理設定。原本的資料流架構可以沿用，再加入模型推論 Operator 與適當的結果輸出功能。

## 6. 執行環境
Python 3.12.16
MONAI Deploy SDK 3.5.0
Holoscan 3.10.0
Windows WSL2 Ubuntu
Docker Desktop

本次在沒有 NVIDIA GPU 的環境中，使用 CPU 成功執行 Simple Imaging App。

# YOLOv4

YOLOv4 物件偵測的 darknet 實作，包含完整的 darknet 框架原始碼與一個教學範例。YOLO 是碩士論文「基於 YOLO 模型之自動船舶監測系統」所用的模型家族，這個倉庫放的是 YOLOv4 的 darknet 實作。

## 內容

```text
YOLOv4/
├── darknet-master/   darknet 框架完整原始碼（支援 YOLOv3 / YOLOv4）
├── examples/         教學範例
│   └── tutorial.ipynb
├── darknet           空檔案
└── LICENSE
```

## darknet-master

 darknet 框架的完整原始碼，包含訓練與推論程式（`src/`）、`Makefile` 與 `CMakeLists.txt`、Python 推論腳本（`darknet.py`、`darknet_images.py`、`darknet_video.py`），以及圖片、影片、網路攝影機的 YOLOv3 / YOLOv4 快速執行腳本（`image_yolov4.sh`、`video_yolov4.sh`、`net_cam_v4.sh` 等）。詳細用法見 `darknet-master/README.md`。

## examples

- `tutorial.ipynb`：darknet 的 Jupyter 教學範例。

## 使用方式

```bash
cd darknet-master
make
./darknet detect cfg/yolov4.cfg yolov4.weights data/dog.jpg
```

權重檔（`.weights`）與訓練資料不在這個倉庫裡。

## 注意

- 根目錄的 `darknet` 是一個空檔案，實際的框架原始碼在 `darknet-master/`。
- `darknet-master/results/` 目前只有一個空的 `tmp.txt`，沒有訓練結果。

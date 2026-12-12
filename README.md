# YOLOv4

YOLOv4 物件偵測的 darknet 實作，包含完整的 darknet 框架原始碼與一個教學範例。YOLO 是碩士論文「基於 YOLO 模型之自動船舶監測系統」所用的模型家族，這個倉庫放的是 YOLOv4 的 darknet 實作。

## 內容

```text
YOLOv4/
├── darknet-master/   darknet 框架完整原始碼（支援 YOLOv3 / YOLOv4）
├── examples/         教學範例
│   └── tutorial.ipynb
└── LICENSE
```

## darknet-master

darknet 框架的完整原始碼，包含訓練與推論程式（`src/`）、`Makefile` 與 `CMakeLists.txt`、Python 推論腳本（`darknet.py`、`darknet_images.py`、`darknet_video.py`），以及圖片、影片、網路攝影機的 YOLOv3 / YOLOv4 快速執行腳本（`image_yolov4.sh`、`video_yolov4.sh`、`net_cam_v4.sh` 等）。詳細用法見 `darknet-master/README.md`。

## examples

- `tutorial.ipynb`：Ultralytics YOLOv8 的 Jupyter 教學範例，不是 darknet 教學。

## 使用方式

```bash
cd darknet-master
make
./darknet detect cfg/yolov4.cfg yolov4.weights data/dog.jpg
```

權重檔（`.weights`）與訓練資料不在這個倉庫裡。

## 注意

- `darknet-master/results/` 目前只有一個空的 `tmp.txt`，沒有訓練結果。

## 研究流程圖、思維圖、時間表

```mermaid
flowchart TD
    A["碩士論文：基於 YOLO 模型之自動船舶監測系統"] --> B["選用 YOLOv4 模型家族"]
    B --> C["取得 darknet 框架原始碼"]
    C --> D["編譯 darknet"]
    D --> E["準備 YOLOv4 設定與權重檔"]
    E --> F["圖片偵測"]
    E --> G["影片偵測"]
    E --> H["網路攝影機即時偵測"]
    F --> I["檢視偵測結果"]
    G --> I
    H --> I
```

```mermaid
mindmap
  root((YOLOv4))
    模型家族
      YOLOv3
      YOLOv4
    darknet 框架
      訓練程式
      推論程式
      編譯設定
    推論方式
      圖片偵測
      影片偵測
      網路攝影機
    教學範例
      Jupyter 教學範例
    論文應用
      自動船舶監測
```

```mermaid
timeline
    title YOLOv4 研究與使用順序
    階段一 : 選定 YOLO 模型家族
    階段二 : 取得 darknet 框架原始碼
    階段三 : 編譯 darknet
    階段四 : 準備設定與權重檔
    階段五 : 執行圖片與影片偵測
    階段六 : 網路攝影機即時偵測
```

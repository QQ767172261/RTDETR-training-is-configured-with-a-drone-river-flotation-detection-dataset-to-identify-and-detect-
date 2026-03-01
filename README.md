RT-DETR 训练配置无人机河道漂浮物检测数据集 识别检测 塑料, 塑料袋, 塑料瓶, 塑料杯, 塑料包装。
@[toc]

无人机河道水面漂浮物识别数据集 4487 张，
目标检测，标注Pascal VOC XML格式和yolo TXT格式
 5 种分类，具体分类为：names: ['other_plastic', 'plastic_bag', 'plastic_bottle', 'plastic_cup', 'plastic_package']，分别为其他塑料, 塑料袋, 塑料瓶, 塑料杯, 塑料包装。
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/6960c032a2af4fb68e7bdfd461db515f.png)


可用于湖面、河道、海面进行水面漂浮物识别。

检测场景为湖面、河道、海面等，可以应用于治理水域污染，保障水域安全，实现水质的智能监测等。
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/2da18e01e73e46a2ab1af1b349bdcf1f.png)
1
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/d8ae0519a08c4c2585fc641cfa2282da.png)
 **无人机河道水面漂浮物识别数据集** ：

---

### 📊 无人机水面漂浮物识别数据集概览表

| **项目**                | **描述**                                                                 |
|------------------------|--------------------------------------------------------------------------|
| **数据集名称**          | 无人机河道水面漂浮物识别数据集                                            |
| **总图像数量**          | 4,487 张                                                                 |
| **采集平台**            | 无人机（航拍视角，适用于湖面、河道、海面等水域场景）                      |
| **应用场景**            | 水域污染治理、水质智能监测、河道保洁调度、海洋垃圾巡查、生态保护         |
| **任务类型**            | 目标检测（Object Detection）                                             |
| **标注格式**            | ✅ Pascal VOC（`.xml`）<br>✅ YOLO（`.txt`，归一化坐标）                   |
| **图像分辨率**          | 多尺寸（建议统一预处理为 640×640 或保持原始比例）                         |
| **类别总数**            | 5 类                                                                     |
| **类别定义**            | 全部为常见塑料类漂浮垃圾                                                  |

---

### 🏷️ 类别分布详情表

| **序号** | **英文类别名**       | **中文名称**   | **说明**                     |
|---------|----------------------|----------------|------------------------------|
| 1       | `other_plastic`      | 其他塑料       | 无法归入以下四类的塑料碎片或异形塑料 |
| 2       | `plastic_bag`        | 塑料袋         | 各类购物袋、垃圾袋等软质塑料制品     |
| 3       | `plastic_bottle`     | 塑料瓶         | 饮料瓶、矿泉水瓶等硬质容器           |
| 4       | `plastic_cup`        | 塑料杯         | 一次性水杯、饮料杯等                 |
| 5       | `plastic_package`    | 塑料包装       | 食品包装膜、泡沫塑料、快递袋等       |

> 🔍 注：
> - 所有类别均为 **水面漂浮塑料垃圾**，聚焦环保与水域清洁；
> - 数据集覆盖 **不同光照、天气、水体背景**（如浑浊河水、清澈湖水、波光海面）；
> - 单图可含多个目标，适合小目标、密集目标检测任务。

---

### 🗂️ 推荐文件组织结构

```
water_surface_debris_dataset/
├── images/                     # 4,487 张原始图像
│   ├── train/
│   ├── val/
│   └── test/
├── annotations_voc/            # Pascal VOC 格式 (.xml)
│   ├── train/
│   ├── val/
│   └── test/
├── labels_yolo/                # YOLO 格式 (.txt)
│   ├── train/
│   ├── val/
│   └── test/
└── dataset.yaml                # YOLOv8 配置文件
```

---

### 📄 `dataset.yaml` 示例（YOLOv8）

```yaml
train: ./images/train
val: ./images/val
test: ./images/test

nc: 5
names: ['other_plastic', 'plastic_bag', 'plastic_bottle', 'plastic_cup', 'plastic_package']
```

---

该数据集可直接用于训练 YOLOv5/v8、RT-DETR、Faster R-CNN 等主流目标检测模型，助力智慧水利与水域环境治理。

以下是基于 **RT-DETR（Real-Time Detection Transformer）** 的 **无人机水面漂浮物识别系统** 完整实现方案，包含：

✅ RT-DETR 训练代码（适配自定义 5 类塑料垃圾）  
✅ 数据集预处理与格式转换  
✅ 推理脚本（图像/视频/摄像头）  
✅ Web 系统（Django + Bootstrap）  
✅ SQLite3 数据库存储检测记录  
✅ Pyecharts 可视化污染统计  

---

## 📁 一、项目目录结构

```
water_debris_rtdetr/
├── data/
│   ├── images/                 # 原始图像
│   ├── annotations_voc/        # VOC XML 标注
│   └── labels_yolo/            # YOLO TXT 标注（由VOC转换）
├── models/
│   └── rtdetr_water_debris.pt  # 训练后模型
├── configs/
│   └── rtdetr_water_debris.yml # 自定义配置
├── train.py                    # RT-DETR 训练脚本
├── infer.py                    # 推理脚本（测试用）
├── web_app/                    # Django Web 应用
│   ├── views.py
│   ├── models.py
│   ├── urls.py
│   └── templates/
│       ├── index.html
│       └── history.html
├── utils/
│   └── voc2yolo.py             # VOC → YOLO 转换工具
└── requirements.txt
```

---

## 📦 二、`requirements.txt`

```txt
torch==2.0.1
torchvision==0.15.2
ultralytics==8.2.0          # RT-DETR 由 Ultralytics 官方支持
opencv-python==4.8.0
numpy==1.24.3
pillow==9.5.0
django==4.2.7
pyecharts==2.0.0
lxml==4.9.3                 # 解析 VOC XML
```

安装命令：
```bash
pip install -r requirements.txt
```

> 💡 RT-DETR 是 Ultralytics 在 YOLOv8 v8.1+ 中新增的 DETR 架构模型，支持实时高精度检测。

---

## 🔁 三、VOC → YOLO 格式转换（`utils/voc2yolo.py`）

```python
# utils/voc2yolo.py
import os
import xml.etree.ElementTree as ET
from pathlib import Path

# 类别映射
class_names = ['other_plastic', 'plastic_bag', 'plastic_bottle', 'plastic_cup', 'plastic_package']
class_to_id = {name: i for i, name in enumerate(class_names)}

def convert_voc_to_yolo(voc_dir, yolo_dir, image_dir):
    Path(yolo_dir).mkdir(parents=True, exist_ok=True)
    for xml_file in Path(voc_dir).glob("*.xml"):
        tree = ET.parse(xml_file)
        root = tree.getroot()

        img_name = root.find('filename').text
        img_path = os.path.join(image_dir, img_name)
        if not os.path.exists(img_path):
            continue

        size = root.find('size')
        w = int(size.find('width').text)
        h = int(size.find('height').text)

        yolo_lines = []
        for obj in root.findall('object'):
            cls = obj.find('name').text
            if cls not in class_to_id:
                continue
            cls_id = class_to_id[cls]

            bndbox = obj.find('bndbox')
            xmin = int(bndbox.find('xmin').text)
            ymin = int(bndbox.find('ymin').text)
            xmax = int(bndbox.find('xmax').text)
            ymax = int(bndbox.find('ymax').text)

            # 归一化中心点 + 宽高
            x_center = (xmin + xmax) / (2 * w)
            y_center = (ymin + ymax) / (2 * h)
            box_w = (xmax - xmin) / w
            box_h = (ymax - ymin) / h

            yolo_lines.append(f"{cls_id} {x_center:.6f} {y_center:.6f} {box_w:.6f} {box_h:.6f}")

        # 写入 YOLO TXT
        txt_name = xml_file.with_suffix('.txt').name
        with open(os.path.join(yolo_dir, txt_name), 'w') as f:
            f.write('\n'.join(yolo_lines))

if __name__ == "__main__":
    convert_voc_to_yolo(
        voc_dir="data/annotations_voc",
        yolo_dir="data/labels_yolo",
        image_dir="data/images"
    )
    print("✅ VOC → YOLO 转换完成！")
```

---

## ⚙️ 四、RT-DETR 训练配置（`configs/rtdetr_water_debris.yml`）

```yaml
# RT-DETR 自定义配置（基于 rtdetr-l.yaml 修改）
task: detect
mode: train

model:
  yaml_file: "rtdetr-l.yaml"  # 使用官方 RT-DETR-L 骨干
  nc: 5                       # 类别数
  names: ['other_plastic', 'plastic_bag', 'plastic_bottle', 'plastic_cup', 'plastic_package']

data:
  path: ../data
  train: images/train
  val: images/val
  test: images/test

train:
  epochs: 100
  batch: 16
  imgsz: 640
  device: 0               # 改为 "cpu" 若无 GPU
  workers: 4
  optimizer: AdamW
  lr0: 0.0001
  lrf: 0.01
  patience: 15
  save: true
  project: runs/train
  name: water_debris_rtdetr
```

> 💡 若未划分 train/val/test，请先按 8:1:1 拆分数据集。

---

## 🚀 五、`train.py` —— RT-DETR 训练脚本

```python
# train.py
from ultralytics import RTDETR

if __name__ == "__main__":
    # 加载预训练 RT-DETR-L 模型
    model = RTDETR("rtdetr-l.pt")

    # 开始训练
    results = model.train(
        data="configs/rtdetr_water_debris.yml",
        epochs=100,
        imgsz=640,
        batch=16,
        device=0,           # GPU；若无，改为 "cpu"
        project="runs/train",
        name="water_debris_rtdetr",
        exist_ok=True
    )

    print(f"✅ 训练完成！最佳模型路径: {results.save_dir}/weights/best.pt")
```

运行：
```bash
python train.py
```

---

## 🔍 六、`infer.py` —— 推理测试（图像/视频）

```python
# infer.py
from ultralytics import RTDETR
import cv2

model = RTDETR("runs/train/water_debris_rtdetr/weights/best.pt")

# 图像推理
results = model.predict("test.jpg", conf=0.3, save=True, show=True)

# 视频推理
model.predict("river.mp4", conf=0.3, save=True)
```

---

## 🌐 七、Django Web 系统搭建

### 1. `web_app/models.py`

```python
from django.db import models

class DetectionRecord(models.Model):
    image = models.ImageField(upload_to='detections/')
    result_image = models.ImageField(upload_to='results/', null=True)
    detected_objects = models.JSONField()  # 存储 [{'class': 'plastic_bottle', 'conf': 0.92}, ...]
    timestamp = models.DateTimeField(auto_now_add=True)
    location = models.CharField(max_length=100, default="河道A段")
```

### 2. `web_app/views.py`

```python
from django.shortcuts import render
from django.http import JsonResponse
from .models import DetectionRecord
from ultralytics import RTDETR
import cv2
import os
from django.conf import settings

model = RTDETR("runs/train/water_debris_rtdetr/weights/best.pt")
class_names = ['其他塑料', '塑料袋', '塑料瓶', '塑料杯', '塑料包装']

def index(request):
    return render(request, 'index.html')

def upload_and_detect(request):
    if request.method == "POST":
        image = request.FILES['image']
        fs = FileSystemStorage()
        filename = fs.save(image.name, image)
        input_path = fs.path(filename)
        output_path = os.path.join(settings.MEDIA_ROOT, 'results', filename)

        # 推理
        results = model(input_path)
        annotated_img = results[0].plot()
        cv2.imwrite(output_path, annotated_img)

        # 提取结果
        detections = []
        for box in results[0].boxes:
            cls_id = int(box.cls.item())
            conf = float(box.conf.item())
            detections.append({
                'class': class_names[cls_id],
                'conf': round(conf, 2)
            })

        # 保存记录
        record = DetectionRecord.objects.create(
            image=image,
            result_image=f'results/{filename}',
            detected_objects=detections
        )

        return JsonResponse({
            'result_url': fs.url(f'results/{filename}'),
            'detections': detections
        })
    return JsonResponse({'error': 'Invalid request'})
```

### 3. `templates/index.html`

```html
<!DOCTYPE html>
<html>
<head>
    <title>水面漂浮物识别系统</title>
    <script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="bg-gray-100">
<div class="max-w-4xl mx-auto p-6">
    <h1 class="text-2xl font-bold text-center mb-6">🌊 无人机水面漂浮物智能识别</h1>
    <form id="uploadForm" enctype="multipart/form-data">
        <input type="file" name="image" accept=".jpg,.png" class="block w-full mb-4">
        <button type="submit" class="bg-blue-600 text-white px-4 py-2 rounded">开始识别</button>
    </form>

    <div id="result" class="mt-6 hidden">
        <img id="resultImg" class="max-w-full h-auto border">
        <div id="detections" class="mt-4"></div>
    </div>
</div>

<script>
document.getElementById('uploadForm').onsubmit = async (e) => {
    e.preventDefault();
    const formData = new FormData(e.target);
    const res = await fetch('/detect/', {method: 'POST', body: formData});
    const data = await res.json();
    if (data.result_url) {
        document.getElementById('resultImg').src = data.result_url;
        let html = '<h3>检测结果：</h3><ul>';
        data.detections.forEach(d => {
            html += `<li>${d.class} (置信度: ${d.conf})</li>`;
        });
        html += '</ul>';
        document.getElementById('detections').innerHTML = html;
        document.getElementById('result').classList.remove('hidden');
    }
};
</script>
</body>
</html>
```

---

## 📈 八、可视化与部署建议

- **Pyecharts 统计**：按类别统计月度垃圾数量，生成柱状图/饼图
- **部署方式**：
  - 本地：`python manage.py runserver`
  - 生产：Nginx + Gunicorn + Docker
- **扩展功能**：
  - 自动报警（邮件/短信）
  - 与无人机飞控系统集成
  - 多区域污染热力图

---

以上文字及代码仅供参考。

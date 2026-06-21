# Lab 7 - Object Detection Image AI Integration

Du an Lab 7 tich hop xu ly anh va object detection bang Python. Ung dung ho tro nhan dien vat the tu anh/camera, tao anh da danh dau bounding box va ghi log ket qua phat hien.

## Noi dung chinh

- Ung dung FastAPI trong `lab7_object_detection_ai_integration/app.py`
- Giao dien web trong `lab7_object_detection_ai_integration/index.html`
- Script chay demo trong `lab7_object_detection_ai_integration/run_lab7_demo.py`
- Du lieu anh mau va anh ket qua trong `lab7_object_detection_ai_integration/data/`
- Log ket qua trong `lab7_object_detection_ai_integration/outputs/`
- Tai lieu huong dan va phan tich trong `lab7_object_detection_ai_integration/docs/`

## Cai dat

```bash
cd lab7_object_detection_ai_integration
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

## Chay ung dung

```bash
cd lab7_object_detection_ai_integration
uvicorn app:app --reload --host 0.0.0.0 --port 8000
```

Sau do mo trinh duyet tai:

```text
http://127.0.0.1:8000/
```

## Ghi chu

Model YOLO `yolov8n.pt` da duoc luu trong thu muc du an. Thu muc moi truong ao `.venv` khong duoc dua len GitHub vi co dung luong lon va co the cai lai bang `requirements.txt`.

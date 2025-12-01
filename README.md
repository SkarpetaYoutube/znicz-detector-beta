# Znicz Detector - YOLO

Model do wykrywania zniczy na zdjęciach przy użyciu YOLOv8.

## Wyniki

| Metryka | Wartość |
|---------|---------|
| mAP50 | 98.6% |
| Precision | 92.7% |
| Recall | 99.1% |
| Dataset | 928 zdjęć |

## Jak użyć
```bash
pip install ultralytics
```
```python
from ultralytics import YOLO

model = YOLO('znicz_v114/weights/best.pt')
results = model('zdjecie.jpg')
results[0].show()
```

## Struktura

- `znicz_v114/weights/best.pt` - wytrenowany model
- `znicz_v114/results.png` - wykresy treningu
- `znicze.yaml` - konfiguracja datasetu
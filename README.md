# OpenTrend — Fashion Trend Forecasting

OpenTrend estimates which fashion styles are rising. It combines:

- **Computer vision:** garment detection with YOLOv8 and image features from ResNet50
- **Market signals:** search interest from Google Trends (Pytrends)
- **Style clustering:** K-Means groups similar garments
- **Forecasting:** Prophet projects each trend forward

The Python package, its documentation and examples are in [`opentrend/`](opentrend/README.md).

```bash
cd opentrend
pip install -e .
```

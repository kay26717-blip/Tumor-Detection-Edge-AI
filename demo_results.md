# Demo Results Summary

## Test Set 1 (First Validation)

| Image | Ground Truth | Prediction | Confidence | Correct |
|-------|-------------|------------|------------|---------|
| test_benign_2.png | Benign Tumor | Tumor | 100.0% | ✓ |
| test_normal_2.png | Normal | No Tumor | 98.0% | ✓ |
| test_normal_1.png | Normal | No Tumor | 71.0% | ✓ |
| test_malignant_2.png | Malignant Tumor | Tumor | 63.5% | ✓ |
| test_malignant_1.png | Malignant Tumor | Tumor | 100.0% | ✓ |
| test_benign_1.png | Benign Tumor | Tumor | 88.2% | ✓ |

**Accuracy: 6/6 (100%)**

## Test Set 2 (Second Validation)

| Image | Ground Truth | Prediction | Confidence | Correct |
|-------|-------------|------------|------------|---------|
| benign (15).png | Benign Tumor | Tumor | 100.0% | ✓ |
| normal (8).png | Normal | No Tumor | 86.0% | ✓ |
| normal (71).png | Normal | No Tumor | 92.5% | ✓ |
| malignant (68).png | Malignant Tumor | Tumor | 92.9% | ✓ |
| malignant (106).png | Malignant Tumor | Tumor | 100.0% | ✓ |
| benign (3).png | Benign Tumor | Tumor | 100.0% | ✓ |

**Accuracy: 6/6 (100%)**

## Overall Performance

- **Total Images Tested:** 12
- **Correct Classifications:** 12/12 (100%)
- **Average Confidence (Tumor):** 91.0%
- **Average Confidence (Normal):** 86.9%
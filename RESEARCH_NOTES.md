# Research Notes

## Dataset consistency
All nine experiments are intended to use the same UGV-NBWASTE dataset linked in `README.md`. Check each notebook's download configuration to ensure it does not point to a different workspace, project, or version. Record the exact dataset release and split counts.

## Annotation format
The dataset is described as using oriented bounding-box annotations. Inspect each pipeline's label conversion. Converting oriented boxes to axis-aligned boxes can discard orientation information. Confirm that the model task and annotation format are compatible, and document any conversion.

## Evaluation comparability
Before comparing BYOL, DINO-style SSL, and PseudoStack, verify:
- The same evaluation split is used (validation versus test).
- The same images, class mapping, image size, and preprocessing are used.
- Confidence and IoU thresholds are consistent.
- Metrics are calculated under the same protocol.

Do not label validation metrics as test metrics. If image counts or splits differ, disclose this and avoid presenting the results as a directly controlled comparison.

## Credentials
Do not publish notebooks containing API keys. Read credentials from environment variables, for example:

```python
import os
ROBOFLOW_API_KEY = os.environ["ROBOFLOW_API_KEY"]
```

If a real key was committed publicly, revoke or rotate it. Deleting it from the latest notebook does not remove it from Git history.

## Reproducibility
For each run, record dataset version, split counts, classes, annotation format, architecture, pretrained checkpoint, training schedule, input resolution, batch size, optimizer, learning rate, seed, hardware, evaluation split, and metric settings.

## Licensing
Check the current dataset license and attribution terms on the source record. The repository's code license does not replace the dataset license.

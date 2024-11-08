# [ultralytics.engine.results.Results  ](https://docs.ultralytics.com/reference/engine/results/#ultralytics.engine.results.BaseTensor.to)
A class for storing and manipulating inference results. This class encapsulates the functionality for handling detection, segmentation, pose estimation, and classification results from YOLO models.  
## Attributes  
| Name | Type | Description |
|------|------|-------------|
| orig_img | ndarray | Original image as a numpy array |
| orig_shape | Tuple[int, int] | Original image shape in (height, width) format |
|boxes | [Boxes](https://docs.ultralytics.com/reference/engine/results/#ultralytics.engine.results.Boxes) | Object containing detection bounding boxes |
| masks | [Masks](https://docs.ultralytics.com/reference/engine/results/#ultralytics.engine.results.Masks) | Object containing detection masks |
| probs | [Probs](https://docs.ultralytics.com/reference/engine/results/#ultralytics.engine.results.Probs) | Object containing class probabilities for classification tasks |
| keypoints | [Keypoints](https://docs.ultralytics.com/reference/engine/results/#ultralytics.engine.results.Keypoints) | Object containing detected keypoints for each object |
| obb | [OBB](https://docs.ultralytics.com/reference/engine/results/#ultralytics.engine.results.OBB) | Object containing oriented bounding boxes |
| speed | Dict[str, float] | Dictionary of preprocess, inference, and postprocess speeds |
| names | Dict[int, str] | Dictionary mapping class IDs to class names |
| path | str | Path to the image file |

_keys	Tuple[str, ...]	

Tuple of attribute names for internal use.
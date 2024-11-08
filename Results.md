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
## Methods  
| Name | Description |
|------|-------------|
| [update](https://docs.ultralytics.com/reference/engine/results/#ultralytics.engine.results.Results.update) | Updates object attributes with new detection results |
| [cpu](https://docs.ultralytics.com/reference/engine/results/#ultralytics.engine.results.Results.cpu) | Returns a copy of the Results object with all tensors on CPU memory |
| [numpy](https://docs.ultralytics.com/reference/engine/results/#ultralytics.engine.results.Results.numpy) | Returns a copy of the Results object with all tensors as numpy arrays |
| [cuda](https://docs.ultralytics.com/reference/engine/results/#ultralytics.engine.results.Results.cuda) | Returns a copy of the Results object with all tensors on GPU memory |
| [to](https://docs.ultralytics.com/reference/engine/results/#ultralytics.engine.results.Results.to) | Returns a copy of the Results object with tensors on a specified device and dtype |
| [new](https://docs.ultralytics.com/reference/engine/results/#ultralytics.engine.results.Results.new) | Returns a new Results object with the same image, path, and names |
| [plot](https://docs.ultralytics.com/reference/engine/results/#ultralytics.engine.results.Results.plot) | Plots detection results on an input image, returning an annotated image |
| [show](https://docs.ultralytics.com/reference/engine/results/#ultralytics.engine.results.Results.show) | Shows annotated results on screen |
| [save](https://docs.ultralytics.com/reference/engine/results/#ultralytics.engine.results.Results.save) | Saves annotated results to file |
| [verbose](https://docs.ultralytics.com/reference/engine/results/#ultralytics.engine.results.Results.verbose) | Returns a log string for each task, detailing detections and classifications |
| [save_txt](https://docs.ultralytics.com/reference/engine/results/#ultralytics.engine.results.Results.save_txt) | Saves detection results to a text file |
| [save_crop](https://docs.ultralytics.com/reference/engine/results/#ultralytics.engine.results.Results.save_crop) | Saves cropped detection images |
| [tojson](https://docs.ultralytics.com/reference/engine/results/#ultralytics.engine.results.Results.tojson)  | Converts detection results to JSON format |  

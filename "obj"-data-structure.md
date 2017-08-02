## What Are They?
When storing information about the annotations for a given image, the program uses a JSON format. That JSON has the below properties:
* **name:** The name of the object being annotated
* **type:** The name of the tool used to annotate this object (polygon, line, or point)
* **data:** An Array that contains the data for this annotation type. Depending on the annotation type, the array can be structured differently. The data structure for each of the three annotation types are specified below:

#### Polygons:
```data``` has two arrays. ```data[0]``` stores the x-coordinates for each polygon while ```data[1]``` stores the y-coordinates. The first polygon then would have its x-coordinates stored in ```data[0][0]``` and its y-coordinates in ```data[1][0]```. The x coordinate of the first point in the first polygon would be data[0][0][0] and the y coordinate of the first point in the first polygon would be ```data[1][0][0]. The second polygon would be have x in ```data[0][1]``` and y in ```data[1][1]```. The coordinates are stored as pixel coordinates relative to the top left corner of the image (a point (100, 100) would be 100 pixels to the right and bottom of the top left corner)

#### Line:
```data``` has two arrays and its data structure is about the same as that for polygons. ```data[0]``` stores the x-coordinates for each line while ```data[1]``` stores the y-coordinates. The first line then would have its x-coordinates stored in ```data[0][0]``` and its y-coordinates in ```data[1][0]```. The second line would be have x in ```data[0][1]``` and y in ```data[1][1]```. The coordinates are stored as pixel coordinates relative to the top left corner of the image (a point (100, 100) would be 100 pixels to the right and bottom of the top left corner)

#### Point:
```data``` has two arrays and its data structure is about the same as that for polygons. ```data[0]``` stores the x-coordinates for each line while ```data[1]``` stores the y-coordinates. The first point would have its x coordinate in data[0][0] while its y-coordinate would be data [1][0]. 

**Note:** The data array is 3D for the Polygon and Line while it is 2D for the point
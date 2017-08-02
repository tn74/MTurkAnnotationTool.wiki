### The data is stored with the following properties:
* **assignmentID:** Stores the specific assignment (a single instance of a Turker working on a HIT) these annotations came from. This ID is used to approve or reject a Turker's work
* **annotations:** A list of each object that was annotated in this assignment
* **fileName:** The path needed to reach the raw image that was annotated from ```toWeb/public/images```
* **objs:** An array of "obj" objects that each represent all the annotations relating to a single object in that image. Click [here](https://github.com/tn74/MTurkAnnotationTool/wiki/%22objs%22-data-structure) to learn amore about this data type

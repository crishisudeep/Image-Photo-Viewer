Image / Photo Viewer Using Doubly Linked List

 1. Project Description

The Image / Photo Viewer is a Python-based application developed using a Doubly Linked List data structure. It allows users to manage and navigate through a collection of images.

Each image is stored as a node in the doubly linked list. Every node contains the image path and two links: one pointing to the previous image and another pointing to the next image.

 2. Objectives

- To implement a Doubly Linked List using Python.
- To add and delete images from the gallery.
- To navigate between previous and next images.
- To search for a particular image.
- To display the selected image.

 3. Technologies Used

- Programming Language: Python
- Platform: Google Colab
- Data Structure: Doubly Linked List
- Libraries:os and IPython.display

 4. Features

1. Add Image
2. Delete Image
3. View Next Image
4. View Previous Image
5. Display All Images
6. Show Current Image
7. Open Current Image
8. Search Image
9. Exit

 5. Data Structure Used

A Doubly Linked List is used to store and manage images.

Each node contains:

- image_path – stores the image file path.
- previous – points to the previous node.
- next – points to the next node.

The gallery maintains three important pointers:

- head – points to the first image.
- tail – points to the last image.
- current – points to the currently selected image.

 6. How to Run

1. Open the project notebook in Google Colab.
2. Run the code cells in order.
3. Upload the required image files when prompted.
4. Use the menu to add, delete, search, and navigate through images.
5. Select the Exit option to stop the program.

 7. Testing

The project includes 8 test cases covering:

- Adding images.
- Moving to the next image.
- Moving to the previous image.
- Deleting an image.
- Searching for an image.
- Handling an empty gallery.
- Handling invalid deletion positions.
- Deleting the last image.

 8. Conclusion

This project demonstrates the practical implementation of a Doubly Linked List using Python. It provides an easy way to manage and navigate images while demonstrating insertion, deletion, searching, and traversal operations.

 9. Author

Project: Image / Photo Viewer  
Language: Python  
Data Structure: Doubly Linked List
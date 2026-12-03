# IMPLEMENTATION OF OPENING AND CLOSING
##  Developed By

## Name: janani D
## Register No: 212225040142

## Aim

To write a Python program using OpenCV to perform morphological Opening and Closing operations on an image.

---

## Software Required

1. Anaconda – Python 3.7
2. Jupyter Notebook / VS Code
3. OpenCV (cv2)
4. NumPy
5. Matplotlib

---

##  Algorithm

Step 1: Import the required libraries: OpenCV, NumPy, and Matplotlib.

Step 2: Create or load an input image containing foreground objects.

Step 3: Display the original input image.

Step 4: Create a structuring element (kernel) of suitable size.

Step 5: Morphological Opening
    - Apply the Opening operation using cv2.morphologyEx().
    - Opening consists of Erosion followed by Dilation.
    - Remove small foreground noises while preserving larger objects.
    - Display the opened image.
    
Step 6: Morphological Closing
    - Apply the Closing operation using cv2.morphologyEx().
    - Closing consists of Dilation followed by Erosion.
    - Fill small holes and gaps within foreground objects.
    - Display the closed image.
   
---

## PROGRAM

```

import cv2
import numpy as np
import matplotlib.pyplot as plt

# Create a blank image
image = np.zeros((500, 500, 3), dtype=np.uint8)

# Add text on the image using cv2.putText
font = cv2.FONT_HERSHEY_SIMPLEX
cv2.putText(image, 'UDHAYA S', (100, 250), font, 1, (255, 255, 255), 2, cv2.LINE_AA)

# Create a simple square kernel (3x3)
kernel = np.ones((3, 3), np.uint8)

# Display the input image
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB for displaying
plt.title("Input Image with Text")
plt.axis('oN')

# Opening is erosion followed by dilation
opened_image = cv2.morphologyEx(image, cv2.MORPH_OPEN, kernel)

# Display the result of Opening
plt.imshow(cv2.cvtColor(opened_image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB
plt.title("Opening Operation")
plt.axis('oN')

# Closing is dilation followed by erosion
closed_image = cv2.morphologyEx(image, cv2.MORPH_CLOSE, kernel)

plt.imshow(cv2.cvtColor(closed_image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB
plt.title("closed Operation")
plt.axis('oN')

```

---

##  Output

<img width="390" height="415" alt="image" src="https://github.com/user-attachments/assets/b1e5a0c0-58a8-4fd1-b958-e4a0e0abbbd8" />

<img width="393" height="405" alt="image" src="https://github.com/user-attachments/assets/4157a004-f4d1-4b09-aa50-55afb1be3655" />

<img width="397" height="408" alt="image" src="https://github.com/user-attachments/assets/8a53b14f-e96f-465d-8b76-a5271ee5df38" />

---

##  Result

Thus, the morphological operations Opening and Closing are successfully implemented using Python and OpenCV.

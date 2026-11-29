# Experiment 07: Lane Detection

### **Developed By:**
- **Name:** HARISH R
- **Register No:** 212224230085

### **Aim:**
To implement a basic lane detection pipeline using OpenCV by completing missing code segments at specified locations.

### **Learning Objectives:**
- Understand each stage of image processing.
- Learn how to build a complete computer vision pipeline.
- Practice writing code in guided sections.

### **Software Used:**
- Anaconda – Python 3.7+
- Jupyter Notebook / VS Code
- OpenCV (`cv2`)
- NumPy
- Matplotlib

---

### **Algorithm & Explanation:**

1. **Step 1: Import Libraries**  
   Import the necessary computer vision and mathematical libraries: `cv2` for image processing, `numpy` for numerical array operations, and `matplotlib.pyplot` for visualization.

2. **Step 2: Read the Image**  
   Load the input test image using `cv2.imread()`.

3. **Step 3: Convert to Grayscale**  
   Convert the multi-channel BGR image to single-channel grayscale using `cv2.cvtColor()` with `cv2.COLOR_BGR2GRAY`. This simplifies computation and prepares the image for gradient analysis.

4. **Step 4: Display Images**  
   Visualize both the original RGB image and grayscale image side-by-side using `matplotlib.pyplot`.

5. **Step 5: Thresholding**  
   Apply binary thresholding using `cv2.threshold()` to segment features of interest from the background.

6. **Step 6: Region of Interest (ROI)**  
   Apply a polygonal mask using `cv2.fillPoly()` and `cv2.bitwise_and()` to isolate the lower trapezoidal region containing the road/lanes and discard irrelevant background noise.

7. **Step 7: Edge Detection (Canny)**  
   Execute the Canny Edge Detection algorithm using `cv2.Canny()` to detect strong intensity gradients.

8. **Step 8: Gaussian Blur**  
   Smooth edges and reduce high-frequency noise using `cv2.GaussianBlur()`.

9. **Step 9: Hough Transform**  
   Apply Probabilistic Hough Line Transform using `cv2.HoughLinesP()` to identify line segments corresponding to lane boundaries.

10. **Step 10: Lane Detection Logic**  
    Draw the identified lines onto a transparent layer and overlay them onto the original image using `cv2.addWeighted()`.

---

### **Program:**

```python
# ==========================================
# Experiment 07: Lane Detection
# Name: Harish R
# Register No: 212224230085
# ==========================================

# Step 1: Import Libraries
import cv2
import numpy as np
import matplotlib.pyplot as plt

# Step 2: Read the Image
# Read the image using OpenCV
###
# Your Code Here
###
image = cv2.imread('image.jpg')

# Step 3: Convert to Grayscale
# Convert to grayscale.
###
# Your Code Here
###
gray_image = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)

# Step 4: Display Images
plt.figure(figsize=(10, 5))
###
# Your Code Here
###
plt.subplot(1, 2, 1)
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))
plt.title("Original Image")
plt.axis('off')

plt.subplot(1, 2, 2)
plt.imshow(gray_image, cmap='gray')
plt.title("Grayscale Image")
plt.axis('off')
plt.tight_layout()
plt.show()

# Step 5: Thresholding
# Apply thresholding
threshold = 
###
# Your Code Here
###
threshold = cv2.threshold(gray_image, 150, 255, cv2.THRESH_BINARY)[1]

plt.figure(figsize=(6, 4))
plt.imshow(threshold, cmap='gray')
plt.title("Thresholded Image")
plt.axis('off')
plt.show()

# Step 6: Region of Interest (ROI)
# ROI masking already provided
# (Do not modify)
height, width = threshold.shape[:2]
mask = np.zeros_like(threshold)
polygon = np.array([[
    (0, height),
    (width, height),
    (int(width * 0.65), int(height * 0.5)),
    (int(width * 0.35), int(height * 0.5))
]], np.int32)
cv2.fillPoly(mask, polygon, 255)
roi_image = cv2.bitwise_and(threshold, mask)

plt.figure(figsize=(6, 4))
plt.imshow(roi_image, cmap='gray')
plt.title("ROI Masked Image")
plt.axis('off')
plt.show()

# Step 7: Edge Detection (Canny)
# Perform Edge Detection
###
# Your Code Here
###
edges = cv2.Canny(roi_image, 50, 150)

plt.figure(figsize=(6, 4))
plt.imshow(edges, cmap='gray')
plt.title("Edge Detected Image")
plt.axis('off')
plt.show()

# Step 8: Gaussian Blur
# Apply Gaussian Blur
###
# Your Code Here
###
smoothed = cv2.GaussianBlur(edges, (5, 5), 0)

plt.figure(figsize=(6, 4))
plt.imshow(smoothed, cmap='gray')
plt.title("Smoothed Image")
plt.axis('off')
plt.show()

# Step 9: Hough Transform
# Detect lines using Hough Transform
###
# Your Code Here
###
lines = cv2.HoughLinesP(smoothed, 1, np.pi / 180, threshold=50, minLineLength=30, maxLineGap=15)

line_image = np.zeros_like(image)
if lines is not None:
    for line in lines:
        x1, y1, x2, y2 = line.reshape(4)
        cv2.line(line_image, (x1, y1), (x2, y2), (0, 255, 0), 2)

plt.figure(figsize=(6, 4))
plt.imshow(cv2.cvtColor(line_image, cv2.COLOR_BGR2RGB))
plt.title("Detected Lines")
plt.axis('off')
plt.show()

# Step 10: Lane Detection Logic
# Already implemented
# (Do not modify)
final_lane_image = cv2.addWeighted(image, 0.8, line_image, 1.0, 0.0)

plt.figure(figsize=(6, 4))
plt.imshow(cv2.cvtColor(final_lane_image, cv2.COLOR_BGR2RGB))
plt.title("Final Lane Detection Output")
plt.axis('off')
plt.show()
```

---

### **Outputs:**

#### 1. Original Image & 2. Grayscale Image

![alt text](image.png)

#### 3. Thresholded Image


![alt text](image-1.png)

#### 4. ROI Masked Image


![alt text](image-2.png)

#### 5. Edge Detected Image


![alt text](image-3.png)

#### 6. Smoothed Image

![alt text](image-4.png)




#### 7. Detected Lines


![alt text](image-5.png)

#### 8. Final Lane Detection Output

![alt text](image-6.png)

---

### **Result:**
Thus, the lane detection pipeline is successfully implemented by completing the missing code sections. The system detects and highlights lane lines effectively.

---



# WORKSHOP -4: Coin Detection using OpenCV in Python

---

## Aim:
To detect and count coins in an image using Python and OpenCV by applying image processing techniques such as grayscale conversion, Gaussian Blur, Canny Edge Detection and contour detection.

---

## Algorithm:

**Step 1:**

Import the required libraries: OpenCV, NumPy and Matplotlib.

**Step 2:**

Load the input coin image using cv2.imread().

**Step 3:** 

Convert the original image into a grayscale image.

**Step 4:**

Apply Gaussian Blur to remove noise and smooth the image.

**Step 5:**

Apply Canny Edge Detection to identify the coin boundaries.

**Step 6:**

Find the contours using cv2.findContours().

**Step 7:**

Calculate the area of each contour and remove small unwanted contours.

**Step 8:**

Detect coins using the minimum enclosing circle.

**Step 9:**

Draw green circles around the detected coins and display their numbers.

**Step 10:**

Count the total number of detected coins.

**Step 11:**

Display the original image, grayscale image, blurred image, edge image and final detected image using Matplotlib.

---

## Program:

### Developed By
### Tamil pavalan M
### 212223110058

```
import cv2
import numpy as np
import matplotlib.pyplot as plt
import os
image_path = "Coin.jpg" 
# Load image
image = cv2.imread(image_path)
if image is None:
    raise FileNotFoundError(f"Image not found at {image_path}")
gray = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)
blurred = cv2.GaussianBlur(gray, (11, 11), 0)
edges = cv2.Canny(blurred, 30, 150)
contours, _ = cv2.findContours(edges.copy(), cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)
output = image.copy()

coin_count = 0
for contour in contours:
    # Filter out small contours (noise)
    area = cv2.contourArea(contour)
    if area < 300:
        continue

    # Draw contour
    ((x, y), radius) = cv2.minEnclosingCircle(contour)
    if radius > 15:
        coin_count += 1
        cv2.circle(output, (int(x), int(y)), int(radius), (0, 255, 0), 2)
        cv2.putText(output, f"{coin_count}", (int(x - 10), int(y + 10)),
                    cv2.FONT_HERSHEY_SIMPLEX, 0.6, (0, 0, 255), 2)

print(f"Total coins detected: {coin_count}")
Total coins detected: 19
plt.figure(figsize=(12, 6))
plt.subplot(1, 2, 1)
plt.title("Original Image")
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))
plt.axis("off")
plt.subplot(1, 2, 2)
plt.title(f"Detected Coins: {coin_count}")
plt.imshow(cv2.cvtColor(output, cv2.COLOR_BGR2RGB))
plt.axis("off")

plt.show()

fig, axs = plt.subplots(1, 5, figsize=(20, 6))

axs[0].imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))
axs[0].set_title("Original Image")
axs[0].axis("off")

axs[1].imshow(gray, cmap='gray')
axs[1].set_title("Grayscale Image")
axs[1].axis("off")

axs[2].imshow(blurred, cmap='gray')
axs[2].set_title("Blurred Image")
axs[2].axis("off")

axs[3].imshow(edges, cmap='gray')
axs[3].set_title("Edge Detection (Canny)")
axs[3].axis("off")

axs[4].imshow(cv2.cvtColor(output, cv2.COLOR_BGR2RGB))
axs[4].set_title(f"Detected Coins: {coin_count}")
axs[4].axis("off")

plt.tight_layout()
plt.show()
```

---

## Output:

<img width="950" height="464" alt="download" src="https://github.com/user-attachments/assets/11649e7a-28e7-44f5-988f-b2ba48a6b945" />

<img width="1990" height="423" alt="download" src="https://github.com/user-attachments/assets/690945ea-ac19-4d40-a0c4-72028906cccc" />

---

## Result:
Thus, coin detection was successfully implemented using Python and OpenCV. A total coins were detected and counted in the input image.

---

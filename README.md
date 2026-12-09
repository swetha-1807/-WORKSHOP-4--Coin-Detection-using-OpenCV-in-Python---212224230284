# -WORKSHOP-4--Coin-Detection-using-OpenCV-in-Python---212224230284

## NAME: SWETHA K
## REGISTER NUMBER: 212224230284

## Aim

To detect coins in an image using OpenCV by identifying their contours, drawing circles around them, and counting the total number of coins.

## Software Required

- Python

- Anaconda

- Jupyter Notebook

- OpenCV

- NumPy

- Matplotlib

## Algorithm

1. Import the required Python libraries.

2. Read the input image containing coins.

3. Convert the image into grayscale.

4. Apply Gaussian Blur to reduce noise.

5. Apply Canny Edge Detection to identify edges.

6. Find the external contours in the image.

7. Filter small contours to remove noise.

8. Detect coin boundaries using minimum enclosing circles.

9. Draw circles and label the detected coins.

10. Count the total number of detected coins.

11. Display the original image and detected coin image.

## Program

```
import cv2
import numpy as np
import matplotlib.pyplot as plt
import os

image_path = r"C:\Users\admin\Downloads\COIN.jpg"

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

```

## Output

Total coins detected: 1

<img width="540" height="277" alt="Screenshot 2026-12-09 190543" src="https://github.com/user-attachments/assets/2b9bf276-eab4-4207-8ddb-f7d4efc57944" />

<img width="550" height="140" alt="Screenshot 2026-12-09 190606" src="https://github.com/user-attachments/assets/7144ae52-d424-4dc8-8dc4-d994fd8a32c3" />

## Result
Thus, coins were successfully detected, marked, and counted using contour detection and OpenCV in Python.








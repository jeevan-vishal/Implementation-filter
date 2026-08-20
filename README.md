# Image Smoothing and Sharpening Using OpenCV

## Aim

To write a Python program using OpenCV to apply different smoothing filters (Averaging, Weighted Averaging, Gaussian, Median) and sharpening filters (Laplacian Kernel and Laplacian Operator) for image enhancement, and display each result separately along with the original image for comparison.

---

## The program performs the following operations:

- Read and display an input image  
- Apply Averaging filter  
- Apply Weighted Averaging filter  
- Apply Gaussian filter  
- Apply Median filter  
- Apply Laplacian sharpening using kernel  
- Apply Laplacian operator  
- Display all outputs for comparison  

---

##  Software Used

- Anaconda – Python 3.7  
- Jupyter Notebook / VS Code  
- OpenCV (cv2)  
- NumPy  
- Matplotlib  

---

##  Algorithm

### Step 1:
Import the required libraries: OpenCV, NumPy, and Matplotlib.

### Step 2:
Read the input image (e.g., `image.jpg`).

### Step 3:
Convert the image from BGR to RGB format for display.

### Step 4:
Apply Averaging Filter using `cv2.blur()`.

### Step 5:
Apply Weighted Averaging Filter using a custom kernel with `cv2.filter2D()`.

### Step 6:
Apply Gaussian Filter using `cv2.GaussianBlur()`.

### Step 7:
Apply Median Filter using `cv2.medianBlur()`.

### Step 8:
Apply Laplacian Sharpening using Kernel with `cv2.filter2D()`.

### Step 9:
Convert image to grayscale and apply Laplacian Operator using `cv2.Laplacian()`.

### Step 10:
Display all filtered images using a grid layout for comparison.

---

##  Developed By

- **Name:** Jeevan Vishal.G.D
- **Register No:** 212224240062
## 1. Smoothing Filters
  ## i) Using Averaging Filter
~~~

import cv2
import matplotlib.pyplot as plt
import numpy as np
image1=cv2.imread("dipt.jpg")
image2=cv2.cvtColor(image1,cv2.COLOR_BGR2RGB)
kernel=np.ones((11,11),np.float32)/169
image3=cv2.filter2D(image2,-1,kernel)
plt.figure(figsize=(9,9))
plt.subplot(1,2,1)
plt.imshow(image2)
plt.title("Original Image")
plt.axis("off")
plt.subplot(1,2,2)
plt.imshow(image3)
plt.title("Average Filter Image")
plt.axis("off")
plt.show()

~~~

  ## ii) Using Weighted Averaging Filter
~~~


kernel1=np.array([[1,2,1],[2,4,2],[1,2,1]])/16
image2=cv2.cvtColor(image1,cv2.COLOR_BGR2RGB)
image3=cv2.filter2D(image2,-1,kernel1)
plt.subplot(1,2,1)
plt.imshow(image2)
plt.title("Original Image")
plt.axis("off")
plt.subplot(1,2,2)
plt.imshow(image3)
plt.title("Weighted Average Filter Image")
plt.axis("off")
plt.show()
~~~


  ## iii) Using Gaussian Filter

~~~



gaussian_blur=cv2.GaussianBlur(image2,(33,33),0,0)
plt.subplot(1,2,1)
plt.imshow(image2)
plt.title("Original Image")
plt.axis("off")
plt.subplot(1,2,2)
plt.imshow(gaussian_blur)
plt.title("Gaussian Blur")
plt.axis("off")
plt.show()

~~~
  ## iv)Using Median Filter
  ~~~


median=cv2.medianBlur(image2,13)
plt.figure(figsize=(9,9))
plt.subplot(1,2,1)
plt.imshow(image2)
plt.title("Original Image")
plt.axis("off")
plt.subplot(1,2,2)
plt.imshow(median)
plt.title("Median Blur")
plt.axis("off")
plt.show()
  ~~~

## 2. Sharpening Filters
  ## i) Using Laplacian Linear Kernal

 ~~~




kernel2=np.array([[-1,-1,-1],[2,-2,1],[2,1,-1]])
image3=cv2.filter2D(image2,-1,kernel2)
plt.subplot(1,2,1)
plt.imshow(image2)
plt.title("Original Image")
plt.axis("off")
plt.subplot(1,2,2)
plt.imshow(image3)
plt.title("Laplacian Kernel")
plt.axis("off")
plt.show()

~~~
  ## ii) Using Laplacian Operator

~~~


laplacian=cv2.Laplacian(image2,cv2.CV_64F)
plt.subplot(1,2,1)
plt.imshow(image2)
plt.title("Original Image")
plt.axis("off")
plt.subplot(1,2,2)
plt.imshow(laplacian)
plt.title("Laplacian Operator")
plt.axis("off")
plt.show()


~~~
##  Output

### Smoothing Filters

## Averaging filter produces blurred image 

<img width="853" height="243" alt="image" src="https://github.com/user-attachments/assets/2cb8036d-694a-48f4-972c-934e830a38bd" />


## Weighted averaging provides smoother result with less distortion  

<img width="635" height="175" alt="image" src="https://github.com/user-attachments/assets/b819d0d6-e26e-4d3e-9cf3-e107c2e7a513" />


## Gaussian filter preserves edges better while reducing noise  

<img width="595" height="179" alt="image" src="https://github.com/user-attachments/assets/fef0a97c-dd26-4186-a378-a8e0515cc979" />


## Median filter removes salt-and-pepper noise effectively  

<img width="824" height="239" alt="image" src="https://github.com/user-attachments/assets/a1a903f0-3f1f-4e6b-b8ae-47f0f22b62b8" />


###  Sharpening Filters

## Laplacian kernel enhances edges and fine details  

<img width="612" height="181" alt="image" src="https://github.com/user-attachments/assets/0bf4999f-79ba-4729-9c67-44d47454ee14" />



## Laplacian operator detects edges clearly in grayscale  

<img width="831" height="231" alt="image" src="https://github.com/user-attachments/assets/c212d41d-9dff-44c3-ae59-661d356388cb" />


---

##  Result

Thus, smoothing filters and sharpening filters are successfully implemented using OpenCV.

The smoothing filters reduce noise and improve image quality, while sharpening filters enhance edges and details for better feature extraction.

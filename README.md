# CSE360 - Intorduction to Mobile Robotics - Spring 2025

# Homework 1

# Image Processing

**Due Date: 2/11/2025 EOD**

## Assignment

In this assignment you will learn the Matlab programming language by completing a basic image processing task. I've provided you with the following image of three Easter eggs against a dark background. You will follow a series of steps to help you isolate the eggs from the background in a process known as image segmentation. There are built-in functions to do this kind of thing in Matlab that are very effective, but we will do so using just the basic Matlab operators in order to become more familiarized with the programming language. 

I ask a number of questions throughout the assignment. When indicated, you should answer these in a file called `answers.md` and upload that to your forked repository.

### Opening an Image

To open an image in Matlab, use the `imread()` function. You can find the documentation here: 

https://www.mathworks.com/help/matlab/ref/imread.html

FYI: you can print the documentation of any function in the Matlab terminal using the `help` command. For example `>>> help imread` will print the above documentation right in the console.

This will create a 756x1008x3 matrix, which you should see listed in the "Workspace" pane.

**Q1: How should you interpret the dimensions of the matrix?** 

## Displaying an image

You can display an image from within Matlab using the `imshow()` function. It takes a NxMx3 matrix as input, and displays the image in a window.

https://www.mathworks.com/help/images/ref/imshow.html

## Saving an image

You can save an image to your harddrive using the `imsave()` command. This function is a litte different from `imshow()`; it doesn't take a matrix, but it takes a handle to a figure. You can get this handle from the return of `imshow()`, e.g. `h = imshow(image);` then `imsave(h);`. This will cause a filesystem dialogue to appear that you can use to save the image to disk. For this assignment, you should save your images in `bmp` format.

https://www.mathworks.com/help/images/ref/imsave.html

## Selecting a subimage

You can use the basic Matlab operators to select a subimage within the loaded image. To do this, you will have to use the concepts of indexing and specifying a range.

Here are some instructions on how to index into a matrix in Matlab:

https://www.mathworks.com/help/matlab/math/array-indexing.html

And here are some instructions on the colon operator, `:`, which allows you to create a vector with a range of numbers:

https://www.mathworks.com/help/matlab/ref/colon.html

**Q2 Use these two operators to select a subimage within the image loaded from disk. The subimage should start at 300x300, and be 100 pixels on each side. Save this image to disk as `q2.bmp`, and upload it to your forked assignment repository.**

## Calculating an average

For this part, I want you to calculate some statistics about the full image loaded from disk. Namely, we want to calculate the average red, green, and blue value in this picture. To do so, you'll find the `mean()` function handy.

**Q3 Find the average red, green, and blue values for the entire image and report those values in answers.md. Also find the average red, green and blue values for the subimage I had you create in the previous section.**

## Calculating the average color of the eggs

Now you can combine selecting a sub image and calculating an average to find the average color of the 4 eggs. You'll probably have to use some trial and error to figure out the coordinates of the eggs within the image, but I want you to isolate each one and create a subimage for each using the technique laid out above. Try not to allow any of the brown background color in the subimage. It's okay if you don't include all of the egg in the subimage.

**Q4 Save each subimage as a separate file and upload them to your forked assignment repository. Call them `blue.bmp`, `yellow.bmp`, `pink.bmp`, and `orange.bmp`.**

**Q5 What is the average red, green, and blue color for each egg? Report these values in `answers.md`**

## EC Challenge: Threshold the image to isolate the eggs

This is an extra-credit challenge problem for those who want to test their skills. Use the above techniques (not a built-in Matlab function) to threshold the image loaded from disk to segment each egg from the rest of the image. 

Use the average color you calcualted for each egg, and determine a color range within 5% of the calculated average value. For example, if your rgb value for the yellow egg was around `[237 208  112]`, then the range of colors you would accept would be between `[248 218 118]` and `[225 197 107]`. Make sure that no value is larger than 255. 

Create a mask that is of size 756x1008 (the size of the image from disk), where each value is a 0 if the corresponding pixel in the image falls outside of the range, and 1 if it falls within that range. Use this mask to create two additional matricies: inliers and outliers. Each matrix should be 756x1008x3. For the inlier matrix, the color of each pixel should be [0 0 0] unless it falls within the color range, in which case it should be the color of that pixel in the original image. Similarly for the outliers matrix, the color of each pixel should be [0 0 0] unless it falles *outside* of the color range.

Do this for each egg, and save the corresponding thresholded images as `blue-threshold-in.bmp`, `blue-threshold-out.bmp`, etc. 

## Instructions

The process of working on assignments will proceed as follows:

1. Fork the relevant repository into your CSE 360 group namespace. [Instructions](https://docs.gitlab.com/ee/workflow/forking_workflow.html#creating-a-fork)

2. Clone your newly forked repository to your computer. Your repository should be hosted at 
```
https://gitlab.com/<your user name>-cse360/<assignment name>
```
You can use the following git command with the appropriate values substituted to customize it for you:
```
git clone https://gitlab.com/<your user name>-cse360/<assignment name>
```
[Instructions](https://docs.gitlab.com/ee/gitlab-basics/start-using-git.html#clone-a-repository) 

3. Write the necessary code to get your project to pass the tests.

4. Push the changes you made locally to your gitlab repository. Follow the instructions [here](https://githowto.com/staging_and_committing) (read sections 6, 7 and 8) about staging and committing changes.

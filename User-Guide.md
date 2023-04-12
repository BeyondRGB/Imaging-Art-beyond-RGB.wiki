# User Guide
### Contents
<li><a href="#overview">Overview</a></li>
<li><a href="#exampleImages">Example Images</a></li>
<li><a href="#process">Process</a></li>
<li><a href="#demo">BeyondRGB Demo</a></li>
<li><a href="#spectralPicker">Spectral Picker</a></li>
<li><a href="#calibrationCharts">Calibration Charts</a></li>
<li><a href="#issues">Issues Running BeyondRGB</a></li>
------------------------------------------------------------------

### Overview
Spectral imaging is a powerful technique that enables higher color accuracy than conventional RGB capture, as well as material identification capabilities. However, it is still relatively unused for everyday museum photography due to perceived complexity and high cost. BeyondRGB is a standalone spectral image processing tool that is user-friendly, yet capable of handling complex image data. It integrates existing image calibration routines and repackages them into a standalone application, enabling a simpler user experience over current methods. A user is able to import a number of RAW images and receive a true spectral image in the form of a TIFF file. You will only need to make a few basic selections before the images are processed. Finally, you will be able to view and interact with the output images and also inspect reports detailing the accuracy of the color and spectral calibrations developed during processing.
Use of this application requires 6 or 8 raw images that meet the following specifications:
    <ul>
        <li><p>
            <b>2 art images (optional)</b> (Images of the same piece of artwork under two different lighting conditions)
        </p></li>
        <li><p>
            <b>2 color target images</b> (Images of the same color target under the same two different lighting conditions)
        </p></li>
        <li><p>
            <b>2 flatfield images:</b> (Images of a white sheet under the same two different lighting conditions)
        </p></li>
        <li><p>
            <b>2 darkfield images:</b> (Images taken with the same camera with the lens cap on - note these can be copies of the same image)
        </p></li>
    </ul>

The two images of the art can also include the targets, and in that case only the 6 images are required.
    <hr/>
    <h3 id="exampleImages">Required Image Examples</h3>
    <table style="margin-top: 20px">
    <tr>
        <th>Lighting Condition A&emsp;</th>
        <th>Lighting Condition B&emsp;</th>
    </tr>
    <tr>
        <td>
            Art A
            ![](https://github.com/BeyondRGB/beyondrgb.github.io/blob/master/resources/artA.png)
        </td>
        <td>
            Art B
            ![](https://github.com/BeyondRGB/beyondrgb.github.io/blob/master/resources/artB.png)
        </td>
    </tr>
    <tr>
        <td>
            Target A
            ![](https://github.com/BeyondRGB/beyondrgb.github.io/blob/master/resources/targetA.png)
        </td>
        <td>
            Target B
            ![](https://github.com/BeyondRGB/beyondrgb.github.io/blob/master/resources/targetB.png)
        </td>
    </tr>
    <tr>
        <td>
            Flatfield A
            ![](https://github.com/BeyondRGB/beyondrgb.github.io/blob/master/resources/whiteA.png)
        </td>
        <td>
            Flatfield B
            ![](https://github.com/BeyondRGB/beyondrgb.github.io/blob/master/resources/whiteB.png)
        </td>
    </tr>
    <tr>
        <td>
            Darkfield A
            ![](https://github.com/BeyondRGB/beyondrgb.github.io/blob/master/resources/darkfield_A.ARW)
        </td>
        <td>
            Darkfield B
            ![](https://github.com/BeyondRGB/beyondrgb.github.io/blob/master/resources/darkfield_B.ARW)
        </td>
    </tr>
    </table>
    <div style="padding-left: 50px">
        <b>Calibrated Output Image</b>
        ![](https://github.com/BeyondRGB/beyondrgb.github.io/blob/master/resources/calibrated.png)
    </div>
    <hr/>
    <h3 id="process">Process</h3>
This is the homepage, the first thing you will see upon starting the application. You immediately have the option to begin processing a new image set or to view an already-processed set (and its corresponding calibration data).
![](https://github.com/BeyondRGB/beyondrgb.github.io/blob/master/resources/homePage.png)
Let's begin with processing an image. The first thing you will see is a screen to upload your image set. Let's use our example images from above. Then click "next".

![](https://github.com/BeyondRGB/beyondrgb.github.io/blob/master/resources/uploadImages.png)
![](https://github.com/BeyondRGB/beyondrgb.github.io/blob/master/resources/uploadImages2.png)

This is the page where you can specify where you would like the output files saved to. Simply choose a file location and click "next".

![](https://github.com/BeyondRGB/beyondrgb.github.io/blob/master/resources/selectOutputDestination.png)

Now we must tell the application which images are which. Drag and drop the images into the boxes with their correct roles or use the auto-sort button which can sort files into their correct roles based on their naming patterns. Click "next" to choose a sharpening level or skip that step.

![](https://github.com/BeyondRGB/beyondrgb.github.io/blob/master/resources/imageRoleSorting.png)
![](https://github.com/BeyondRGB/beyondrgb.github.io/blob/master/resources/imageRoleSorting2.png)

Now we must tell the application where the color target is. Click the '+' to add a selection grid. Choose the corresponding reference data from the dropdown - in our case it is the "CCSG" target. Drag and reshape the selection grid, so it covers the color target in your image. Finally, enter the row and column of a white patch in the grid - in our case we are using row 5 and column 5. Note that the white patch is highlighted, so you can be sure that you have selected the correct one. Now you can begin processing!

![](https://github.com/BeyondRGB/beyondrgb.github.io/blob/master/resources/colorTargetSelector.png)
![](https://github.com/BeyondRGB/beyondrgb.github.io/blob/master/resources/colorTargetSelector2.png)

Processing an image can take up to a few minutes, but it will run faster on newer computers. It will run through each step of the process, and it will provide progress data, so you know which step it is currently on. Once complete, you will have the option to <a href="#spectralPicker">view the image</a> or process another image. Alternatively, you can also navigate to <a href="#calibrationCharts">calibration reports</a> to view calibration data for this run.

![](https://github.com/BeyondRGB/beyondrgb.github.io/blob/master/resources/processing.png)
![](https://github.com/BeyondRGB/beyondrgb.github.io/blob/master/resources/processing2.png)

Great job, you've successfully spectrally calibrated your first images with BeyondRGB!

### BeyondRGB Demo
[Demo Video on Youtube](https://www.youtube.com/embed/N124uBt3vFs)

### Spectral Picker

So you have already processed an image, and you want to see its spectral reflectance data. The spectral picker allows you to select certain portions of the calibrated image to view its spectral curves. You can resize your brush, and you can view individual curves or stack spectral curves to compare multiple patches of the same image on the same graph.

![](https://github.com/BeyondRGB/beyondrgb.github.io/blob/master/resources/spectralPicker.png)
![](https://github.com/BeyondRGB/beyondrgb.github.io/blob/master/resources/spectralPicker2.png)

### Calibration Charts

So you have already processed an image, and you want to see its calibration data. The calibration page allows you to view data specific to the calibration of a single image processed with BeyondRGB.

![](https://github.com/BeyondRGB/beyondrgb.github.io/blob/master/resources/calibrationGraphs.png)
![](https://github.com/BeyondRGB/beyondrgb.github.io/blob/master/resources/calibrationGraphs2.png)
![](https://github.com/BeyondRGB/beyondrgb.github.io/blob/master/resources/calibrationGraphs3.png)
![](https://github.com/BeyondRGB/beyondrgb.github.io/blob/master/resources/calibrationGraphs4.png)

### Issues Running BeyondRGB

[If your computer blocks the application because it is from an "unidentified" developer (mac)](https://www.youtube.com/embed/7EEO1hbGTnc)
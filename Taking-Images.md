# Taking Images

Have KSTARs/EKOS running and connected to indi. [[See Configuring EKOS|Configuring EKOS]]

* On the EKOS camera page:
![EKOS-camera](https://user-images.githubusercontent.com/40527717/233898596-32e8d486-e05c-4780-9f4b-f071171abdef.png)

* Preliminarily set the exp and gain
  * Use the 'Take an Image' icon (blue dot)
  * Then on the FITS viewer page analyze the histogram or statistics side bar to determine is these are good settings
    * Click on the graph or bars icon on the right
  * Rinse and repeat.
![FITSviewer-histo](https://user-images.githubusercontent.com/40527717/233899372-7442ed52-807d-47fa-8eb8-bf7ece509917.png)
![FITSviewer-stats](https://user-images.githubusercontent.com/40527717/233899382-c817d68b-7e67-4180-8a77-a07abb03a7c3.png)

Once you have a good image:
* Set the temp, exp, gain, offset, target name and directory.
* Make sure Type is set to 'Light'
* Set Delay if needed
* Use the Framing (double arrow icon) or Video (red dot) to focus
  * Note: you can zoom in (mouse wheel or icons) on the FITS viewer page
* Set the count, then click on the '+' icon above the large white square on the right.
  * This will add this job to the queue (you could fill this up for the night!)
![EKOS-camera-queue](https://user-images.githubusercontent.com/40527717/233899952-b5bb3480-367a-4647-9915-923c30de4f6a.png)

* Now click on the black right-pointing triangle below and on the right of the queue area
  * There will either be a black square icon or a double bar icon to stop/cancel/pause

* Other icons of interest - located above the queue area
  * '+', add another job to the queue
  * '-', hilite a jobs in the queue then click this to remove that job
  * up chevron, move a hilited job up in the queue
  * down chevron, move a hilited job down in the queue
  * dual curved arrows, reset jobs back to active (after completed or canceled)
  * person icon, set the name of the observer

After each image, the FITS viewer will update with the latest image
* You can use the histogram, stats, view the header and select previous images
  * Note: only images taken by the queue will be available to view as previous images
  * If you want to save a test image, click the 'Save As' button
![FITSviewer-header](https://user-images.githubusercontent.com/40527717/233900997-4b32b100-5fa0-4d03-b883-a9797edc71b3.png)



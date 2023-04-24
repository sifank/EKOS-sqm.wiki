## Configuring EKOS

Start KSTARS and click on the dome icon to start EKOS.  
![KSTARS-main](https://user-images.githubusercontent.com/40527717/233897618-700946e4-1558-485a-82e1-295668ae7bcb.png)


Example not connected EKOS page:
![EKOS-not-connected](https://user-images.githubusercontent.com/40527717/233894893-e1c7aee2-a88b-4012-88c5-9c19f065be4f.png)

On the EKOS page click the pencil to create a new profile and fill out accordingly:
![Profile](https://user-images.githubusercontent.com/40527717/233895265-a9634745-b81d-47b1-8c85-99e664006703.png)

After saving the profile, click the left pointing triangle to connect to INDI.  The INDI page should come up showing four tabs:  Telescope Simulator, GPSD, KOBS Weather and ZWO Camera:
![indi-zwo](https://user-images.githubusercontent.com/40527717/233895470-6c6d6095-99f1-4698-bdd3-5ffff26385b0.png)

It might bring up a Optical Train page. Fill it out as in this image.  If it doesn't, then on the EKOS camera page, there is a pencil by the 'Train' field you can click on to set this.
![EKOS-optical-train](https://user-images.githubusercontent.com/40527717/233896133-dc27aeff-e20b-4536-9ab7-8fe885a1e8f6.png)

On the EKOS Camera page:
* Set the Cooler temp field, click 'On'
* Set the Exposure
* Set the Gain and Offset
* Set the Target name
* Set the Directory to where you want the images stored on your 'CLIENT' system (tablet/phone/mac/desktop)
* Under the large white square on the right, there's a blue dot, click that to take an image
* Next to that is a two arrow'ed icon, that will loop taking images
* Next to that is a pedestal with a red dot in it - that will bring up a video screen (useful for focus)
* NOTE: the actions so far will only display images, not save them.  See [[Taking Images|Taking Images]]
* NOTE: if the camera page is blank - you need to file out the profile page (see above)
![EKOS-camera](https://user-images.githubusercontent.com/40527717/233896985-6bc3b11a-303c-4f67-8009-62e54887c8cb.png)

Example Image screen:
![FITSimage](https://user-images.githubusercontent.com/40527717/233897294-d08f0001-1a40-4609-8fd3-565c9dcbee1d.png)





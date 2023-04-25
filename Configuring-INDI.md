# Configuring INDI

The INDI server runs on the Raspberry Pi.  It has a web server that allows selection of the INDI drivers to start.  This also allows you to create different profiles for different configurations, for example, allskysqm, telescope with B&W camera and filters, a telescope with a color camera, etc.

The URL is http://allskysqm.local:8624 or http://10.42.0.1:8624

Example IndiServer web page:
![Screenshot 2023-04-23 at 22-25-38 allskysqm INDI Web Manager](https://user-images.githubusercontent.com/40527717/233907140-77c96bdb-6366-4340-b442-96b3e7f43190.png)

The 'sqm' profile should already exist.
* Click on the down chevron on the Drivers field to see what's selected or to modify the selection
* If you change it, then click on the downarrow-bar icon to the right of the Profile field to save your changes.
* There's stop button that changes to a start button pending on it's state
* On the right are the server status fields, you can click on the refresh button if needed

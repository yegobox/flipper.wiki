# OverView
Flipper needs to auto print the receipt, this way it can be compatible with the POS device we are intending to use.
![WhatsApp Image 2022-06-08 at 4 02 13 AM](https://user-images.githubusercontent.com/8529700/172892484-3c5b7311-ac5f-40e5-8515-f4389d28e93a.jpeg)
For this consideration we want the user to auto print, this has more use case 

# Feature Implementation
We will have two applications one running in flutter and that is where the receipt's image is generated.
The generated receipt's image shall be placed in a common directory suggested being a flipper Directory.
the second app which shall be built into java shall listen on this directory for change i.e new created file event.
on this event shall proceed and print the image to the printer.
N.B: it is possible for this app to access the same directory since it will be running on the same device.
### Why two Apps?
We have two apps to avoid cost of implementing flutter plugin to access the printing module which is written in java
and plus, we don't know if we could achieve speed by using platform channel to communicate from flutter back to java
and this could be time consuming and more likely to be error prone.

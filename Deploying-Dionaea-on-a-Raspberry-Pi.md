## Deploying Dionaea on a Raspberry Pi using MHN
**by [nathanmyee](https://github.com/nathanmyee)**

For questions regarding this article, please contact <modern-honey-network@googlegroups.com>.

## Requirements
* Raspberry Pi (obviously!)
* SD card (4GB or larger)
* HDMI cable
* Monitor with HDMI input
* Ethernet cable
* Router or switch with an Ethernet port
* USB keyboard
* USB mouse (optional)
* Micro USB power adapter (at least 700mA at 5V)

## Deployment Steps

### Downloading Software
0. Insert the SD card into the card reader.

1. Format the SD card. We recommend using [SD Formatter 4.0](https://www.sdcard.org/downloads/formatter_4/) which is compatible with a Mac or Windows computer. **IMPORTANT**: formatting the the SD card will remove all of the files currently on the SD card.

![screen shot 2014-07-18 at 9 51 38 am](https://cloud.githubusercontent.com/assets/820464/3630870/eaf4edac-0eaf-11e4-8ddc-3eeeb723cbcd.png)

2. Download [NOOBS LITE](http://downloads.raspberrypi.org/NOOBS_lite_latest), which will assist with the installation of Raspian. Extract the ZIP file by double-clicking on the ZIP file.  

	Alternatively, run the following commands:  
`curl -L 'http://downloads.raspberrypi.org/NOOBS_lite_latest' > noobs_pi.zip`  
`unzip noobs_pi.zip`

![screen shot 2014-07-18 at 9 52 48 am](https://cloud.githubusercontent.com/assets/820464/3630871/eaf735da-0eaf-11e4-8040-6cb1ab225125.png)

3. Copy the extracted files (approximately 23MB) to the SD card.

![screen shot 2014-07-18 at 9 55 11 am](https://cloud.githubusercontent.com/assets/820464/3630872/eaf979ee-0eaf-11e4-88ba-f18312a2f82a.png)

4. Safely eject your SD card.


### Installing Raspbian
1. Plug the USB keyboard, HDMI monitor, and ethernet cable into the Raspberry Pi. (Note: the USB mouse is optional.)

2. Plug the micro USB cable into the Raspberry Pi to power it on.

3. Upon booting, you will see a list of operating systems. If you're using a mouse, check the box next to `Raspbian [RECOMMENDED]`. If you're using a keyboard, press the spacebar to select `Raspbian [RECOMMENDED]`. Click on the `Install (i)` icon or press the "i" key to install Raspbian.

![dsc_0975](https://cloud.githubusercontent.com/assets/820464/3630855/ead7fff8-0eaf-11e4-95a7-fa6e5da76106.JPG)

![dsc_0976](https://cloud.githubusercontent.com/assets/820464/3630854/ead7ebda-0eaf-11e4-82cb-35c5faaeaaf7.JPG)

4. Click "Yes" or press "Enter" to confirm that all of the data will be overwritten on the SD card.

![dsc_0977](https://cloud.githubusercontent.com/assets/820464/3630856/ead9a4de-0eaf-11e4-82bf-10ecb72edc9f.JPG)

5. Depending on the speed of your Internet connection and SD card, this process can take somewhere between 5 minutes to several hours, days or months.

![dsc_0978](https://cloud.githubusercontent.com/assets/820464/3630857/eae0c480-0eaf-11e4-8271-df1ef93e80d1.JPG)

6. Click "Yes" or press "Enter" to confirm that the OS(es) installed successfully.

![dsc_0979](https://cloud.githubusercontent.com/assets/820464/3630858/eae15738-0eaf-11e4-9b1f-e40d4099ff08.JPG)

7. Press the down arrow key once. `2 Change User Password` should be highlighted. Press "Enter". Press "Enter" again to confirm that you will enter a new password.

![dsc_0982](https://cloud.githubusercontent.com/assets/820464/3630859/eae2bce0-0eaf-11e4-944c-4eff8505a707.JPG)

![dsc_0983](https://cloud.githubusercontent.com/assets/820464/3630860/eae5d65a-0eaf-11e4-806d-fe3019bad42d.JPG)

8. Type in your new password. (Note: even though you won't see anything, your password is still being entered.) Press "Enter" once you're done typing your password.

![dsc_0984](https://cloud.githubusercontent.com/assets/820464/3630861/eae6e504-0eaf-11e4-99e3-ffbe1c0a09a0.JPG)

9. Retype your password. Once you're done, press "Enter."

![dsc_0985](https://cloud.githubusercontent.com/assets/820464/3630862/eae734dc-0eaf-11e4-9043-d719c2602e89.JPG)

10. Press "Enter" to confirm that you've successfully changed your password.

![dsc_0986](https://cloud.githubusercontent.com/assets/820464/3630863/eaea4d2a-0eaf-11e4-804b-dc92404250c8.JPG)

11. Press the down arrow key until `8 Advanced Options` is highlighted. Press "Enter." Press the down arrow key until `A4 SSH` is highlighted. Press "Enter."

![dsc_0987](https://cloud.githubusercontent.com/assets/820464/3630864/eaea7232-0eaf-11e4-99ad-2e3c3c055504.JPG)

![dsc_0988](https://cloud.githubusercontent.com/assets/820464/3630865/eaeb8596-0eaf-11e4-8121-3cc58c08d573.JPG)

12. Press "Enter" to enable SSH access. Press "Enter" to confirm that SSH access has been enabled.

![dsc_0989](https://cloud.githubusercontent.com/assets/820464/3630866/eaef03e2-0eaf-11e4-97f1-dac46222440d.JPG)

![dsc_0990](https://cloud.githubusercontent.com/assets/820464/3630867/eaf0583c-0eaf-11e4-9145-32952e7e4c6e.JPG)

13. Press the right arrow key twice. "Finish" should be highlighted. Press "Enter."

![dsc_0991](https://cloud.githubusercontent.com/assets/820464/3630868/eaf0cfce-0eaf-11e4-923d-736e71cbac49.JPG)

### Installing Dionaea
1. Run `ifconfig` and press "Enter." Look at the second line, which should look something like `inet addr:192.168.15.150 Bcast: 192.168.15.255 Mask:255.255.255.0`. Take note of the IP address after `inet addr`.

![dsc_0992](https://cloud.githubusercontent.com/assets/820464/3630869/eaf3c012-0eaf-11e4-8b1a-55e3655880e0.JPG)

2.  We're done with the Raspberry Pi for now. On your host machine with MHN installed, open a new terminal window and run `ssh pi@{IP address from step 1}`. In my case, I ran `ssh pi@192.168.15.150`. You will receive a warning about the authenticity of the host. Type `yes` and press "Enter". This will only happen once since this is the first time that your host machine has SSH'ed into the Raspberry Pi.

![screen shot 2014-07-18 at 10 43 21 am](https://cloud.githubusercontent.com/assets/820464/3630873/eaf9c3d6-0eaf-11e4-830a-358c04ece3cf.png)

3.  Type your password and press "Enter."

![screen shot 2014-07-18 at 10 43 35 am](https://cloud.githubusercontent.com/assets/820464/3630874/eafc4dae-0eaf-11e4-8dbf-c116a88282e2.png)

4.  Go to the MHN web interface. For example, if I followed this [guide](https://github.com/threatstream/mhn/wiki/Getting-up-and-running-using-Vagrant), I would type in `http://10.254.254.100` into my web browser. Click on the "Deploy" tab and select "Raspberry Pi Dionaea" from the drop down menu.

![pi](https://cloud.githubusercontent.com/assets/820464/3630889/0c2bc036-0eb0-11e4-87fc-6bb1e45b1fa1.jpg)

5.  Copy the deploy command and run it in your terminal window. Since you're SSH'ed into your Raspberry Pi, you are executing this command on the Raspberry Pi. The script should take approximately 5-10 minutes to run.

![screen shot 2014-07-18 at 11 08 40 am](https://cloud.githubusercontent.com/assets/820464/3630875/eafcc13a-0eaf-11e4-978a-9dbcd3d5e2a4.png)

![screen shot 2014-07-18 at 11 09 05 am](https://cloud.githubusercontent.com/assets/820464/3630876/eafe366e-0eaf-11e4-8846-d61aec9d8fc7.png)

6.  Once the script is done executing, click on the "Sensors" tab. If you see the Raspberry Pi in the list of sensors, you've successfully deployed your Raspberry Pi as a Dionaea honeypot. Congratulations!

![screen shot 2014-07-18 at 11 39 27 am](https://cloud.githubusercontent.com/assets/820464/3630877/eaff5cb0-0eaf-11e4-829c-837418974705.png)

![screen shot 2014-07-18 at 11 40 00 am](https://cloud.githubusercontent.com/assets/820464/3630878/eb02d8fe-0eaf-11e4-8c74-60a68918017a.png)

### Notes
* The steps for installing Dionaea on the Raspberry Pi can be found on this [blog post](http://droidtoo.blogspot.com/2013/05/setting-up-dionaea-on-raspberry-pi.html).
* If you're deploying on an internal network, please follow our [guide](https://github.com/threatstream/mhn/wiki/Getting-up-and-running-using-Vagrant).
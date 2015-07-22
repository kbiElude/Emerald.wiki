* **I'm not getting any sound! If I set a breakpoint in audio_device_init(), I can see that BASS reports no audio devices. All other apps work just fine on my 64-bit Linux installation**

    Since Emerald is 32-bit only at the time of writing, you need to install 32-bit version of libasound for BASS to be able to detect the devices flawlessly. Under Ubuntu, you'd do:

        sudo apt-get install libasound2:i386 libasound2-plugins:i386
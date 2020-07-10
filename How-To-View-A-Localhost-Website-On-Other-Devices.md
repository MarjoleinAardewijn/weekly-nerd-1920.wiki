Sometimes when your building a responsive website and are testing it in your localhost you want to view it on other devices to test if it works and looks good on those devices as well. \
One way is to go to the DevTools from Chrome and use the device toolbar. Sure, you can get a good idea from how it will look on other devices, but nothing is better than testing it on the device itself. This because you also have to deal with all the different settings users can have, the browser they use and the version of the browser. In some browsers, some CSS properties or JavaScript functions aren't supported due to the version of the browser or the browser itself. You can check the support of the properties or functions via caniuse.com and write fallbacks if it isn't supported in some versions of browsers it needs to supported on, but even then, you'll need to test if it works and still looks the way you intended to. 

To test properly you'll need to test on a lot of different devices, even older ones. Only then you'll know for sure your website will work and look good on **all** the devices and browsers your website needs to support. Because, there's nothing that will perfectly emulate an actual device or browser better than the device or browser itself!

But how can you test your website, which you have on your dev computer, on other devices? You could deploy your website to, for example, Heroku but that can take a lot of time since you'll then need to deploy every time you want to test your website. A much easier way is to go to your localhost on the device you want to test on. But... how do I do this?

It's very simple! First, you'll need to **make sure your dev computer and the device you want to test on are connected to the same WiFi network**. This is very important, because if this is not the case it simple won't work!

When you made sure your devices are all connected to the same WiFi network, you'll need to **serve to localhost**. On your dev computer, serve your website in whatever way you usually do to serve it over a `localhost` address. Make sure to note what port number it's being served on. In the example, we're noting `3030`.

<br>
<img width="299" alt="Localhost port number 3030" src="https://user-images.githubusercontent.com/23479038/85922888-b6c95e00-b886-11ea-9742-ac672038f833.png">
<br>
<br>

Now you need to **find your Local IP Address**. If you are working on a Mac, go to _**System Preferences > Network**_. Then select "Wi-Fi" in the left sidebar if it isn't already selected.

<img width="780" alt="Screenshot 2020-06-27 at 15 02 13" src="https://user-images.githubusercontent.com/23479038/85923020-ed53a880-b887-11ea-9b52-37c3890eaa51.png">

Under "Status: **Connected**", you should be able to see "Wi-Fu is connected to <network name> and has the IP address <**local IP address**>." Take note of that IP address! 

Please **note** that it's common for your Local IP Address to change automatically when your device or other devices connect or disconnect from your network. So you can't really bookmark this address. Instead, you'll have to look up your Local IP Address each time you're starting with testing. Most of the time it will say throughout the rest of the day.

When you found your Local IP Address you can view it on another device. You do this to go to the browser on that device and navigate to: `http://<Local IP Address>:<port number>`.

<br>
<img width="502" alt="Screenshot 2020-06-27 at 15 26 26" src="https://user-images.githubusercontent.com/23479038/85923368-a915d780-b88a-11ea-82aa-7654bb51cdfd.png">
<br>
<br>

For example, if I was serving on `localhost:3030` and my Local IP Address is `192.168.1.2`, on another device's, in this case my phone's, browser I would navigate to `http://192.168.1.2:3030`. The `http://` is important, don't leave it off!

Now, wasn't that simple! Finally you can view and test your website on other devices!! :tada::relieved:

## Conclusion

The most proper way to test your website is to do this on real devices. Only then you'll know for sure if it works and looks the way you intended. There are multiple ways to view and test your website on other devices, but the fastest and most of all, easiest way is to use your localhost. Just try it yourself, I'm sure you'll be amazed with how easy it is!

## Sources

- [Medium](https://medium.com/@prowe214/tip-how-to-view-localhost-web-apps-on-your-phone-ad6b2c883a7c)
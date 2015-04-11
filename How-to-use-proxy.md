# mitmproxy

## Installing mitmproxy

```
pip install mitmproxy
```

## Installing certificate in your device (iOS / Android)

In OS X, certificate its in the following path:

```
~/.mitmproxy 
```

![certs](http://cl.ly/image/241X1t192V1X/Image%202015-04-11%20at%209.31.38%20a.%20m..png)

Im going to use **mitmproxy-ca-cert.cer**

Send it by email to your device (iOS), open it and install it:

![certios](https://mitmproxy.org/doc/screenshots/ios-profile.png)

![certios](https://mitmproxy.org/doc/screenshots/ios-warning.png)

![certios](https://mitmproxy.org/doc/screenshots/ios-installed.png)

If you are going to use android device, transfer your cert to your external SD card.

Go to Settings -> Security -> Credential Storage, and select "Install from storage":

![androidcert](https://mitmproxy.org/doc/certinstall/android-settingssecuritymenu.png)

![androidcert](https://mitmproxy.org/doc/certinstall/android-settingssecurityinstallca.png)

![androidcert](https://mitmproxy.org/doc/certinstall/android-settingssecurityuserinstalledca.png)

## Using mitmproxy (sniffing auth_token from out device)

Run mitmproxy in your computer:

```
mitmproxy
```

In your device, set a proxy to your computers IP at port `8080`

Now we open Snapchat, and we will see all requests in mitmproxy:

![mitmproxy](http://cl.ly/image/1X3934183u07/Image%202015-04-11%20at%209.42.57%20a.%20m..png)

![login](http://cl.ly/image/3N402r3y2M08/Image%202015-04-11%20at%209.45.23%20a.%20m..png)

Press `Tab` to go to `Response`

And search for `auth_token`

**Note:** In iPhone we are still researching for getting its auth and token.

Once you have the `auth_token` (from an android device). You can create a file in `Snap-API/src` folder called `auth-<Your Username>.dat`. And you can log in to your account directly.
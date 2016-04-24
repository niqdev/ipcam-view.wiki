### How setup the IpCam url

This guide should help you to identify the correct url needed by IpCam demo to work properly.

First of all, connect to your ip camera home page using a browser like Chrome, it should looks like this

![ipcam-inspect](https://github.com/niqdev/ipcam-view/blob/master/images/ipcam-inspect.png)

then right-click with the mouse on the camera and choose `Inspect` (it can vary depending on your browser)

![ipcam-url](https://github.com/niqdev/ipcam-view/blob/master/images/ipcam-url.png)

now you should be able to see the complete url of your camera, update your settings and you are good to go!

<img src="https://github.com/niqdev/ipcam-view/blob/master/images/ipcam-settings.png" alt="ipcam-settings" height="600" />
<img src="https://github.com/niqdev/ipcam-view/blob/master/images/ipcam-demo.png" alt="ipcam-demo" height="600" />

### VPN ip conflicts
You might experience ip conflicts between your internet network and VPN network:
```bash
netstat -rn
sudo route -n add -host IPCAM_ADDRESS GATEWAY_ADDRESS -ifp ppp0
```
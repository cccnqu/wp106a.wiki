# 深入 electron.js 

* [Deep dive into Electron’s main and renderer processes](https://medium.com/@ccnokes/deep-dive-into-electrons-main-and-renderer-processes-7a9599d5c9e2)

> The basic rule is: if a module is GUI or low-level system related, then it should be only available in the main process. 

> if you have a page with 2 webviews in it, you’ll have 3 renderer processes — one for the parent hosting the 2 webviews, and then one for each webview. 

![](https://cdn-images-1.medium.com/max/1000/1*-zqAENneDn62xAKmrPTqnA.png)

## 關於 remote

* https://github.com/electron/electron/blob/master/docs/api/remote.md

> The remote module provides a simple way to do inter-process communication (IPC) between the renderer process (web page) and the main process.

> In Electron, GUI-related modules (such as dialog, menu etc.) are only available in the main process, not in the renderer process. 

> In order to use them from the renderer process, the ipc module is necessary to send inter-process messages to the main process. 

> With the remote module, you can invoke methods of the main process object without explicitly sending inter-process messages
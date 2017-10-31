# 深入 electron.js 

* [Deep dive into Electron’s main and renderer processes](https://medium.com/@ccnokes/deep-dive-into-electrons-main-and-renderer-processes-7a9599d5c9e2)

> The basic rule is: if a module is GUI or low-level system related, then it should be only available in the main process. 

> if you have a page with 2 webviews in it, you’ll have 3 renderer processes — one for the parent hosting the 2 webviews, and then one for each webview. 

![](https://cdn-images-1.medium.com/max/1000/1*-zqAENneDn62xAKmrPTqnA.png)
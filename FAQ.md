### How does the bookmarklet work?

The bookmarklet contains a small amount of JavaScript that:
* Loads jQuery if it hasn't already been loaded by the host page
* If the page contains frames, looks for the largest viewport within the frameset
* Creates an draggable iFrame containing the mobile version of SuperGenPass
* Sends a message to the iFrame (using [HTML5 postMessage][post-message]) containing the domain of the host page
* Stands by to receive the generated password from SuperGenPass (also using HTML5 postMessage)

### Why does the bookmarklet load the mobile version? Why can't it be self-contained?

When using a bookmarklet on a third-party site, it is **impossible** to detect a potentially hostile JavaScript environment. The page could essentially hijack core JavaScript functions, simulate SuperGenPass, and trick you into handing over your master password.

To mitigate this, the bookmarklet loads the mobile version of SuperGenPass over TLS. That way, you type your master password into a safe environment that is protected by your browser's cross-site scripting restrictions. The generated password is then sent to the host page using HTML5 postMessage, where the bookmarklet verifies that it came from SuperGenPass.

For extra protection, you should provide a "salt" using the advanced settings of SuperGenPass. This will generate a unique "identicon" (based on your salt) that you will see whenever you load SuperGenPass. If you don't recognize the identicon, that could be an indication that someone is trying to intercept your master password.

[post-message]: http://en.wikipedia.org/wiki/Web_Messaging
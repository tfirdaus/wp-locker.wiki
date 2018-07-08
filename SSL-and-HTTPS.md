**WP-Locker** comes with a self-signed certificate installed on the container which will allow loading the localhost over HTTPS.

Simply type the following command to get started:

```
bash bin/start.sh --https
```

This command will install WordPress and switch the URLs on the site will load over `https://` to avoid [Mixed Content error](https://developer.mozilla.org/en-US/docs/Web/Security/Mixed_content).

However, one problem with a self-signed SSL certificate is that the browsers will not trust it, as the certificate is not signed from a _unauthenticated_ source. You'll likely see an error message when viewing the localhost in the browser.
 To get the browsers to trust the self-signed certificate, follow these steps :

### macOS

- Open the **Keychain Access** application, in _Finder > Applications > Utilities_
- Unlock the access to the keychain by clicking on the big lock icon
- Select the "System" keychains and drag and drop `wp-locker-crt.pem` from the `ssl/cert` directory into the application window
- Right-click on the certificate and select "Get Info"
- Select "Always Trust" for the "Secure Socket Layers (SSL)" option

Once it's set, refresh the site in the browser; the green padlock should now appear on our localhost site.
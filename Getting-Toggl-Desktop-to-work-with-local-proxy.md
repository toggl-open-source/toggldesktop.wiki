### Please note that this method can make the app open to man-in-the-middle attacks and should only be done if you know what you are doing and are sure that the certificate is valid.Use at your own risk!

When using a local proxy it can be that Toggl Desktop is not working properly as it can't identify the SSL certificate. To fix this issue you can add your local SSL certificate info to the app cert file and everything works as expected.

## Windows

Add your local cert info (copy the content of the cert) to the end of `cacert.pem` file located in the Toggl Desktop app folder.

```
C:\Users\<username>\AppData\Local\TogglDesktop\cacert.pem
```

## MacOS

Add your local cert info (copy the content of the cert) to the end of `cacert.pem` file located in the Toggl Desktop app folder.

```
/Applications/TogglDesktop.app/Contents/Resources/cacert.pem
```

## Linux

Add your local cert info (copy the content of the cert) to the end of `cacert.pem` file located:

wherever you unpacked the `tar.gz` file.

or in case you used the `deb` file

```
/opt/toggldesktop/cacert.pem
``` 


After adding the cert info to the `cacert.pem` file, the certificate is identified by Toggl Desktop and the app will be able to connect to Toggl servers without a problem.


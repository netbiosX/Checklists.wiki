# Manifest File Review
Ensure that the **debuggable** tag is set to false.

````
<application
android:debuggable="false"
</application>
````
The application should disallow the creation of backup files as they might contain sensitive information.
```
<application
android:allowBackup="false"
</application>
```
````
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"/>
````

# Certificate Pinning
TODO
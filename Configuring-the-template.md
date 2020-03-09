Here's an overview of the structure of the template, configured with the default settings. Click to expand.

[![Overview of the template](https://github.com/librespeed/speedtest-android/blob/master/.github/template_fsm.png?raw=true)](https://github.com/librespeed/speedtest-android/blob/master/.github/template_fsm.png?raw=true)

### Download the template
The first thing to do is download latest version of the template:
```
git clone https://github.com/librespeed/speedtest-android
```

Now you will have a directory containing the template project and some documentation. Open the Speedtest-Android project in Android Studio.

### Setting the package name
The template's default package name is `your.name.here.speedtest`; this must be changed to allow distribution. Typically it's going to be something like `com.yourdomain.speedtest`.

* Right click app and click Open Module settings
* Go to Modules > app > Default config, change Application ID to your new package name and press Ok
* Expand app and double click manifests
* Update `package="your.name.here.speedtest"` with your new package name
* Expand app > java > com > fdossena > speedtest > ui
* Open MainActivity.java and update `import your.name.here.speedtest.R` with your new package name
* Do the same thing for GaugeView.java
* Build the application

### Adding your test points
Expand app > assets and open ServerList.json. Here you will find a list of test servers expressed as a JSON array.

* Select all and delete
* Add your test points following this syntax:  
    ```json
    [
        {
            "name":"My Test Server 1",
            "server":"//example.yourdomain.com",
            "dlURL":"garbage.php",
            "ulURL":"empty.php",
            "pingURL":"empty.php",
            "getIpURL":"getIP.php"
        },
        {
            ...
        }
        ...
    ]
    ```
    If you want the test to load this list from an URL instead of a file, just put the URL that you want to be loaded in the file in quotes, like this:
    ```
    "//mydomain.com/ServerList.json"
    ```
    The syntax of the remote JSON file is the same as the local one.
* Save the file

Here's a more in-depth explanation of what the individual fields for each servers are:
* __`"name"`__: User friendly name (eg. `"Milan, Italy"`)
* __`"server"`__: URL to the server where LibreSpeed is installed. If it only supports HTTP or HTTPS, specify it; if it supports both, simply use // followed by the address
* __`"dlURL"`__: Path on your server where the download test can be performed (typically `"garbage.php"` or `"backend/garbage.php"`)
* __`"urURL"`__: Path on your server where the upload test can be performed (typically `"empty.php"` or `"backend/empty.php"`)
* __`"pingURL"`__: Path on your server where the ping/jitter test can be performed (typically `"empty.php"` or `"backend/empty.php"`)
* __`"getIpURL"`__: Path on your server where the IP address and ISP info can be fetched (typically `"getIP.php"` or `"backend/getIP.php"`)

__Important__: This app DOES NOT handle HTTP redirects (3xx codes)!

### Telemetry and results sharing
If you want to enable telemetry and results sharing, edit TelemetryConfig.json. Here you need to add the information about your telemetry server (LibreSpeed frontend server). This feature is disabled by default.

* Follow this syntax:  
```json
{
    "telemetryLevel":"full",
    "server":"//speedtest.yourdomain.com",
    "path":"results/telemetry.php",
    "shareURL":"results/?id=%s"
}
```
* Save the file

Here's a more in-depth explanation of what the individual fields are:

* __`"telemetryLevel"`__:
    * `"disabled"`: No telemetry sent at all. If you choose this, you don't need to specify anything else
    * `"basic"`: Stores results for completed tests without log
    * `"full"`: Stores results and log for all tests, even if they are aborted or if they fail
    * Default: `"disabled"`
* __`"server"`__: URL to the server where the LibreSpeed telemetry is installed (the frontend server). If it only supports HTTP or HTTPS, specify it; if it supports both, simply use // followed by the address
* __`"path"`__: Path on your server where telemetry can be stored (typically `results/telemetry.php`)
* __`"shareURL"`__: Path on your server where the results sharing links point to (typically `results/?id=%s` or an empty string if you don't want to enable this feature). %s will be replaced by the test ID. Omit this if you don't want to use results sharing

#### Privacy policy
Telemetry contains personal information (according to GDPR defintion), therefore it is important to treat this data respectfully of national and international laws, especially if you plan to offer the service in the European Union.

A template for a privacy policy is included in `privacy_en.html`. You MUST read it, change it if necessary, and att your email address for data deletion requests. __Failure to comply with GDPR regulations can get you in serious trouble__.

If you plan to support other languages, see the chapter on localization on how to localize the privacy policy.

### Optional: Advanced configuration
The default speedtest configuration is fine for most use cases, but you can customize it if you want.

* Edit `SpeedtestConfig.json`. Inside you will find an empty JSON object. This indicates that the test is uses the default configuration. Delete it.
* Follow this syntax:  
```json
{
    "param1":"value",
    "param2":"other value",
    ...
}
```

Here's a list of all the test parameters. All parameters are optional. Do not change them unless you have a good reason to!

* __`"dl_ckSize"`__: Size in megabytes of the garbage data generated by garbage.php and downloaded by the test.
    * Default: `100`,
    * Recommended: `1`-`400`
    * Important: if you're not using garbage.php, make sure that your replaement file or whatever sends at least ckSize megabytes of data or the download test might fail!
* __`"ul_ckSize"`__: Size in megabytes of the garbage data sent by the upload test.
    * Default: `20`,
    * Recommended: `1`-`100`
* __`"dl_parallelStreams"`__: Number of concurrent streams used by the download test.
    * Default: `3`
    * Recommended: `1`-`6`.
* __`"ul_parallelStreams"`__: Number of concurrent streams used by the upload test.
    * Default: `3`
    * Recommended: `1`-`6`.
* __`"dl_streamDelay"`__: Delay in milliseconds between starts of concurrent streams in the download test
    * Default: `300`
    * Recommended: `0`-`1000`
* __`"ul_streamDelay"`__: Delay in milliseconds between starts of concurrent streams in the upload test
    * Default: `300`
    * Recommended: `0`-`1000`
* __`"time_dl_max"`__: Maximum duration in settings of the download test (if time_auto is set to false, this will be the fixed duration)
    * Default: `15`
    * Recommended: `5`-`30`
* __`"time_ul_max"`__: Maximum duration in settings of the upload test (if time_auto is set to false, this will be the fixed duration)
    * Default: `15`
    * Recommended: `5`-`30`
* __`"time_auto"`__: If set to true, the duration of the upload and download tests will be automatically decided according to the measured speed.
    * Default: `true`
* __`"count_ping"`__: Number of pings to be done during the ping+jitter test
    * Default: `10`
    * Recommended: `3`-`50`
* __`"dl_graceTime"`__: Seconds at the beginning of the download test where data is discarded (allows TCP window adjustment)
    * Default: `1.5`
    * Recommended: >`0`
* __`"ul_graceTime"`__: Seconds at the beginning of the upload test where data is discarded (prevents initial spike due to buffering)
    * Default: `1.5`
    * Recommended: >`0`
* __`"errorHandlingMode"`__: What the test should do in case an error is encountered
    * `"fail"`: Fail the test immediately
    * `"attempt-restart"`: If a stream dies, it tries to restart it. If reopening fails, the test fails
    * `"must-restart"`: If a stream dies, keep trying to restart it indefinitely
    * Default: `"attempt-restart"`
* __`"getIP_isp"`__: If set to true, the test will request ISP information along with the IP address
    * Default: `true`
* __`"getIP_distance"`__: If `getIP_isp` is set to true, this tells whether to calculate approximate distance or not, and the unit
    * `"no"`: Do not calculate distance
    * `"km"`: Calculate distance in kilometers
    * `"mi"`: Calculate distance in miles
    * Default: `"km"`
* __`"overheadCompensationFactor"`__: How much the download and upload values should be multipled by to compensate for transport overhead
    * Default: `1.06`
    * Recommended: `1` to ignore overhead, or `1.06` for a decent estimate
* __`"useMebibits"`__: If set to true, the download and upload speeds will be measured in mebibits instead of megabits
    * Default: `false`
* __`"test_order"`__: The order in which tests are performed. Each character in this string represents a test. Tests can only be run once
    * Default: `"IP_D_U"`
    * `I`: IP address and ISP information
    * `P`: Ping+jitter test
    * `D`: Download test
    * `U`: Upload test
    * `_`: 1 second delay
* __`"dl_connectTimeout"`__, __`"dl_soTimeout"`__: Timeouts in milliseconds for the sockets used in the download test.
    * Default: `5000`, `10000`
    * `-1` means System default
* __`"ul_connectTimeout"`__, __`"ul_soTimeout"`__: Timeouts in milliseconds for the sockets used in the upload test.
    * Default: `5000`, `10000`
    * `-1` means System default
* __`"ping_connectTimeout"`__, __`"ping_soTimeout"`__: Timeouts in milliseconds for the sockets used in the ping+jitter test, the server selector, IP/ISP fetching, and telemetry.
    * Default: `2000`, `5000`
    * `-1` means System default
* __`"dl_recvBuffer"`__, __`"dl_sendBuffer"`__: Sizes of socket buffers used in the download test
    * Default: `-1`
    * `-1` means System default
* __`"ul_recvBuffer"`__, __`"ul_sendBuffer"`__: Sizes of socket buffers used in the upload test
    * Default: `-1` and `16384` respectively
    * `-1` means System default
* __`"ping_recvBuffer"`__, __`"ping_sendBuffer"`__: Sizes of socket buffers used in the ping+jitter test
    * Default: `-1`
    * `-1` means System default

### Branding

#### Logos and background
Expand app > res > drawable. Replace the following files (make sure that they actually go in the drawable folder!):

* __`ic_launcher.png`__: App icon (256x256 recommended)
* __`logo.png`__: Large logo file used in the splash screen (1000px width recommended)
* __`logo_inapp.png`__: Small logo file shown above the test (800-1000px width recommended)
* __`testbackground.png`__: Background image shown under the test (Large but not too large or it won't be loaded to prevent crashing low end devices)

#### App name and link
Expand app > res > values and edit strings.xml.

* Replace the value of `app_name` with the name of your app
* Replace the value of `logo_inapp_link` with a link to your website that users can open by clicking on the logo. Leave empty if you don't want the logo to be clickable.

#### Colors
Expand app > res > values and edit colors.xml.

Here's a list of where each color is used:

* __`splashBackground`__: Displayed on the splash screen, under the logo
* __`appBackground`__: Background color in the rest of the app
* __`textColor`__: Color used by most of the text in the application
* __`loadingColor`__: Color of the spinning progress bar displayed during server selection
* __`gaugesBackground`__: Background color of the gauges
* __`progressBackground`__: Background color of the progress bars below the download and upload indicators (ignored in older versions of Android)
* __`progressColor`__: Color of the progress bars below the download and upload indicators (ignored in older versions of Android)
* __`dlGauge`__: Color of the download gauge
* __`dlText`__: Color of the text indicating the download speed
* __`ulGauge`__: Color of the upload gauge
* __`ulText`__: Color of the text indicating the upload speed
* __`pingText`__: Color of the text indicating the ping time
* __`jitterText`__: Color of the text indicating the jitter time
* __`serverText`__: Color of the text indicating the server name
* __`startButton_background`__: Color of the start button
* __`startButton_test`__: Color of the text in the start button
* __`failButton_background`__: Color of the fail button (the one that says Retry)
* __`failButton_test`__: Color of the text in the fail button (the one that says Retry)
* __`shareButton_background`__: Color of the share button
* __`shareButton_test`__: Color of the text in the share button
* __`restartButton_background`__: Color of the button to start a new test
* __`restartButton_test`__: Color of the text in the button to start a new test
* __`privacyLinks`__: Color of the link to open/close the privacy policy

__Important__: Make sure your text is always legible!

### Optional: localization
The template only contains an English localization. To replace the English text or add other languages, expand app > res > values and double click strings.xml. From here you can change all the strings in the application. To add other languages, use Android Studio's localization editor.

Here's a description of each string:

* __`app_name`__: Name of the app as it appears in the app drawer
* __`logo_inapp_link`__: Link to open if the user clicks on the logo. Leave this empty if you don't want this
* __`privacy_policy`__: URL to the privacy policy for this specific locale. You can have multiple privacy policies for different languages in the assets folder
* __`init_init`__: Displayed while the app is loading
* __`initFail_configError`__: Error that appears if the configuration couldn't be loaded
* __`initFail_retry`__: Text of the Retry button when initialization or server selection fails
* __`init_selecting`__: Displayed while the app is selecting a server
* __`initFail_noServers`__: Displayed if no servers are available
* __`serverSelect_message`__: Displayed above the server selection spinner
* __`start`__: Text of the Start button
* __`test_dl`__: Label above the download gauge
* __`test_ul`__: Label above the upload gauge
* __`test_speedMeasure`__: Label below the download and upload gauges
* __`test_ping`__: Label above the ping time indicator
* __`test_jitter`__: Label above the jitter time indicator
* __`test_timeMeasure`__: Label next to the ping and jitter indicators
* __`test_share`__: Text of the share button
* __`test_restart`__: Text of the new test button
* __`testFail_err`__: Displayed if an error occurs during the test
* __`testFail_retry`__: Text of the Retry button when the test fails
* __`privacy_open`__: Text of the link that opens the privacy policy
* __`privacy_close`__: Text of the link that closes the privacy policy

### The end
Your template is now fully configured for your LibreSpeed server(s). Enjoy!

This template is licensed under the [GNU LGPLv3 License](https://www.gnu.org/licenses/lgpl-3.0.en.html). In short, you are free to use, study, modify, and distribute modified copies of this application, but they must remain under the same GNU LGPLv3 license. This means that if you make any modification to the application, the source code must be made publicly available. Merely changing the configuration of this template as we did in this chapter does NOT count as a modified version, so you are free to distribute it as an APK, but any other change made to the app does count as a modification and you MUST provide the source code.

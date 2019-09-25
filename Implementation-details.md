This chapter is dedicated to the inner workings of the `com.fdossena.speedtest.core` package. You don't need to read this section if you're just customizing the template or making a custom UI, it's only here if you need to make changes to how the speedtest client works.

If you also need to know how the speedtest server works, see [here](https://github.com/librespeed/speedtest/wiki/Implementation-details).

__Remember that both the server and this client are under a GNU LGPLv3 license, so any modification you make to it MUST be publicly available in source form! No exceptions.__

The core is basically an HTTP client implemented using only Sockets, Threads and Java streams, so very good knowledge of these topics is mandatory if you want to make changes here.

This chapter will be divided into the following sections:

* [__`base` package__](https://github.com/librespeed/speedtest-android/wiki/base-package): handles HTTP/HTTPS connection creation and provides functions to interact with an HTTP server
* [__`getIP` package__](https://github.com/librespeed/speedtest-android/wiki/getIP-package): implements IP and ISP info fetching
* [__`download` package__](https://github.com/librespeed/speedtest-android/wiki/download-package): implementation of the streams used for the download test
* [__`upload` package__](https://github.com/librespeed/speedtest-android/wiki/upload-package): implementation of the streams used for the upload test
* [__`ping` package__](https://github.com/librespeed/speedtest-android/wiki/ping-package): implementation of a "ping stream" used for the ping+jitter test and the server selector
* [__`telemetry` package__](https://github.com/librespeed/speedtest-android/wiki/telemetry-package): implements telemetry sender
* [__`serverSelector` package__](https://github.com/librespeed/speedtest-android/wiki/serverSelector-package): implements the automatic server selection process
* [__`log` package__](https://github.com/librespeed/speedtest-android/wiki/log-package): a simple logger used to collect telemetry
* [__`config` package__](https://github.com/librespeed/speedtest-android/wiki/config-package): configuration for the speedtest and the telemetry
* [__`worker` package__](https://github.com/librespeed/speedtest-android/wiki/worker-package): implements the speedtest
* [__`Speedtest` class__](https://github.com/librespeed/speedtest-android/wiki/Speedtest-class): wraps everything up

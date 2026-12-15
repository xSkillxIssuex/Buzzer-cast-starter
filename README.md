# Buzzer

A small Google Cast Web Sender and Custom Web Receiver.

- index.html is a test sender with Application ID 7441D25C.
- receiver.html is the Custom Web Receiver registered in the Google Cast Developer Console.
- The receiver URL is https://xskillxissuex.github.io/Buzzer/receiver.html.

The sender accepts a direct media URL that the Cast device can access. It does not upload or host local video files. The receiving device must be able to fetch the URL and support the file's codec/container.

Google Cast's Web Receiver SDK is loaded from Google's hosted script, as required by the Cast documentation.

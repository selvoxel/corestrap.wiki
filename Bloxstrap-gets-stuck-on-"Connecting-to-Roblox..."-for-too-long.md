This is a known bug with Bloxstrap and is planned to be fixed soon.

It happens because connectivity checks are made with multiple sources, but they're all done synchronously with a 30-second timeout. If you're particularly unlucky and your attempts to connect to a source are timing out for whatever reason, then Bloxstrap will wait 30 seconds before moving onto the next one.
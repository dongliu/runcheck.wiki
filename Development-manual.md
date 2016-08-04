# Log
## Access logger

The access log is via [morgan](https://github.com/expressjs/morgan), and rotated by [file-stream-rotator](https://github.com/holidayextras/file-stream-rotator) based on date. In production mode, the log files are saved in the `logs` directory. 

## Info, warn and error

The other application logs is via [bunyan](https://github.com/trentm/node-bunyan). Require `lib/log.js` to get the log facility. 

## Debug

For debugging, use the [debug](https://github.com/visionmedia/debug) for lines with different subjects and milliseconds diffs.  

# Test

All tests go to the `test` directory. We use [mocha](https://mochajs.org/) to do testing.  

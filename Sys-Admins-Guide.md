# Cold Start (after everything installed)
* Start MongoDB in a Terminal window
  * `mongod --dbpath=Data --port 27017` (my Himins' datafile is under the `Data` directory in my home directory
* Start the Himins sever in a Terminal window
  * `node himins_app.js` (from inside the himins directory)
* Start a telnet client in Terminal window
  * `sudo telnet 127.0.0.1 23` (if you are running locally)
     * Sudo is generally needed for a port below 1024
* Login in with an admin account
  * TBD
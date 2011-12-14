## Installation

gem install attempt

## Usage
require 'attempt'

<pre>
# Make 3 attempts, 30 seconds apart, to ftp something to a remote host.
# Only raise an error if all three attempts fail.

attempt(3, 30){
  Net::FTP.open(host, user, passwd){ ... }
}
</pre>
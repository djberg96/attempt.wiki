## Installation

gem install attempt

## Description

The attempt library is a thin wrapper around begin/rescue/retry.

This is useful for tasks where you would rather ignore a certain number of failures
due to brief network outages, database IO errors while snapshots are running, etc.

## Usage
<pre>
require 'attempt'

# Make 3 attempts, 30 seconds apart, to ftp something to a remote host.
# Only raise an error if all three attempts fail.

attempt(3, 30){
  Net::FTP.open(host, user, passwd){ ... }
}
</pre>
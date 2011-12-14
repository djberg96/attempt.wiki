## Installation

gem install attempt

## Usage
<pre>
# Make 3 attempts, 30 seconds apart, to ftp something to a remote host.
attempt(3, 30){
  Net::FTP.open(host, user, passwd){ ... }
}
</pre>
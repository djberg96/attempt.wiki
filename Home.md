## Installation

```console
gem install attempt
```

## Description

The attempt library is a thin wrapper around begin/rescue/retry.

This is useful for tasks where you would rather ignore a certain number of failures
due to brief network outages, database IO errors while snapshots are running, etc.

## Usage
```ruby
require 'attempt'

# Make 3 attempts, 30 seconds apart, to ftp something to a remote host.
# Only raise an error if all three attempts fail.

# As of version 0.4.0 the attempt library uses kwargs
attempt(tries: 3, interval: 30){
  Net::FTP.open(host, user, passwd){ ... }
}

# You can also use a regular object and method:
a = Attempt.new(tries: 5, increment: 10, timeout: true)
a.attempt{ http.get("http://something.foo.com") }
```

Prior to version 0.4.0, the arguments were purely positional:

```ruby
attempt(3, 30) { ... }
```

## Possible options

* tries     - The number of attempts to make before giving up. The default is 3.
* interval  - The delay in seconds between each attempt. The default is 60.
* log       - An IO handle or Logger instance where warnings/errors are logged to. The default is nil.
* increment - The amount to increment the interval between tries. The default is 0.
* level     - The level of exception to be caught. The default is everything, i.e. Exception.
* warnings  - Boolean value that indicates whether or not errors are treated as warnings
              until the maximum number of attempts has been made. The default is true.
* timeout   - Boolean value to indicate whether or not to automatically wrap your
              proc in a timeout block. The default is false.

And, as of version 0.7.0+

* timeout_strategy - If the timeout option is true, then you may specify the timeout strategy to use. Your options are :auto, :custom,
                     :thread, :process, :fiber, :ruby_timeout. The default is :fiber.
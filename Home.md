## Description

The sys-uptime gem is a Ruby interface for gathering uptime and boot time information.

## Synopsis
```ruby
require 'sys/uptime'
include Sys

p Uptime.uptime
p Uptime.boot_time
```
You can also get information in seconds, minutes, hours or days. It works on Unixy systems and MS Windows.

That's about the sum of it.
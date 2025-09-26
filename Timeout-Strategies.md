The timeout_strategy option allows you to select the type of timeout for your block. Your options are:

* auto - Uses a simple heuristic to find what it thinks is the best option for your code.
* custom - A thread based timeout that's safer than Ruby's stdlib timeout class.
* thread - An alternate thread based timeout.
* process - A process based timeout.
* fiber - A fiber based timeout.
* ruby_timeout - Ruby's timeout from the stdlib.

# Key Decision Factors

### Choose Fiber When:

* High concurrency (100+ operations)
* Short timeouts (< 5 seconds)
* Event-driven/async architecture
* Memory efficiency is critical
* Operations naturally yield control

### Choose Thread When:

* CPU-intensive operations
* Blocking I/O operations
* Medium concurrency (10-100 operations)
* Operations that don't yield

### Choose Process When:

* System calls or external processes
* Operations that might hang indefinitely
* Need complete isolation
* Long-running operations

## Fiber Strategy

The fiber strategy shines in modern, high-concurrency Ruby applications where lightweight timeouts and cooperative scheduling provide significant performance benefits.

#### High-Concurrency Web Applications

```ruby
# Handling thousands of concurrent API requests
class APIGateway
  def fetch_user_data(user_ids)
    user_ids.map do |id|
      attempt(tries: 3, timeout: 2, timeout_strategy: :fiber) do
        # Lightweight timeout for each API call
        HTTParty.get("https://api.service.com/users/#{id}")
      end
    end
  end
end
```

Why fiber is better here:
  - Thousands of concurrent requests
  - Thread overhead would be massive
  - Process forking impossible at this scale

#### Event-Driven/Async Applications

```ruby
# EventMachine or async applications
EventMachine.run do
  attempt(timeout: 5, timeout_strategy: :fiber) do
    # Non-blocking operations that yield control
    EM::HttpRequest.new('http://example.com').get
  end
end

# Fiber-based frameworks like Falcon web server
class WebSocketHandler
  def handle_message(message)
    attempt(timeout: 1, timeout_strategy: :fiber) do
      process_async_message(message)  # Yields control naturally
    end
  end
end
```

#### Database connection pooling

```ruby
class DatabasePool
  def with_connection
    attempt(tries: 3, timeout: 10, timeout_strategy: :fiber) do
      # Multiple quick database operations
      conn = acquire_connection
      yield conn
    ensure
      release_connection(conn)
    end
  end
end
```

Why fiber works well:
 - Database drivers often yield during I/O waits
 - No thread creation overhead per connection
 - Cooperative scheduling works with connection pooling

#### Microservices with Circuit Breakers

```ruby
class ServiceClient
  def call_with_circuit_breaker(service_name)
    attempt(tries: 2, timeout: 3, timeout_strategy: :fiber) do
      # Quick service-to-service calls
      if circuit_open?(service_name)
        raise CircuitBreakerError
      end
      
      http_client.get("/#{service_name}/health")
    end
  rescue Timeout::Error
    open_circuit(service_name)
    raise
  end
end
```

### Real-time Data Processing Pipelines

```ruby
class StreamProcessor
  def process_batch(events)
    events.map do |event|
      attempt(timeout: 0.5, timeout_strategy: :fiber) do
        # Very short timeouts for real-time processing
        transform_event(event)
        validate_event(event)
        enrich_event(event)
      end
    end
  end
end
```

Perfect for fiber because:
 - Sub-second timeouts
 - High throughput requirements
 - Cooperative processing pipeline

#### IoT Device Communication

```ruby
class IoTDeviceManager
  def poll_devices(device_list)
    device_list.each do |device|
      attempt(timeout: 2, timeout_strategy: :fiber) do
        # Lightweight timeouts for device polling
        device.read_sensor_data
      end
    end
  end
end
```

Advantages:
 - Hundreds/thousands of devices
 - Short timeout windows
 - Memory-efficient scaling

# When NOT to Use Fiber Strategy:

## Use Thread Strategy Instead:

```ruby
# CPU-intensive operations
attempt(timeout: 30, timeout_strategy: :thread) do
  heavy_computation_that_blocks_everything
end

# Operations that don't yield control
attempt(timeout: 10, timeout_strategy: :thread) do
  File.read("huge_file.dat")  # Blocks completely
end
```

## Use Process Strategy Instead:

```ruby
# System calls or external processes
attempt(timeout: 60, timeout_strategy: :process) do
  system("rsync large_file.dat remote_server:")
end

# Operations that might hang indefinitely
attempt(timeout: 30, timeout_strategy: :process) do
  Net::HTTP.get(URI("http://unreliable-service.com"))
end
```

Performance Comparison:

```ruby
# Benchmark for 1000 concurrent operations
def benchmark_strategies
  operations = 1000
  
  # Fiber strategy - excellent for high concurrency
  time_fiber = Benchmark.realtime do
    operations.times do
      attempt(timeout: 0.1, timeout_strategy: :fiber) { quick_operation }
    end
  end
  
  # Thread strategy - higher overhead
  time_thread = Benchmark.realtime do
    operations.times do
      attempt(timeout: 0.1, timeout_strategy: :thread) { quick_operation }
    end
  end
  
  puts "Fiber:  #{time_fiber}s"   # ~0.5s
  puts "Thread: #{time_thread}s"  # ~2.1s
end
```
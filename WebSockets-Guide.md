> [!NOTE]
> **This wiki page is no longer maintained. The WebSockets documentation has moved to the official docs site: https://rage-rb.dev/docs/websockets**

<hr />

`Rage::Cable` is an ActionCable-compatible implementation of WebSocket server, allowing real-time communication between the client and the server.

Similar to Action Cable, it routes messages based on "channels" and "streams" using just one underlying WebSocket connection and is fully compatible with [@rails/actioncable](https://www.npmjs.com/package/@rails/actioncable).

See API docs for more information:

- [Channel API](https://rage-rb.pages.dev/Rage/Cable/Channel)
- [Connection API](https://rage-rb.pages.dev/Rage/Cable/Connection)

## Enabling `Rage::Cable`

`Rage::Cable` is always mounted as a separate Rack application, which gives you the freedom to use it either as part of your application or in standalone mode using a separate process.

To enable `Rage::Cable`, update your `config.ru` file to mount the `RageCable` component at the URL of your choice:

```ruby
map "/cable" do
  run Rage::Cable.application
end
```

You can also use middlewares that are specific to the WebSocket clients:

```ruby
map "/cable" do
  use MyWebSocketRateLimiter
  run Rage::Cable.application
end
```

## Connections

The connection setup is similar to Action Cable - inherit from the `Rage::Cable::Connection` class to accept or reject connections:

```ruby
# app/channels/rage_cable/connection.rb

module RageCable
  class Connection < Rage::Cable::Connection
    identified_by :current_user

    def connect
      self.current_user = find_verified_user
    end

    private

    def find_verified_user
      if verified_user = User.find_by(id: cookies.encrypted[:user_id])
        verified_user
      else
        reject_unauthorized_connection
      end
    end
  end
end
```

Inside the connection class, you have access to the `request`, `cookies`, and `session` objects. Also, query parameters can be accessed using the `params` object.

## Channels

A channel represents a specific type of messages coming through the underlying WebSocket connection. `Rage::Cable::Channel` exposes the `transmit` and `broadcast` helpers along with the `before_subscribe`/`after_subscribe` hooks and the `periodically` helper:

```ruby
# app/channels/chat_channel.rb

class ChatChannel < Rage::Cable::Channel
  def subscribed
    stream_from "chat"
    broadcast("chat", { message: "A new member has joined!" })
  end

  def unsubscribed
    broadcast("chat", { message: "A member has left!" })
  end
end
```

## Migrating from ActionCable

To migrate from ActionCable, mount the `Rage::Cable.application` in your `config.ru` file and update parent classes for your connections and channels. [Rage::Cable.broadcast](https://rage-rb.pages.dev/Rage/Cable#broadcast-class_method) can be used to publish messages to streams.

## Redis Adapter

If your `Rage::Cable` application runs on multiple servers, you can use the Redis Adapter to synchronize broadcasts between them. The adapter is based on Redis Streams, which means subscribers do not lose messages during network disruptions. Also, the adapter is only used to synchronize broadcasts between different servers. Therefore, if Redis becomes unavailable due to an outage, subscribers connected to the same server as the broadcaster will still receive broadcasts.

To enable the adapter, create a `config/cable.yml` file with the per-environment configuration:

```yaml
production:
  adapter: redis
  url: <%= ENV["REDIS_URL"] %>
```

All keys except `adapter` and `channel_prefix` will be passed directly to [redis-client](https://github.com/redis-rb/redis-client?tab=readme-ov-file#configuration).

## Available Protocols

`Rage::Cable` supports two distinct protocols:

* [ActionCable JSON](https://rage-rb.pages.dev/Rage/Cable/Protocols/ActioncableV1Json) - this is the default protocol that expects clients to use [@rails/actioncable](https://www.npmjs.com/package/@rails/actioncable) to communicate with the server.
* [Raw JSON](https://rage-rb.pages.dev/Rage/Cable/Protocols/RawWebSocketJson) - this protocol removes the need for the [@rails/actioncable](https://www.npmjs.com/package/@rails/actioncable) dependency, allowing clients to communicate with the server using the native [WebSocket](https://developer.mozilla.org/en-US/docs/Web/API/WebSocket) object.

The protocol can be selected using the [config.cable.protocol](https://rage-rb.pages.dev/Rage/Configuration#label-Cable+Configuration) configuration.

## Benchmarks

The following benchmark shows the ability of both Rage and Rails to handle 10000 concurrent WebSocket connections.

**Client application:**

* Opens 10000 connections.
* Once a connection has been established, it subscribes to the `Chat` channel and starts sending messages at random intervals between 500ms and 2s.
* Additionally, once all connections are established, the client starts sending a `broadcast` message every second.
* The test is running for five minutes.

**Server application**:

* Running two workers on an EC2 `m5.large` instance.
* Once a connection is accepted, the application subscribes it to the `chat_Best Room` stream.
* Once a regular message comes in, the server responds with the current timestamp.
* Once the `broadcast` message comes in, the server broadcasts the current timestamp to the `chat_Best Room` stream.

```ruby
class ChatChannel < Rage::Cable::Channel
  def subscribed
    stream_from "chat_#{params[:room]}"
  end

  def receive(data)
    transmit({ i: (Time.now.to_f * 1000).to_i })
  end

  def broadcast_me
    broadcast("chat_#{params[:room]}", { i: (Time.now.to_f * 1000).to_i })
  end
end
```

### Results

<img width=49% src="https://github.com/user-attachments/assets/133fabf4-4551-4dfe-b08b-2bac06dc4d9f">

<br>
<div style="display: flex">
  <img width=49% src="https://github.com/user-attachments/assets/9372d3b5-c199-427f-8656-2e520685bbdc">
  <img width=49% src="https://github.com/user-attachments/assets/413765ec-516d-438a-b483-250b82a0bcb0">
</div>
<div style="display: flex">
  <img width=49% src="https://github.com/user-attachments/assets/ac0cc388-c6db-4d18-8145-19a4436e5512">
  <img width=49% src="https://github.com/user-attachments/assets/5114146a-c323-44ef-b4e2-6c2104e08015">
</div>

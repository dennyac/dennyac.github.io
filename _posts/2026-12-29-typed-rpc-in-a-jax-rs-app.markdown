---
layout:      post
title:       "Typed RPC in a JAX-RS app, without a gRPC server"
description: "Generate Twirp servers and clients for Dropwizard and other Jakarta REST applications with jaxrs-twirp"
subtitle:    "Introducing jaxrs-twirp"
date:        2026-12-29 00:00:00
author:      "Denny Abraham Cheriyan"
---

Say two of your services talk over JSON. One has a JAX-RS resource, the other a hand-written client, and nothing keeps them in sync.

One fix is to define the API once, in a `.proto` file, and generate both sides from it. The usual way to do that is gRPC, which typically means running a second server next to the one you already have, with its own port, interceptors and auth.

[Twirp](https://github.com/twitchtv/twirp) is a simpler option. It's an RPC protocol from Twitch where every call is an HTTP `POST` with a protobuf or JSON body. That maps neatly onto a JAX-RS resource, so I built [jaxrs-twirp](https://github.com/dennyac/jaxrs-twirp), which generates that resource, and a matching client, from your `.proto` file.

Here's what it looks like in a Dropwizard 5 app.

## Define the service

```proto
syntax = "proto3";

package example.haberdasher;
option java_package = "com.example.haberdasher";
option java_multiple_files = true;

service Haberdasher {
    rpc MakeHat (Size) returns (Hat);
}

message Size { int32 inches = 1; }

message Hat {
    int32  inches     = 1;
    string color      = 2;
    string style_name = 3;
}
```

Add the `dropwizard-twirp` dependency:

```xml
<dependency>
    <groupId>com.dennyac.twirp</groupId>
    <artifactId>dropwizard-twirp</artifactId>
    <version>0.1.0</version>
</dependency>
```

Then add the [protoc plugin to your Maven build](https://github.com/dennyac/jaxrs-twirp/blob/eae5eb2d2adc3292a5b03039a7ece74f374a4f55/jaxrs-twirp-protoc/README.md#maven) and run `mvn compile`. Besides the usual message classes, you get three things:

- `Haberdasher`, a plain Java interface
- `HaberdasherResource`, a JAX-RS resource that wraps an implementation of it
- `HaberdasherClient`, a client that implements the same interface

## Implement it

Your code implements the interface. There are no JAX-RS annotations or HTTP types in it:

```java
public class HaberdasherImpl implements Haberdasher {
    @Override
    public Hat makeHat(Size request) throws TwirpException {
        if (request.getInches() <= 0) {
            throw TwirpException.invalidArgument("inches", "must be positive");
        }
        return Hat.newBuilder()
                .setInches(request.getInches())
                .setColor("red")
                .setStyleName("fedora")
                .build();
    }
}
```

## Register it

Add the bundle, then register the generated resource like any other:

```java
public class HatApplication extends Application<Configuration> {
    public static void main(String[] args) throws Exception {
        new HatApplication().run(args);
    }

    @Override
    public void initialize(Bootstrap<Configuration> bootstrap) {
        bootstrap.addBundle(new TwirpBundle<>());
    }

    @Override
    public void run(Configuration configuration, Environment environment) {
        environment.jersey().register(new HaberdasherResource(new HaberdasherImpl()));
    }
}
```

It runs on the same port and in the same Jersey environment as your REST endpoints.

## Call it

Start the app with Dropwizard's `server` argument:

```bash
mvn compile exec:java \
  -Dexec.mainClass=com.example.haberdasher.HatApplication \
  -Dexec.args=server
```

Then call it with `curl`:

```bash
curl -H 'Content-Type: application/json' \
  -d '{"inches": 12}' \
  http://localhost:8080/twirp/example.haberdasher.Haberdasher/MakeHat
```

```json
{"inches":12,"color":"red","style_name":"fedora"}
```

Ask for a hat of `-1` inches and you get an HTTP 400 with a structured error:

```json
{"code":"invalid_argument","msg":"inches: must be positive","meta":{"argument":"inches"}}
```

From Java, the generated client sends protobuf by default:

```java
try (Client http = ClientBuilder.newClient()) {
    Haberdasher hats = new HaberdasherClient(http.target("http://localhost:8080"));
    Hat hat = hats.makeHat(Size.newBuilder().setInches(12).build());
}
```

The client and the server share the `Haberdasher` interface, so in a test you can swap the remote service for a local implementation. Errors come back as the same `TwirpException` the server threw.

## When not to use it

- **You need streaming.** Twirp is request/response only. Use gRPC.
- **You only need a server.** [Flit](https://github.com/github/flit) generates Twirp servers for JAX-RS, Jakarta EE, Spring and Undertow. It doesn't generate clients, and it's published to GitHub Packages, which needs a token.
- **You need a stable API today.** This is a 0.x release, so things may change between minor versions.
- **You use protobuf editions.** Those aren't supported yet.

It needs Java 17+ and Jakarta REST 3.1.

## Try it

The repo has a [runnable Dropwizard example](https://github.com/dennyac/jaxrs-twirp/tree/main/dropwizard-twirp-example) that also covers bearer-token auth, binary protobuf, and enums and maps in JSON. Not using Dropwizard? The [quickstart](https://github.com/dennyac/jaxrs-twirp#quickstart) shows a standard Jakarta REST application.

If you try it, I'd love to hear what works and what doesn't. [Issues](https://github.com/dennyac/jaxrs-twirp/issues) are open.

---
layout:      post
title:       "Open Source Contributions"
description: "Open Source Contributions"
subtitle:    "List of open source contributions to date"
date:        2019-05-30 12:00:00
author:      "Denny Abraham Cheriyan"
header-img:  "img/post-bg-01.jpg"
comments:    true
---

During my daily work, whenever I notice bugs, lack of documentation or features that could be useful in open source software I use, I make an attempt to contribute back during my free time. Maintainers generally welcome contributions, guide you and give good feedback during the process. I get pretty excited when an open source contribution gets accepted. Just compiling a list of contributions I've made so far.

Somewhere along the way, my workflow picked up a co-pilot (sometimes literally). So the list is now split in two: the stuff I typed with my actual fingers, and the stuff where I steered and an AI did a lot of the typing.

## Artisanal, Small-Batch, Hand-Typed Code
#### Free-range, locally sourced keystrokes. No language models were consulted.

### [Dropwizard](https://www.dropwizard.io)
#### A damn simple library for building production-ready RESTful web services.
- [Add support for Logback's FixedWindowRollingPolicy](https://github.com/dropwizard/dropwizard/pull/1218)
- [Add FileAppenderFactory validations and tests](https://github.com/dropwizard/dropwizard/pull/1247)
- [Add logging configuration options to documentation](https://github.com/dropwizard/dropwizard/pull/1858)
- [Include logging options in config](https://github.com/dropwizard/dropwizard/pull/1861)
- [Use instrumented thread factory](https://github.com/dropwizard/dropwizard/pull/2649)
- [Add documentation for metrics annotations](https://github.com/dropwizard/dropwizard/pull/2675)
- [Reuse DefaultThreadFactory](https://github.com/dropwizard/dropwizard/pull/3285)
- [Add configurable response code meters](https://github.com/dropwizard/dropwizard/pull/6692)
- [Use Jetty 12 VirtualThreadPool](https://github.com/dropwizard/dropwizard/pull/10042)

### [Metrics](https://metrics.dropwizard.io)
#### Capturing JVM- and application-level metrics. So you know what's going on.
- [Add ResponseMetered annotation for Jersey Resource](https://github.com/dropwizard/metrics/pull/1186)
- [Add doc and examples for jersey annotations](https://github.com/dropwizard/metrics/pull/1406)
- [Add idle time for Callable in InstrumentedExecutorService](https://github.com/dropwizard/metrics/pull/1407)
- [Add response code meters for ResponseMetered annotation](https://github.com/dropwizard/metrics/pull/3043)
- [Add parameter ResponseMeteredLevel to the ResponseMetered annotation (jersey3)](https://github.com/dropwizard/metrics/pull/3115)
- [Add ResponseMeteredLevel parameter to ResponseMetered annotation (jersey31)](https://github.com/dropwizard/metrics/pull/3116)
- [Add response code meters for jetty9](https://github.com/dropwizard/metrics/pull/3133)

### [Dropwizard Redis](https://github.com/dropwizard/dropwizard-redis)
#### Redis bundle for Dropwizard, built on Lettuce.
- [Pass name to InstrumentedThreadFactory](https://github.com/dropwizard/dropwizard-redis/pull/97)
- [Add DropwizardCommandLatencyRecorder](https://github.com/dropwizard/dropwizard-redis/pull/99)

### [Dropwizard Zipkin](https://github.com/smoketurner/dropwizard-zipkin)
#### Zipkin distributed tracing for Dropwizard.
- [Fix zipkin client example](https://github.com/smoketurner/dropwizard-zipkin/pull/124)

### [Brave](https://github.com/openzipkin/brave)
#### Java distributed tracing implementation compatible with Zipkin.
- [Add jersey server jakarta module](https://github.com/openzipkin/brave/pull/1458)

### [Jetty](https://jetty.org)
#### Lightweight, highly scalable Java web server and servlet engine.
- [Refactor CrossOriginFilter with small perf improvements](https://github.com/jetty/jetty.project/pull/4672)

### [WireMock](https://wiremock.org)
#### A tool for mocking HTTP services.
- [Fix asm dependency convergence errors](https://github.com/wiremock/wiremock/pull/1227)

### [Reactor Core](https://projectreactor.io)
#### Non-blocking reactive foundation for the JVM.
- [Fix Scheduler Javadoc](https://github.com/reactor/reactor-core/pull/2190)

### [Azure SDK for Java](https://github.com/Azure/azure-sdk-for-java)
#### The official Azure SDK for Java.
- [Add documentation for EventHubs](https://github.com/Azure/azure-sdk-for-java/pull/28673)
- [Wrap synchronous http call with timeout in RequestRetryPolicy](https://github.com/Azure/azure-sdk-for-java/pull/38724)

### [Java-faker](http://dius.github.io/java-faker)
#### Brings the popular ruby faker gem to Java
- [Upgrade to trusty and remove oraclejdk7](https://github.com/DiUS/java-faker/pull/308)
- [Port over dogs from stympy/faker](https://github.com/DiUS/java-faker/pull/310)

### [Fastimage](http://github.com/sdsykes/fastimage)
#### FastImage finds the size or type of an image given its uri by fetching as little as needed
- [Handle protocol relative urls](https://github.com/sdsykes/fastimage/pull/78)

## Pair Programming with AI
#### A very fast intern who never sleeps. I bring the bug and the opinions, the robot brings the semicolons, and we both sign the commit.

### [GitHub Copilot Chat for VS Code](https://github.com/microsoft/vscode-copilot-chat)
#### Using an AI to improve an AI coding tool. It's turtles all the way down.
- [Add vscodeRequestId to panel_request event](https://github.com/microsoft/vscode-copilot-chat/pull/4007)
- [Add resolved model for events](https://github.com/microsoft/vscode-copilot-chat/pull/4210)

### [Linguist](https://github.com/github-linguist/linguist)
#### Language detection and syntax highlighting for GitHub.
- [Add typescriptreact alias](https://github.com/github-linguist/linguist/pull/7762)

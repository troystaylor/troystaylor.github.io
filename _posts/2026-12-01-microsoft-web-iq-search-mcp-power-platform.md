---
layout: post
title: "Microsoft Web IQ search actions and MCP in Power Platform"
date: 2026-12-01 16:00:00 -0500
categories: [Power Platform, Custom Connectors, MCP]
tags: [Microsoft Web IQ, Power Automate, Power Apps, Copilot Studio, MCP, Custom Connectors]
description: "A dual-purpose custom MCP connector brings typed Microsoft Web IQ search and browse actions to Power Automate and Power Apps, with a hosted MCP endpoint for Copilot Studio."
---

Microsoft Web IQ can search web pages, news, images, videos, and places, and retrieve content from a specific page. The [Microsoft Web IQ custom MCP connector](https://github.com/troystaylor/SharingIsCaring/tree/main/Microsoft%20Web%20IQ) exposes those capabilities as typed actions in Power Automate and Power Apps. It also forwards MCP requests to Microsoft's hosted Web IQ MCP server for Copilot Studio.

That gives each surface a shape that fits. A flow can use named actions with defined inputs. Copilot Studio can discover and call the MCP tools exposed for the Web IQ AppID.

## Two ways to call Web IQ

The connector has seven REST actions: **Get cited evidence**, **Search the web**, **Search news**, **Search images**, **Search videos**, **Search places**, and **Browse a page**. Their request and response schemas describe the fields Power Platform can show in the designer.

For example, a flow can search the web with a regular action body:

```json
{
  "query": "latest developments in retrieval augmented generation",
  "maxResults": 10,
  "contentFormat": "passage",
  "maxLength": 3000
}
```

The action returns a `webResults` array. Use each result's title, URL, and content in later steps. Results can be empty, and some fields may be absent when Web IQ has no value for them.

The **Invoke Microsoft Web IQ MCP** operation sends MCP requests to the hosted endpoint. Microsoft's server currently documents these tools: `web`, `news`, `images`, `videos`, `places`, and `browse`. The available set depends on the services enabled for your AppID. The REST **Get cited evidence** action uses Web IQ's Auto API; Auto is not a documented MCP tool.

## Before you deploy

You need:

- A paid Azure subscription and a deployed Web IQ resource. Azure credits can't be used for Web IQ.
- A Web IQ AppID connected to that resource, with the services you plan to call enabled.
- An API key created in [Web IQ Profile Management](https://webiq.microsoft.ai/profiles).
- A Power Platform environment where you can create custom connectors and connections.
- [Power Platform CLI](https://learn.microsoft.com/power-platform/developer/cli/introduction).

Web IQ also supports Microsoft Entra ID authentication, but this connector is configured for an API key. It sends the key in the `x-apikey` header and targets the global `api.microsoft.ai` host. It doesn't configure Entra authentication or the separate China endpoint.

## Create the connector

Sign in to Power Platform and select the target environment:

```powershell
pac auth create
pac env select --environment <YOUR_ENVIRONMENT_ID_OR_URL>
```

From the `Microsoft Web IQ` project folder, create the connector:

```powershell
pac connector create `
  --api-definition-file apiDefinition.swagger.json `
  --api-properties-file apiProperties.json
```

Create a connection in Power Automate, Power Apps, or Copilot Studio, and enter the Web IQ API key. Treat the key as a credential: it grants access to the associated Web IQ account. Keep it out of source control and client-side code.

In Copilot Studio, add the connector's **Invoke Microsoft Web IQ MCP** operation as a tool and select the connection. The MCP server advertises the tools enabled for that AppID.

## Use scopes deliberately

Web IQ scopes can restrict web and news retrieval. The REST **Get cited evidence**, **Search the web**, and **Search news** actions accept a `scopeName` and `failOnMissingScope`; the MCP `web` and `news` tools accept those same parameters on each call.

An Auto request's scope applies only to web and news results. Other answer types can contain results outside the scope, even when `scopeApplied` is `true`. If the request must return only scoped web and news results, set `responseFilter` to `web` and `news` as well. Keep `failOnMissingScope` enabled unless unscoped results are acceptable.

A scope is a per-request setting. For MCP, the agent must pass it on the tool call; connecting the server doesn't apply one automatically. Describe the available scope names in the agent instructions, but enforce required scope behavior in the call itself rather than relying on instructions alone.

## Handle browse responses

Browse can return HTTP `202` while a live crawl is pending. The response includes a `retryAfter` timestamp. Wait until that time, then retry the same request. Make sure the flow handles the pending response explicitly; treating every non-`200` response as a completed failure will stop before the crawl finishes.

## Verify the connection

After creating the connection, test a REST action with a small query, then check MCP tool discovery and a tool call in Copilot Studio. Confirm that the AppID has access to each service you expect to see. A `401` points to the key or connection; a `403` or missing tool can mean the AppID isn't enabled for that service.

The project README notes that authenticated calls and Copilot Studio MCP discovery have not yet been verified for this connector. Treat those checks as deployment gates before using it in a production flow or agent. The project is a useful starting point for the dual-mode design, but its API definition alone doesn't prove the end-to-end connection works in your environment.

Web IQ usage is billed separately. Review [Web IQ pricing](https://learn.microsoft.com/en-us/web-iq/resources/pricing) before building a workload around repeated searches.

## Resources

- [Microsoft Web IQ connector source](https://github.com/troystaylor/SharingIsCaring/tree/main/Microsoft%20Web%20IQ)
- [Web IQ MCP integration](https://learn.microsoft.com/en-us/web-iq/integrations/mcp)
- [Web IQ authentication](https://learn.microsoft.com/en-us/web-iq/get-started/authentication)
- [Web IQ Auto API reference](https://learn.microsoft.com/en-us/web-iq/reference/auto)
- [Filter results with scopes](https://learn.microsoft.com/en-us/web-iq/guides/create-scopes)
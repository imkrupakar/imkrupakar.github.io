---
title: "Application Gateway for Containers on AKS: How It Works and Why It Replaces AGIC"
date: 2026-12-21 22:37:00 +0530
categories: [Platform Engineering, Kubernetes]
tags: [azure, aks, kubernetes, gateway-api, application-gateway-for-containers, networking]
description: How Application Gateway for Containers works on AKS, why it replaces AGIC, what each Azure and Kubernetes resource does, and how configuration and client requests flow.
mermaid: true
media_subpath: /assets/img/posts/agc-part-1
---

## Introduction

**Azure Application Gateway for Containers (AGC)** is a managed Layer 7 load balancer that routes client HTTP(S) requests to applications on Azure Kubernetes Service (AKS). In Kubernetes terms, it handles *ingress*: getting requests from users and systems outside the cluster to the right pods. Layer 7 means it reads HTTP details such as the hostname and path to choose a backend. Azure runs the proxies, and teams define the routing rules in Kubernetes. [Microsoft Community Hub · Application Gateway for Containers explained](https://techcommunity.microsoft.com/blog/appsonazureblog/rethinking-ingress-on-azure-application-gateway-for-containers-explained/4492277)

This article explains how AGC works: what it replaces, which Azure and Kubernetes resources make it up, and how configuration and requests reach your pods. As a running example, take an online store with two applications on AKS, one for the product catalog and one for orders. Customers use one website, with `/catalog` going to the catalog and `/orders` going to the orders application.

## Why not AGIC?

Before AGC, the Azure-native option was the **Application Gateway Ingress Controller (AGIC)**. AGIC watches Kubernetes and writes listeners, routing rules and backend pools into a classic Azure Application Gateway through Azure Resource Manager (ARM). Microsoft now describes AGC as AGIC's successor. Two drawbacks of AGIC stand out:

- **Every pod change becomes a gateway update.** Backend pools hold pod IPs, so when pods are added, removed or replaced, AGIC issues a `PUT` to the Application Gateway. Microsoft's own guidance warns that these updates can repeatedly disconnect WebSocket sessions during routine cluster operations, such as rollouts and scaling.
- **The controller owns the gateway.** Once AGIC is linked to an Application Gateway, it controls nearly all of its configuration. Changes made in the portal or with Terraform are eventually overwritten, so platform and application settings end up competing for the same resource.

AGC works differently. Azure resources still go through ARM, but routes and pod endpoints go to a separate AGC configuration API, and Azure runs the proxies itself. AGC also supports the Gateway API as well as Ingress. [Azure Well-Architected · Application Gateway](https://learn.microsoft.com/en-us/azure/well-architected/service-guides/azure-application-gateway#operational-excellence) · [Application Gateway FAQ](https://learn.microsoft.com/en-us/azure/application-gateway/application-gateway-faq#can-i-configure-application-gateway-directly-instead-of-using-ingress-controller) · [Migrate from AGIC](https://learn.microsoft.com/en-us/azure/application-gateway/for-containers/migrate-from-agic-to-application-gateway-for-containers)

## How AGC is built

Three Azure resources make up an AGC deployment.

**The AGC resource** is the top-level resource in Azure. The association, frontends and security policy are created under it. Behind it, Azure runs the proxies that carry your traffic. They run outside your AKS nodes, and you don't deploy, patch or size them. Azure scales them with traffic and spreads them across availability zones.

**The association** is how the proxies reach your pods. It links AGC to a subnet that you delegate to it (`Microsoft.ServiceNetworking/trafficControllers`). Creating the association provisions the data plane and connects it to that subnet. Azure still runs the proxies, but their traffic to your pods comes from addresses in your subnet. A few things follow from that:

- Pods see requests coming from the association subnet, not from the client. The client's address is in the `X-Forwarded-For` header, and network policies need to allow the subnet's range.
- Each AGC needs at least 256 addresses, so plan a `/24`. Several AGC resources can share one subnet sized in multiples of that. Don't reuse a classic Application Gateway subnet.
- Each AGC has one association, in the same region as the AGC resource.

**The frontend** is where clients connect. Azure gives it a name such as `<frontend>.fzXX.alb.azure.com`, and you point your own domain at it with a CNAME record. It's an address, not a separate box in the path: requests sent to it are handled by the proxies, which apply the routing rules. An AGC resource can have up to five frontends. In managed mode you don't create frontends in Azure at all: creating a Kubernetes `Gateway` creates one, as the next section shows.

AGC has two more parts. An optional **security policy** links an Azure WAF policy to AGC. The **ALB Controller** runs in your cluster as two pods: `alb-controller` turns Kubernetes resources into AGC configuration, and `alb-controller-bootstrap` manages the custom resource definitions (CRDs). The controller authenticates with a user-assigned managed identity that holds the *AppGw for Containers Configuration Manager* role. On AKS you can install it as a managed add-on, which also creates that identity. [AGC overview](https://learn.microsoft.com/en-us/azure/application-gateway/for-containers/overview) · [AGC components](https://learn.microsoft.com/en-us/azure/application-gateway/for-containers/application-gateway-for-containers-components) · [Known limits](https://learn.microsoft.com/en-us/azure/application-gateway/for-containers/migrate-to-application-gateway-for-containers)

## Two ways to deploy: managed or bring your own

You decide up front who creates those Azure resources.

| | Managed by ALB Controller | Bring your own (BYO) |
| --- | --- | --- |
| **AGC resource and association** | Created when you apply an `ApplicationLoadBalancer` resource in Kubernetes. Deleted with it. | Created by you with Terraform, Bicep, the CLI or the portal. |
| **Frontend** | Created for each `Gateway` that references the `ApplicationLoadBalancer`. Deleted with the `Gateway`. | Created by you in Azure first. The `Gateway` references it by name. Deleting the `Gateway` leaves the frontend in place. |
| **Fits when** | The cluster team owns ingress end to end. | A platform team manages Azure infrastructure as code and wants it to outlive the cluster. |

In managed mode, the two Kubernetes resources look like this. The first creates the AGC resource and its association. The second creates a frontend.

```yaml
apiVersion: alb.networking.azure.io/v1
kind: ApplicationLoadBalancer
metadata:
  name: my-alb
  namespace: alb-infra
spec:
  associations:
    - /subscriptions/<sub-id>/resourceGroups/<rg>/providers/Microsoft.Network/virtualNetworks/<vnet>/subnets/<agc-subnet>
---
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: my-gateway
  namespace: gateway-infra
  annotations:
    alb.networking.azure.io/alb-namespace: alb-infra
    alb.networking.azure.io/alb-name: my-alb
spec:
  gatewayClassName: azure-alb-external
  listeners:
    - name: http
      port: 80
      protocol: HTTP
```

In BYO mode, the `Gateway` instead carries an `alb.networking.azure.io/alb-id` annotation with the AGC resource ID, and names the existing frontend under `spec.addresses`. [Deployment strategies](https://learn.microsoft.com/en-us/azure/application-gateway/for-containers/overview#deployment-strategies) · [Managed quickstart](https://learn.microsoft.com/en-us/azure/application-gateway/for-containers/quickstart-create-application-gateway-for-containers-managed-by-alb-controller) · [BYO quickstart](https://learn.microsoft.com/en-us/azure/application-gateway/for-containers/quickstart-create-application-gateway-for-containers-byo-deployment)

## Kubernetes resources

Day to day, teams configure AGC through Kubernetes objects. Some come from the Gateway API standard, and the rest are AGC's own CRDs in the `alb.networking.azure.io/v1` API group. These are the ones you'll use most:

| Resource | Source | What it does |
| --- | --- | --- |
| `ApplicationLoadBalancer` | AGC | Managed mode only. Creates the AGC resource and its association to your subnet. |
| `GatewayClass` | Gateway API | `azure-alb-external` for a public frontend, or `azure-alb-internal` for a private one (preview). Tells Kubernetes that the ALB Controller implements these Gateways. |
| `Gateway` | Gateway API | Defines listeners (port, protocol, hostname, TLS certificate). Maps to one frontend. |
| `HTTPRoute` | Gateway API | Matches requests by host, path, header, query or method and sends them to Services. Supports traffic splitting, rewrites and redirects. |
| `HealthCheckPolicy` | AGC | Overrides the default health probe: path, port, interval, thresholds and expected status codes. |
| `WebApplicationFirewallPolicy` | AGC | Applies an Azure WAF policy to a Gateway, listener or route. |

AGC has more policies for TLS, timeouts, session affinity and load balancing, all listed in the API specification. Policies attach to a Gateway, route or Service through a `targetRef`, which keeps the platform team's settings, such as TLS and WAF, separate from the routes that application teams write. [API specification](https://learn.microsoft.com/en-us/azure/application-gateway/for-containers/api-specification-kubernetes) · [Gateway API support](https://learn.microsoft.com/en-us/azure/application-gateway/for-containers/overview#gateway-api-support)

## Plane breakdown

| Plane | What it does | Who manages it | In AGC |
| --- | --- | --- | --- |
| **Management plane** | Creates, updates and deletes Azure resources such as the gateway, frontends, associations and security policies. | Azure Resource Manager handles the operations. You or the ALB Controller initiates them. | Terraform, Bicep or CLI calls ARM directly. In managed mode, the controller calls ARM in response to Kubernetes resources. |
| **Control plane** | Turns Kubernetes rules and backend changes into proxy configuration. | The ALB Controller runs in your AKS cluster. Microsoft operates the Azure-side control plane. | The controller watches resources such as `HTTPRoute`, `Ingress` and `EndpointSlice`. The AGC configuration API accepts the updates and Azure applies them to the proxies. |
| **Data plane** | Handles live requests, terminates TLS, enforces configured WAF rules and forwards requests to healthy pods. | Microsoft operates and scales the proxy fleet outside AKS. | The proxies receive traffic at the frontend and reach pods through the association subnet. |

The ALB Controller is not in the request path. If it or the Azure control plane is briefly unavailable, the proxies keep serving traffic with the last configuration they received. [Reliability](https://learn.microsoft.com/en-us/azure/reliability/reliability-application-gateway-containers)

## Communication flow

Two separate paths connect the cluster and Azure. Configuration flows from the cluster into Azure, and customer requests flow from Azure into the cluster.

![Architecture of AGC on AKS. Request path: a client sends HTTPS to the frontend FQDN, the managed proxies in the delegated subnet receive it and forward to application pods by pod IP. Configuration path: the ALB Controller watches the Kubernetes API server, creates the AGC resource and frontends through Azure Resource Manager, and sends routes and pod IPs to the AGC configuration API, which distributes them to the proxies. In bring-your-own mode, Terraform or the CLI creates AGC through Resource Manager instead.](agc-architecture-light.svg){: .light w="861" h="770" }
![Architecture of AGC on AKS. Request path: a client sends HTTPS to the frontend FQDN, the managed proxies in the delegated subnet receive it and forward to application pods by pod IP. Configuration path: the ALB Controller watches the Kubernetes API server, creates the AGC resource and frontends through Azure Resource Manager, and sends routes and pod IPs to the AGC configuration API, which distributes them to the proxies. In bring-your-own mode, Terraform or the CLI creates AGC through Resource Manager instead.](agc-architecture-dark.svg){: .dark w="861" h="770" }
_The full picture: requests in green, configuration in grey. The sections below follow each path step by step. [Open the interactive version]({{ '/assets/diagrams/agc-architecture.html' | relative_url }}){: target="_blank" rel="noopener" } to click any component for an explanation._

### Configuration path

```mermaid
flowchart TB
    subgraph AKS["AKS cluster"]
        K["Kubernetes API server<br/>ApplicationLoadBalancer<br/>Gateway, HTTPRoute<br/>EndpointSlice"] -->|"watch"| C["ALB Controller"]
    end

    subgraph AZ["Azure-managed control plane"]
        ARM["Azure Resource Manager<br/>management.azure.com"]
        CFG["AGC configuration API<br/>unique-id.alb.azure.com"]
    end

    subgraph SUB["Your delegated subnet"]
        P1["Managed proxy"]
        P2["Managed proxy"]
    end

    C -->|"1. create AGC,<br/>association, frontends"| ARM
    C -->|"2. listeners, routes,<br/>pod IPs"| CFG
    CFG -->|"3. distribute config"| P1
    CFG -->|"3. distribute config"| P2

    classDef azure fill:#0078d4,stroke:#0078d4,color:#fff
    classDef k8s fill:#326ce5,stroke:#326ce5,color:#fff
    classDef proxy fill:#16834b,stroke:#16834b,color:#fff
    class ARM,CFG azure
    class C k8s
    class P1,P2 proxy
```

1. The ALB Controller calls ARM to create the Azure resources. In managed mode it does this when you apply an `ApplicationLoadBalancer` or a `Gateway`. In BYO mode, Terraform or another tool does it instead.
2. As routes and pods change, the controller sends listeners, routes and pod IPs to the AGC configuration API.
3. Azure distributes that configuration to every proxy. The two proxies stand in for a fleet that Azure scales.

### Request path

```mermaid
flowchart LR
    B(["Browser"]) ==>|"HTTPS to the<br/>frontend FQDN"| P["Managed proxy<br/>in your subnet"]
    P ==>|"pod IP"| Pods["orders pod"]

    classDef proxy fill:#16834b,stroke:#16834b,color:#fff
    class P proxy
```

A customer opening `https://shop.example.com/orders/123` reaches the frontend through the CNAME record. A proxy terminates TLS, matches `/orders` and forwards the request directly to a healthy orders pod. The Service is used only to discover pods, so there's no extra hop through kube-proxy. The response returns through the proxy to the browser. Neither the ALB Controller nor ARM is involved.

With **Azure CNI Overlay**, pods use a separate address range that the VNet can't normally reach. Azure extends the overlay routing domain to the AGC subnet, so the proxies can reach those pod addresses directly. [Container networking](https://learn.microsoft.com/en-us/azure/application-gateway/for-containers/container-networking)

## Endpoints

| Endpoint | Caller | Purpose |
| --- | --- | --- |
| `management.azure.com:443` | Provisioning tools or ALB Controller | Manages Azure resources through ARM. |
| `<unique-id>.alb.azure.com:443` | ALB Controller | Sends the desired routing and backend configuration to AGC. |
| `<frontend>.fzXX.alb.azure.com:443` | Application clients | Reaches the public frontend over HTTPS, often through a custom domain such as `shop.example.com`. |

If your cluster's outbound traffic is restricted, allow the first two. To find the configuration hostname for your gateway, open **Properties → Configuration endpoints** on the AGC resource in Azure. [Controller connectivity](https://learn.microsoft.com/en-us/azure/application-gateway/for-containers/application-gateway-for-containers-components#connectivity) · [Endpoint discovery](https://github.com/Azure/AKS/issues/5459)

## What happens when pods scale up

Suppose the orders Deployment scales from two pods to three.

1. Kubernetes updates the orders Service's `EndpointSlice` as the new pod comes up.
2. The ALB Controller detects the change and sends the updated backend configuration to `<unique-id>.alb.azure.com:443`. There's no Application Gateway resource to rewrite, as there is with AGIC.
3. The AGC control plane applies that configuration to the managed proxies.
4. After the new pod passes the gateway's health checks, it becomes eligible to receive requests. [Direct pod routing and endpoint discovery](https://techcommunity.microsoft.com/blog/appsonazureblog/after-ingress-nginx-migrating-to-application-gateway-for-containers/4503110) · [Backend health probes](https://learn.microsoft.com/en-us/azure/application-gateway/for-containers/custom-health-probe)

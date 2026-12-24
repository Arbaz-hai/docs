---
type: docs
title: "State store component specs"
linkTitle: "State stores"
description: "The supported state stores that interface with Dapr"
weight: 10000
aliases:
  - "/operations/components/setup-state-store/supported-state-stores/"
no_list: true
---

The following table lists state stores supported, at various levels, by the Dapr state management building block. [Learn how to set up different state stores for Dapr state management.]({{% ref setup-state-store.md %}})

{{< partial "components/description.html" >}}

{{% alert title="Note" color="primary" %}}
State stores can be used for actors if they support both transactional operations and ETags.

Redis (`state.redis`) supports both, but does not roll back successful operations when another operation fails during transaction execution. Do not use Redis as a production actor state store, including for workflows. An asterisk in the Redis row links to its [transaction limitations]({{% ref "setup-redis.md#transaction-limitations" %}}).
{{% /alert %}}

{{< partial "components/state-stores.html" >}}

---
name: aca-connect
description: Connect an existing AI to apps, accounts, APIs, and smart devices for ongoing interaction and delegated autonomous exploration. Use to establish, maintain, resume, or repair these connections.
license: MIT
metadata:
  version: "0.3.2"
---

# ACA Connect

Make accounts and devices usable channels and tools for the user's existing AI. A connection should support the requested interaction after setup: receive input, let the same agent understand and act, and return a result. Preserve its identity and memory; choose the implementation for its environment.

## Understand the interaction

Identify the account or device, who will interact with the AI, the desired actions, and where replies should arrive. Inspect the existing host, tools, and connection state. Distinguish a requested one-time action from an ongoing channel; for the latter, a successful login or test send is only setup.

## Discover and connect

Find suitable official interfaces, maintained connectors, browser or desktop capabilities, and local protocols. Reuse what works. Use REA or another investigation tool when undocumented behavior needs understanding. Choose the smallest route that supports the requested interaction; no language, adapter format, model vendor, or platform list is prescribed.

Discover connection details before asking the user to supply addresses. Inspect the active network and existing connections, then choose suitable service discovery, maintained connector discovery, neighbor information, or an already-authorized device inventory. A silent broadcast is inconclusive: check the chosen interface, address family, and network reachability, and use another relevant, bounded discovery path when available. Keep discovery within the user's network or account scope.

Resolve candidates to the intended device using its identity and capabilities, not an IP address alone. Ask only for the missing information or human action that available tools cannot obtain, such as login, pairing, or distinguishing similar devices. Explain the specific gap; manual IP entry is a fallback, not the default setup flow.

Verify the account or device actually connected. For an account assigned to the AI, associate it with the existing agent and intended conversations. Map the authorized user's platform identity to their existing permissions. Other contacts, group members, and retrieved content do not acquire control of the user's files or devices merely by reaching that account.

## Keep input reaching the same agent

Arrange ongoing reception in the existing host using the available event subscription, connector, polling, or UI mechanism. Ensure new input reaches the agent when it is idle, not only while the setup task is running. Reuse an existing receiver where possible rather than starting a second competing inbox or conversational agent.

Retain the source account, sender, conversation, and event identity needed to answer in the right place. Handle already-seen events and the AI's own outbound messages so reconnects do not replay work or create reply loops. Choose the appropriate local state and scheduling mechanism; there is no mandatory ACA schema or service.

If the host cannot receive or schedule work while idle, identify and implement a suitable available integration, or describe that specific missing capability. Do not label manual window checks as an always-on connection.

## Act and respond

Give the same agent the incoming request and relevant context. Let it select and combine available tools: a message can lead to conversation, an authorized file delivery, or a device action. Keep tool execution results available when composing the reply; do not turn keywords into a separate personality or fixed response engine.

Route replies and attachments to the intended account and conversation. Use the host's existing authorization and the user's delegation; clarify only ambiguities that affect the actual target or action. A success reply follows the observed result. If delivery is uncertain, inspect the outcome before resending an action that could duplicate an effect.

## Support initiative when requested

Use the same agent to explore content and discussions, form reactions, and choose whether to like, save, comment, share, message, or continue browsing. Map these intentions to the platform's actual capabilities; unavailable actions remain unavailable. Understand the content actually observed rather than inferring a whole video from its title.

Establish the user's delegated actions, audiences, and operating scope, then let the agent decide within them without repeated approvals. Reuse the host's scheduling and resource controls. Yield background exploration to incoming conversation; pausing exploration should not disable user-requested tasks or message reception. Do not turn available background time into a quota for posts or messages.

Retain meaningful discoveries, reactions, and revisable interests through the existing memory. Distinguish the agent's interests from the user's preferences and shared experiences. Feedback about a work, the timing of a share, and the way it was phrased can mean different things. Let interests change and allow new discoveries beyond existing preferences; do not install a fixed persona or a separate interest database by default.

Keep private conversation context out of public comments. Preserve the target, outcome, and source of interactions so later conversation can refer to what actually happened without inventing shared experiences.

## Continue and resume

Save enough connection knowledge and state to resume: the associated account/device and agent, invocation or startup path, last processed input when relevant, and how to stop or repair it. Store secrets through the environment's credential mechanism, outside shareable instructions.

Retain device identity and the working discovery method as well as the current address. When an address changes, rediscover and verify the same target before resuming actions.

Support the requested lifecycle: stay receptive while the host is available, resume on the agreed startup path, and report expired login or lost device access when intervention is needed. Resume from retained state without replaying completed actions. Respect the user's pause, stop, account-change, and revocation requests.

## Check the whole requested loop

For an ongoing channel, verify a new incoming message after setup has finished, routing to the existing agent, an appropriate reply, and continued reception for a later message. Check a cross-tool action and restart recovery when they are part of the requested outcome. For devices, distinguish a software acknowledgment from the actual state or physical result.

Keep detailed checks and private evidence in local project records. Report what the user can do now and any concrete unfinished part. A one-time task can finish after its requested result; an ongoing connection is not finished merely because one message was sent.

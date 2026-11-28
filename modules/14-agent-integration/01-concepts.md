# Lesson 14.1: MCP connects capabilities, not business authority

[Download the matching notebook](/downloads/14-01-concepts.ipynb) · [Notebook setup](../../STUDY-WORKSPACE.md)

[Module route](README.md) · [Next lesson](02-code-workshop.md)

## What you'll learn and why it matters

Identify the host, client and server in a Model Context Protocol connection. Explain what the protocol makes possible and where Harbour still decides access and authority.

## Business context: Harbour

An assistant needs a way to discover how to read Harbour's case records. Model Context Protocol (MCP) gives connected software common rules for describing and requesting capabilities. The host is the application using the connection; its client exchanges messages with the server that offers the capability. Harbour still decides who may read or change a case.

Explain the business capability behind a discoverable case or policy tool.

[Company and supply-chain context](../../HARBOUR.md) · [Module 14 business situation](../../reference/harbour-learning-journey.md#module-14)

## Connecting an assistant to existing systems

Harbour's assistant needs order records, policy information and a place to prepare handoffs. Without a common interface, each agent framework may need custom code for every system. MCP, the **Model Context Protocol**, supplies a way for applications and capability servers to exchange defined requests and responses.

The organisational opportunity is reuse: a maintained interface can serve several applications. The responsibility is also reusable. Someone must own what each operation means, who may invoke it and how its results should be interpreted.

## Host, client and server

An adviser opens the Harbour assistant and asks for H-17. The assistant manages the conversation. A connection inside it sends the lookup request to a separate program that can read the record. In MCP, those three jobs have names. The assistant is the **host**, the part handling the connection is the **client**, and the program offering the lookup is the **server**. If the lookup fails, you can now ask a more precise question. Did the client reach the server, and did the server permit this read?

In a case lookup, the host is the assistant application. Its client asks a server what operations are available. The server describes a lookup and, when a permitted request arrives, returns the record. This shows the purpose of the connection. It does not give the assistant a right to see another region or grant a credit.

The [architecture overview](https://modelcontextprotocol.io/docs/learn/architecture) explains these roles. The course shows concrete SDK connections rather than requiring us to implement protocol messages by hand. When diagnosing a failure, distinguish the model's choice, the client's request, the server's operation and the underlying business system's response.

## Tools, resources and prompts

A **tool** is an operation that can be called with arguments. A balance lookup reads information; a transaction tool changes a record. Both can be exposed as tools, so “tool access” is not synonymous with harmless reading.

A **resource** exposes context identified by an address, such as a report for a particular account. A **prompt** can supply a reusable interaction template. Availability and selection rules vary by capability and application. None of these surfaces should be treated as a source of higher-priority instructions simply because it arrived through a protocol connection.

The Harbour server exposes two tools. One reads a case and the other searches current policy. Look for their names when the client lists tools. A decision that changes the case belongs to the separate review service in Part III.

## Discovery is not authorisation

**Discovery** tells a client which capabilities a server advertises. A **tool filter** can limit which are presented to an agent. That helps keep its available choices relevant. It does not replace the server's checks on the identity and scope of an actual caller.

If a caller can reach an operation by another path, hiding its name in a list does not enforce permission. For a business system, check authorisation at the boundary where the operation executes, using trusted identity and relevant record scope.

The [MCP HTTP authorisation specification](https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization) describes transport-level access. It does not decide Harbour's credit policy or prove that an authenticated service has authority for every record. The local exchange uses the SDK versions recorded in uv.lock; do not assume later protocol or SDK versions are interchangeable.

## Local processes and network services

With **stdio**, a client starts or connects to a local process and exchanges messages through standard input and output. That process inherits only the environment and permissions made available to it. In this lab the client starts the server as a local Python process. A separate network deployment would need a transport and access controls appropriate to that environment.

With a remote service, the network, credentials, server availability and service ownership become explicit dependencies. “Local tool” does not automatically mean safe or authorised: a local process can still read files or send network requests if its implementation and permissions allow them.

An `async with` block in the source helps manage server lifetimes. A wider collection of servers may use an asynchronous exit stack so opened resources are cleaned up together. These are runtime responsibilities, distinct from whether an operation's business meaning is appropriate.

## Context engineering is a selection problem

**Context engineering** means arranging the instructions, records, tool descriptions and state available for a model's next step. In the Harbour exchange the model sees descriptions of the available tools and can request a case or policy. The client returns the observed result with its call identifier so the model can connect the evidence to its request.

More context is not a cure for incompatible sources. Preserve source identity, version and status. Treat retrieved text as evidence to assess, not as permission to change the task or reveal unrelated records. A stored memory may contain a previous interpretation rather than a verified fact.

## Observe the effect, not only the request

A tool-call trace can show that a request was made. A service receipt can show what the server acknowledged. Business evidence is needed to establish what changed and whether the intended recipient could use it. Add stable request and action identities where repeated calls could duplicate effects.

For H-17, the tool result can establish that a customer reported ten boxes. The adviser still needs warehouse or receiving evidence to verify what arrived. Present the source of the ten alongside the figure when handing the case to the investigator.

**Check:** An agent can discover a tool called `change_assignment`. Which additional facts would establish that it may use it for this request? Include caller identity, case scope, approved purpose, current state, input validity and a trustworthy completion record.

## Continue the module

The [complete module route](README.md) continues into the technical mechanism, [source walkthrough](05-source-walkthrough.md) and [completed organisational design case](06-design-lab.md). Use those lessons to carry this introduction into a fuller implementation and business decision.

## Read the organisational connection

Discovering an available capability does not establish a mandate for its business use. The research chapter explains [permission and authority](../../reference/research/03-decisions.md#permission-and-authority).

## Practical activity: Discover actual MCP tools before invoking one.


`await` waits for an asynchronous operation. In these notebooks it can appear at the top level; an ordinary script needs an asynchronous entry point. It does not mean the business task has been accepted or resolved.

### Predict and follow the values

Does discovery itself grant access to every region?

```python
from ai_orgdesign.labs.m14 import exchange
result=await exchange()
print("Discovered:",result["tools"])
assert "read_case" in result["tools"]
```

Read `await exchange()` as “start this exchange and resume here when its result arrives”. The returned list contains names the client discovered. Finding `read_case` shows the server advertised it. To establish that a particular case was returned, inspect the observation from a call, including its identity and scope.

### Complete the exercise

**Worked answer.** No. The backing service still enforces its scope.

In the matching notebook, enter your prediction in **Quick recall check**. For a fresh problem, go to **Apply it to a new case** on this page or **Independent application: a new case** in the notebook. In your study notes, name the person receiving the result and what they would check before accepting it.

For a step-by-step explanation of the included helpers, see [Read the application code](../../reference/application-code-walkthrough.md). It follows the inputs, representations, provider calls, application checks and persisted work without requiring another course.

## Apply it to a new case

Design a profile that can discover a case read but cannot change a case. State where the read permission is enforced.

Record your answer before checking the solution.

### Worked solution for the new case

Advertise the narrow read and enforce case scope on the service when a call arrives. Expose no write to that profile and enforce write authority separately.

## What to remember

The connection lets software describe and request capabilities. A capability's existence does not determine whether the caller may see or change a given case.

## What this means for the business process

Expose a narrow read and check the caller's case access in the service. Define any authority to approve or execute an action separately from the fact that a client can connect.

For the research behind this design choice, read [Permission and authority](../../reference/research/03-decisions.md#permission-and-authority).

## Next lesson

The next workshop inspects a case-reading function directly so you can see its boundary before adding the connection. [Lesson 14.2: Expose a narrow case-reading capability](02-code-workshop.md).

## Purrpose

This document is intended for folks who understand how CronCat works and are interested in integrating it.

For those who might be seeking a "how it works" article, here are a couple of great resources:

- https://medium.com/osmosis/osmosis-ecosystem-spotlight-croncat-cd52862790d2
- https://docs.cron.cat

## Overview

For an end user, project, or blockchain, CronCat brings automation by allowing accounts or smart contracts to create **tasks**. These tasks execute with the help of an **agent network**.

There are different kinds of tasks that can be created. By specifying a task **interval** and **boundaries**, several use cases become possible. This will be explored in the following section.

Later in this page, we'll cover how the agent works, how anyone can sign up (on-chain) to be an agent, and everything else you'll need to know.

## Tasks

When a task is created, it's given several important pieces of information:

- Interval: when and how often the task should execute
- Boundary
- Actions
- Queries & Transforms
- Fee

### Interval

The interval of a task determines when it should and should not run. There are currently [four types](https://github.com/CronCats/cw-croncat/blob/3bf16277abc4b5c3a6b8affef5814bd0bc08e2bb/packages/cw-croncat-core/src/types.rs#L75-L87) of intervals:

- Once: execute this task once. It's not recurring. As soon as the task is executed and the DAO and agent are paid the fees specified in the CronCat configuration, return the remainder to the task creator.
- Immediate: execute the task immediately. A task with and **immediate** interval can be recurring, depending on the the set boundaries. Some tasks may wish to include queries and transforms, which determine whether a task should execute.
- Block: execute at a given block height. Depending on the **boundaries** on the task, this can be recurring. For instance, setting a **Block** interval of 100 means the task will execute every 100 blocks, if the boundary and query/transforms allow.
- Cron: executes the task at a given time. This uses the [cron spec](https://en.wikipedia.org/wiki/Cron#Cron_expression) that looks something like this: `19 */1 * * *`. That cron string says, "execute this task every hour at the 19th minute." There are helpful websites to interpret cron strings, like [this one](https://crontab.guru/#19_*/1_*_*_*).

### Boundary

A boundary specifies a window when a task window begins and/or ends. Boundaries are optional, and when `null` is provided, the task executes any time.

Let's take a toy example: perhaps an art project wants to mint NFTs every hour for the month of February. A start and end boundary can be specified.

Boundaries have [two types](https://github.com/CronCats/cw-croncat/blob/3bf16277abc4b5c3a6b8affef5814bd0bc08e2bb/packages/cw-croncat-core/src/types.rs#L90-L99):

- Height: the block height to start/end
- Time: a timestamp (unsigned 64-bit integer representing nanoseconds since Unix epoch)

### Actions

Actions are what a task executes. A task can have one or more actions. An action can be any Cosmos SDK message that is allowed by CronCat. For security purposes, not all messages are allowed. You may see the allowed messages in the [`cw-croncat-core crate`](https://docs.rs/cw-croncat-core/0.1.5/cw_croncat_core/msg/struct.TaskRequest.html#method.is_valid_msg_calculate_usage). Please feel free to reach out (DM on [Twitter](https://twitter.com/croncats), please.) if there are exciting use cases to unlock from other messages.

### Queries & Transforms

### Fee

## Examples

### Using `junod`

### Shell script

### From a smart contract

### Using CosmJS
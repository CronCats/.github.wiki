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
- Rules
- Fee

### Interval

The interval of a task determines when it should and should not run. There are currently [four types](https://github.com/CronCats/cw-croncat/blob/main/packages/cw-croncat-core/src/types.rs#L75-L87) of intervals:

- Once: execute this task once. It's not recurring. As soon as the task is executed and the DAO and agent are paid the fees specified in the CronCat configuration, return the remainder to the task creator.
- Immediate
- Block
- Cron:

### Boundary

### Actions

### Rules

### Fee

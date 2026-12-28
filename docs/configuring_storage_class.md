---
copyright: Contributors to the Open Horizon project
years: 2022 - 2026
title: Configuring a storage class
description: Documentation for configuring storage class for edge cluster agents
lastupdated: 2026-04-07
nav_order: 4
parent: Installing the agent on an edge cluster
grand_parent: Edge node agents (anax)
---

# Configuring a storage class

## StorageClass attribute

A PersistentVolumeClaim will be created during the agent install process. It will be used by agent to store data for agent and cronjob. The storageclass must satisfy the following requirements:

- Supports both read and write
- Can be made available immediately
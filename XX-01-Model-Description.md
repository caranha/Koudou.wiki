# Overview

# Agent

## Agent Attributes

## Agent Actions
### Mask Behavior
In general, agents will change their mask behaviors based on their situation. Also, different professionals will have different proportion of wearing masks at the model initialization.
#### Self-infection Condition
When self-infection happens, the agent is willing to change their masks to a better one.
#### At Initialization
Proportion of agents with mask for each profession at initialization. The sum of the proportion of each profession should be 1.


## Agent Senses

# Map

## Map Places

## Map Ways

# Infection 
## SEIR model
## Infection rate


# Precautionary Measure
## Mask
Infection rate will vary depending to different masks the agent is wearing.


# Emotion Model

This is a comprehensive introduction about the emotion model including details and design.

## Part one: emotion model

### IWAN emotion model introduction

### Set concern level for each agents

The concern level acts as a dynamic scalar, adjusting transfer rates to reflect varying intensities of emotional transitions, thereby imparting a degree of flexibility to the model. It is worth noting that such modulations in concern level are not arbitrary but are influenced by a combination of external stimuli, both positive and negative. An in-depth exploration of these external factors and their quantifiable impact on the concern level will be detailed below:

**community factor**: the community factor reveals the infection increase or decrease rate, an increasing infection rate within the local community amplifies fear and concern among the population.

**family infection**: when a family member get infected, the whole family intend to raise the concern level.

**self-infection**: when agents get self-infected, they intend to raise the concern level.

**crowding factor**: the crowding factor is used only an evacuation event is started and the agent has arrived to the evacuation center. The crowding factor is introduced because the agent will be afraid of get infected due to the high-density population. In this case, the crowding factor will increase the concern level. The crowdedness is calculated as `current occupancy / max capacity`.

**constant decay**: the constant decay is used for balancing the concern level.

### Connecting concern level with emotion model

## Part two: emotion model’s influence on mask-wearing behaviors

### Definition

**Mask forget rate**: the forget rate reveals the probability of forget wearing masks at the beginning of the day.

**Mask change intention**: the intention reveals the probability of changing their mask wearing state when they get infected.

### Introduction

In the previous model (ALIFE 2023 Version), the mask model is designed as a basic version: the agents will be assigned a fix mask change intention, which is a probability of increasing mask-wearing behavior when get self-infection, and change their mask-wearing behavior based on it.

In this version, we introduce more dynamics to the mask model. First, we connect the behavior of mask wearing and changing with the emotion states. 

## Part three: emotion model’s influence on evacuation events

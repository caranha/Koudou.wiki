# Overview

# Agent

## Agent Attributes

## Agent Actions
### Mask Behavior
In general, agents will change their mask behaviors based on their situation. Also, different professionals will have different proportion of wearing masks at the initialization. Here is the table.
#### Self-infection Condition
When self-infection, the change of changing masks to a better one
| Condition | Current | Next | Chance |
| --- | --- | --- | --- |
| `Self infection masked` | Surgical mask | N95 | 0 |
| `Self infection masked` | No change | No change | 1 |
| `Self infection unmasked` | No mask | Surgical mask | 0 |
| `Self infection unmasked` | No mask | N95 | 0 |
| `Self infection unmasked` | No change | No change | 1 |
#### At Initialization
Proportion of agents with mask for each profession at initialization. The sum of the proportion of each profession should be 1
| Profession | No mask | Surgical mask | N95 mask |
| --- | --- | --- | --- |
| `student` | 0.75 | 0.125 | 0.125 |
| `university student` | 0.75 | 0.125 | 0.125 |
| `teacher` | 0.75 | 0.125 | 0.125 |
| `medical doctor` | 0 | 0 | 1 |
| `teacher` | 0.75 | 0.125 | 0.125 |
| `university professor` | 0.75 | 0.125 | 0.125 |
| `salaryman outside city` | 0.75 | 0.125 | 0.125 |
| `retailer` | 0.75 | 0.125 | 0.125 |
| `salaryman` | 0.75 | 0.125 | 0.125 |
| `barber` | 0.75 | 0.125 | 0.125 |
| `restuarant worker` | 0.75 | 0.125 | 0.125 |
| `scientist` | 0.75 | 0.125 | 0.125 |

## Agent Senses

# Map

## Map Places

## Map Ways

# Infection 
## Infection rate
#### Changed by Mask
Infection rate will be changed depending to different masks the agent is wearing
| Mask | Reduced Infection Rate |
| --- | --- |
| `No Mask` | 1.0 | 
| `Surgical Mask` | 0.34 |
| `N95 Mask` | 0.17 |

# Precautionary Measure
## Mask

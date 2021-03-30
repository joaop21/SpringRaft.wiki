## Contents

1. <a href="#Distributed-Counter">Distributed Counter</a>
1. <a href="#Fault-Tolerant-Distributed-Counter">Fault-Tolerant Distributed Counter</a>

<!------------------------------------------------------>

<a name="Distributed-Counter" />

## Distributed Counter

<!------------------------------------------------------>

<a name="Fault-Tolerant-Distributed-Counter" />

## Fault-Tolerant Distributed Counter

This example follows on from the previous one, in the direction of what is intended at the end of this project. This example already uses the Raft implementations present in the root of the project. It represents a program that manages multiple counters that can be accessed, incremented and decremented. This example is implemented in both the servlet stack and the reactive stack, and in two different configurations for each of the stacks, which are independent and embedded respectively.

The deployment of this test example is well described [here](https://github.com/joaop21/SpringRaft/blob/main/test-examples/fault-tolerant-distributed-counter/README.md). If you to know more about the different configurations, please visit the [How To Use](https://github.com/joaop21/SpringRaft/wiki/How-To-Use#ChooseConfiguration) section.

<!------------------------------------------------------>

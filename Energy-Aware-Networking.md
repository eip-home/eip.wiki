In this page we discuss the use of EIP for Energy Aware Networking

# Traditional approach

EIP can be used to gather detailed information in real-time from nodes and links, this information can be used to improve Energy Aware Routing mechanisms, either centralized or distributed ones. Energy Aware Routing mechanism can be fruitfully combined with Segment Routing (SRv6)


# Innovative approach

EIP can be used to instruct nodes to perform some actions based on the node state and on the information collected in the packet
Example: source writes an "energy budget" in the packet, transit nodes decrease the budget with the energy consumed locally and write the new budget into the packet, transit nodes drop the packet if the budget goes to zero. Careful analysis and/or simulation is needed to check that such "backpressure" contributes to an overall energy saving (e.g. by changing  the network usage pattern into a less energy-intensive one).

Example scenario: there is an energy budget associated to a flow, or to an aggregate of flow, or to a customer, each packet drains an amount of this budget on each forwarding hop. EIP can help in the "accounting".

Example "scenario distributed energy accounting" - We associate an energy consumption to each forwarding hop, the packets collect this information in the EIP header. Egress nodes can log the accumulated energy consumption associating it to the flow/flow aggregate/customer as indicated in the EIP header (NB this can also be done by intermediate notes).



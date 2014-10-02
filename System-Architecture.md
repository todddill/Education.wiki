## Distributed Systems

> "A distributed system is an information-processing system that contains a number of independent computers that cooperate with one another over a communications network in order to achieve a specific objective."
> - Bapat S. Object-Oriented Networks, Models for Architecture, Operations, and Management. Prentice-Hall International, 1994.

In order to reach a common goal, computers exchange messages with one another over a communications network, resulting in a cooperation among the computers.

The physical view of a distributed system describes the technology.  It represents the computers as nodes on the communications network and provides details about the communications network. 
The logical view of a distributed system describes all of the cooperating processes in the system, and the distribution of state (data) and behavior (code) of an the system.

Distributed systems have some advantages over centralized systems like mainframes. 

1. Better price/performance ratio than mainframe systems. A 10% increase in transactions per minute can be cheaper on a distributed system.

2. Redundancy increases availability

3. Possibility of parallel processing.  Some processes can run simultaneously and a distributed system can take advantage of this.

4. Improved scalability compared to centralized systems.  Need more throughput to meet the Christmas rush?  Add another box.


There are also some disadvantages, generally because of the increased complexity.

1. More components in a system = more stuff that can go wrong

2. Special mechanisms are needed to avert component failures

3. Due to the physical and time separation, consistency can be a problem.  Databases and software components get out of synch.

4. In wide area distributions, different types of technology may be incorporated.

5. Special components are needed to integrate the different technologies in a network. 

6. Security concerns -parts of a system that cannot be controlled can be vulnerable to hackers and the like. 

> "A distributed system is one in which the failure of a computer you didn’t even know existed can render your own computer unusable."
> - Leslie Lamport, http://research.microsoft.com/users/lamport/pubs/distributed-system.txt

### Resources
[ Distributed Systems Architecture By: Arno Puder; Kay Römer; Frank Pilhofer](http://www.amazon.com/Distributed-Systems-Architecture-Middleware-Approach/dp/1558606483/ref=sr_1_1?ie=UTF8&qid=1412269587&sr=8-1&keywords=distributed+systems+architecture)
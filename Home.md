# This is a wiki for Assignment #3 CS415 Wireless Networks.

# Assignment Topic: Exhaustive evaluation of TCP LEDBAT in WiFi environments.

_**Summary about LEDBAT ([RFC 6817](https://datatracker.ietf.org/doc/html/rfc6817))**_: Low Extra Delay Background Transport (LEDBAT) is an experimental
delay-based congestion control algorithm that seeks to utilize the
available bandwidth on an end-to-end path while limiting the
consequent increase in queueing delay on that path. LEDBAT uses
changes in one-way delay measurements to limit congestion that the
flow itself induces in the network. LEDBAT is designed for use by
background bulk-transfer applications to be no more aggressive than
standard TCP congestion control (as specified in RFC 5681) and to
yield in the presence of competing flows, thus limiting interference
with the network performance of competing flows. LEDBAT is used by Apple for software updates and by BitTorrent for the majority of its transfers and by Microsoft SCCM software distribution points. LEDBAT was once estimated to carry 13-20% of Internet Traffic. 

This project aims to evaluate the performance of LEDBAT in WiFi environments, including Gigabit WiFi, with and without Rate Adaptation.

# Below is the list of commits and Progress Logs:

_The topic was assigned on 12 October 2021, 10:47 PM._

_The repository for Assignment i.e [3-TCP-LEDBAT_in_WiFi](https://github.com/Awanit512/3-TCP-LEDBAT_in_WiFi)  was created on 13 October 2021._

_Here is the [README.md](https://github.com/Awanit512/3-TCP-LEDBAT_in_WiFi/tree/exhaustive_evaluation_ledbat#readme) for the Assignment in the <b>branch</b> : `exhaustive_evaluation_ledbat`._

# Weekly Progress

## Week 1 (Oct 13 - 23, 2021)
* Started working on [#3: Exhaustive evaluation of TCP LEDBAT in WiFi environments.](https://tools.ietf.org/html/rfc6817) which is the allocated topic.
* Completed setting up a GitHub repository for this project and sent the replies to the respected contributors.
* Created the [`Readme.md`](https://github.com/Awanit512/3-TCP-LEDBAT_in_WiFi/tree/exhaustive_evaluation_ledbat#readme) file for the respected work by populating it with shown entries as stated in the assignment sheet. [[commit 13 Oct]](https://github.com/Awanit512/3-TCP-LEDBAT_in_WiFi/commit/f7e06e81be5e1152e9060e2615b087f7f4224866).


***

## Week 2 (Oct 24 - 31, 2021)
* Updated the `README.md` by adding necessary pseudo-code [RFC 6817](https://datatracker.ietf.org/doc/html/rfc6817) for receiver and sender side [[commit link (On 25 Oct)]](https://github.com/Awanit512/3-TCP-LEDBAT_in_WiFi/commits?author=keerti2001) and further typos corrections [[commit 27 Oct.]](https://github.com/Awanit512/3-TCP-LEDBAT_in_WiFi/commits?author=janubangalore).
* Pushed [ns3 dev git repo](https://github.com/nsnam/ns-3-dev-git.git) in this git repository from local machine [[commit 29 Oct]](https://github.com/Awanit512/3-TCP-LEDBAT_in_WiFi/commits?author=Awanit512).
* Read a [RFC-6817](https://datatracker.ietf.org/doc/html/rfc6817) and walk-through the ns3 code for tcp-ledbat in source/ns3.x/src/internet/model/tcp-ledbat.{cc/h}.
* Read a document titled [Less-than-Best Effort Service for Community Wireless Networks: Challenges at Three Layer](http://ieeexplore.ieee.org/document/6814737/).
* To get the idea for Topologies, read the [ IETF draft ](https://datatracker.ietf.org/doc/html/draft-irtf-iccrg-tcpeval).
* Read the following papers for WLAN Topologies:
 > * [Exploration and evaluation of traditional TCP congestion control techniques](https://www.researchgate.net/publication/257517254_Exploration_and_evaluation_of_traditional_TCP_congestion_control_techniques).
 > * [TCP-LP: Low-Priority Service via End-Point Congestion Control](https://ieeexplore.ieee.org/document/1677595).
 > * [Performance Evaluation of a Python Implementation of the New LEDBAT Congestion Control Algorithm](https://ieeexplore.ieee.org/document/5520827).
 > * [Design and Simulation of Wireless Sensor Network Topologies Using the ZigBee Standard](https://www.researchgate.net/publication/338478630_Design_and_Simulation_of_Wireless_Sensor_Network_Topologies_Using_the_ZigBee_Standard)
 > * [Network Topology: 6 Network Topologies Explained & Compared](https://www.comparitech.com/net-admin/network-topologies-advantages-disadvantages/).
 > * [ Wireless Topologies ](https://www.emerson.com/documents/automation/training-wireless-topologies-en-41144.pdf)
* Created A <b>Design/Planning Readme </b>to decide the goals and to track the milestones to be achieved [[commit On 29 and 30 Oct]](https://github.com/Awanit512/3-TCP-LEDBAT_in_WiFi/commit/85e5db3b0af108ab38d5970061c36035ed56d2cf) , [`planning_and_design_readme.md`](https://github.com/Awanit512/3-TCP-LEDBAT_in_WiFi/blob/exhaustive_evaluation_ledbat/scratch/TCP-Ledbat-Evaluation/planning_and%20_design_readme.md). The Images for the topology are created by team itself by use of online available tool  : https://app.diagrams.net/ 

***



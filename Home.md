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

***
# Quick Pointers to References
<p>
 <table>
   <tbody>
<tr><td>Planning & Design Description Doc can be found here : <a href = "https://github.com/Awanit512/3-TCP-LEDBAT_in_WiFi/blob/exhaustive_evaluation_ledbat/scratch/TCP-Ledbat-Evaluation/planning_and%20_design_readme.md"> planning_and_design_readme.md </a></td></tr>

   <tr> <td> TCP-Ledbat-Evaluation contains example code which can be found <a href="https://github.com/Awanit512/3-TCP-LEDBAT_in_WiFi/tree/exhaustive_evaluation_ledbat/scratch/TCP-Ledbat-Evaluation"> here.</a></td> </tr> 

   <tr> <td> TCP-Ledbat-Evaluation Graph/Traces can be found <a href="https://github.com/Awanit512/3-TCP-LEDBAT_in_WiFi/tree/exhaustive_evaluation_ledbat/scratch/TCP-LEDBAT-Graphs-Traces"> here.</a></td> </tr> 
   </tbody>
</table>
</p>





***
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

## Week 3 (Nov 01 - 10, 2021)

* Watched few tutorials on Youtube of ns3.
  > * https://www.youtube.com/watch?v=SFdEvhxVpnI&list=PLkruFy_9uWi1v3kvhQQ90ad6IFGHDuCeR
  > * https://www.youtube.com/watch?v=T8NwCPROYYA&list=PLRAV69dS1uWQEbcHnKbLldvzrjdOcOIdY
* Studied the documentation for building wireless topology in ns3, develop understanding about wifiNetDevice thus understanding how to create models of 802.11-based infrastructure and adhoc networks by reading following : 
  > * https://www.nsnam.org/docs/release/3.14/tutorial/singlehtml/index.html#building-a-wireless-network-topology
  > * https://www.nsnam.org/docs/models/html/wifi-design.html
  > * https://www.nsnam.org/docs/models/html/wifi-user.html
* Thoroughly read following wireless examples present in ns3.x/examples/wireless/
  > * wifi-ap.cc
  > * wifi-adhoc.cc
  > * wifi-tcp.cc
  > * wifi-multirate.cc
  > * wifi-simple-adhoc.cc
  > * wifi-simple-adhoc-grid.cc

This week we extended a little bit so, that we can have good knowledge on ns3 network simulator before starting to work on it.

***

## Week 4 (Nov 11 - 18, 2021)

Started working on the required topology listed in  [`planning_and_design_readme.md`](https://github.com/Awanit512/3-TCP-LEDBAT_in_WiFi/blob/exhaustive_evaluation_ledbat/scratch/TCP-Ledbat-Evaluation/planning_and%20_design_readme.md).

 <b>Author - Awanit Ranjan (181CO161)</b>

  * Worked on 3rd Topology i.e Flexible WIreless P2P Dumbell Topology having dynamic number of nodes at left and right side of dumbell.
  * Allow the code example to capture pcap tracig, flow monitor depending on arguments given by user while running the code.
  * Calculated throughput for all ledbat flows and generated the graph (GNU plots) for throughput  of all those flows as well as a graph having combined throughput of all the flows in single frame as well as added a animation file(xml) which can be visualised by use of NetAnim Tool.
  * Changed Error rate model ( tried for NIST Error Rate model and Yans Error Rate Model)/ delay parameters etc command line params and observed the results.
  * Changed Rate Adaptation Algorithm and as well as Wifi standard and observed the results. 
  * Changed the number of nodes at left and right (default 3 at both sides) side and observed the results. 
  * Pushed the code `wifi-tcp-ledbat_flexible_dumbell.cc` in <b>3-TCP-LEDBAT_in_WiFi/scratch/TCP-Ledbat-Evaluation/</b> under 
         `exhaustive_evaluation_ledbat` branch here is the [[Commit Link]](https://github.com/Awanit512/3-TCP-LEDBAT_in_WiFi/commit/9328faf220cb1b078bad1c5893b2203aa6dc80f3#diff-cddf6e039b2afd3b49636e84cbe400821d3bb7b1ff24d3c21dfe906cc6dfdea8L88).
  * Pushed another code titled `ledbat-flexible-dumbell-multiflow.cc` in <b>3-TCP-LEDBAT_in_WiFi/scratch/TCP-Ledbat-Evaluation/</b> under 
         `exhaustive_evaluation_ledbat` branch here is the [[Commit Link]](https://github.com/Awanit512/3-TCP-LEDBAT_in_WiFi/commit/7cbacb917a34339a6a851f575e233ef8035d5e71) in this we allow multi-flow i.e we allow some STA (60% of total STA at left side of dumbell and 50% of STA at right side of dumbell) to have TcpNewReno Socket Type at L4 while rest has TcpLedbat Thus through graph we can analyse ledbat performance and its throughput for a competitive case in wireless environments.
  * Finally Uploaded/Pushed the Gnu Plots and `readme.md` obtained from experiment in <b>3-TCP-LEDBAT_in_WiFi/scratch//TCP-LEDBAT-Graphs-Traces/Flexible-Dumbell-Without-Multiflow/</b> under `exhaustive_evaluation_ledbat` branch here is the [[Commit Link]](https://github.com/Awanit512/3-TCP-LEDBAT_in_WiFi/commit/c4839acea6aa89f34d1780f057c6997d39815704). (As from the folder name [Flexible-Dumbell-Without-Multiflow] we can inferred that in this folder the plots and other files do not have multiflow i.e flow of two different varients of TCP.) and also added 
  * Also Uploaded/Pushed the Gnu Plots and `readme.md` obtained from experiment in <b>3-TCP-LEDBAT_in_WiFi/scratch//TCP-LEDBAT-Graphs-Traces/Flexible-Dumbell-Multiflow/</b> under `exhaustive_evaluation_ledbat` branch here is the [[Commit Link]](https://github.com/Awanit512/3-TCP-LEDBAT_in_WiFi/commit/07467fdfd81ebf8e5b01c59a463b206de82a3efc). (As from the folder name [Flexible-Dumbell-Multiflow] we can inferred that in this folder the plots and other files do  have multiflow i.e flow of two different varients of TCP (TcpNewReno and TcpLedbat).) 
 
<b>Author - Yerramaddu Jahnavi (181CO260)</b>
   
  * Worked on the 4th topology i.e.,Star Topology
  * Example was successfully implemented and were able to capture the pcap tracing files and monitor the flow depending on the input arguments.
  * Animation file (.xml) is generated that can be visualized with the help of NetAnim tool.
  * Pushed the example code for the star topology `ledbat-star-topology.cc` in <b>3-TCP-LEDBAT_in_WiFi/scratch/TCP-Ledbat-Evaluation/</b> under `exhaustive_evaluation_ledbat` branch here is the [[Commit Link]](https://github.com/Awanit512/3-TCP-LEDBAT_in_WiFi/commit/5dadc41a268d0cdd093eba23a785342fa95f1b1c).


<b>Author - Keerti Chaudhary (181CO226)</b>
   
  * Worked on the 2nd topology i.e.,Simple Dumbell Topology
  * Example was successfully implemented and monitor the flow depending on the input arguments.
  * Gnuplot files (.plt) are generated that can be used for visualizing.
  * Pushed the example code for the simple dumbell topology `ledbat-simple-dumbell-topology.cc` in <b>3-TCP-LEDBAT_in_WiFi/scratch/TCP-Ledbat-Evaluation/</b> under `exhaustive_evaluation_ledbat` branch here is the [[Commit Link]](https://github.com/Awanit512/3-TCP-LEDBAT_in_WiFi/commits/exhaustive_evaluation_ledbat/scratch/TCP-Ledbat-Evaluation/ledbat-simple-dumbell-topology.cc).   


***


## Week 5 (Nov 19 - 26, 2021)


<b>Author - Awanit Ranjan (181CO161)</b>
   
  * Worked on the 5th topology i.e.,WIFI -LAN -WIFI.
  * Example was successfully implemented and monitor the flow depending on the input arguments.
  * Gnuplot files (.plt) are generated that can be used for visualizing here is the [[Commit link]](https://github.com/Awanit512/3-TCP-LEDBAT_in_WiFi/commit/496daa930ccf32a0fa7efc8be71e70b1006fc778).
  * Pushed the example code for the WIFI -LAN -WIFI topology titled as `wifi-lan-wifi-ledbat.cc` in <b>3-TCP-LEDBAT_in_WiFi/scratch/TCP-Ledbat-Evaluation/</b> under `exhaustive_evaluation_ledbat` branch here is the [[Commit Link]](https://github.com/Awanit512/3-TCP-LEDBAT_in_WiFi/commit/a0fc792ba6c02f5bb8d05e96dd58d56ab7fa456d).  
  * Note : The experiment is performed thrice  and all this experments are simulated for same rate Adaption alogithm  = "AARF".
    * First one without flow from  csma node and without presence of any other TCP Varient (other than TcpLedbat)
      * <b> `./waf --run "scratc/wifi-lan-wifi-ledbat --simulationTime=35"` </b>
    * Second one without flow from  csma node and with presence of TCP Varient (TcpNewReno)    
      * <b>`./waf --run "scratc/wifi-lan-wifi-ledbat --simulationTime=35 --allowFlowFromCsmaNodes=false --tcpCompetitiveVarient=TcpNewReno"`</b>
    * Third one with flow from  csma node and with presence of TCP Varient (TcpNewReno)   
      * <b>`./waf --run "scratc/wifi-lan-wifi-ledbat --simulationTime=35 --allowFlowFromCsmaNodes=true --tcpCompetitiveVarient=TcpNewReno"` </b>

  * Finally Updated the `readme.md` for example code  `wifi-lan-wifi-ledbat.cc` in the <b>3-TCP-LEDBAT_in_WiFi/scratch/TCP-LEDBAT-Graphs-Traces/WIFI-Lan-WIFI Toplogy/readme.md /</b> under `exhaustive_evaluation_ledbat` branch  here is the [[Commit Link]](https://github.com/Awanit512/3-TCP-LEDBAT_in_WiFi/commit/36e848029c5b4f862d6701226812d555a241ef97).

<b>Author - Yerramaddu Jahnavi (181CO260)</b>

  * Worked on the updates in the code of the 4th topology i.e., Star Topology. 

   * Pushed the updated code  `ledbat-star-topology.cc` in the <b>3-TCP-LEDBAT_in_WiFi/scratch/TCP-LEDBAT-Graphs-Traces/WIFI-Lan-WIFI Toplogy/readme.md /</b> under `exhaustive_evaluation_ledbat` branch  here is the [[Commit Link]](https://github.com/Awanit512/3-TCP-LEDBAT_in_WiFi/commit/f90c4a3fd0d44a4ec2f1ac94651760ca1110e3ca).
 
  * Gnuplot files (.plt) are generated that can be used for visualizing here is the [[Commit link]](https://github.com/Awanit512/3-TCP-LEDBAT_in_WiFi/commit/8043c09818e790a5866da16252e44484486973e1).
   
  * The experiment are simulated for 28 seconds using the rate Adaptation Algorithm = "AARF".
  
  * Finally Updated the `readme.md` for example code  `ledbat-star-topology.cc` in the <b>3-TCP-LEDBAT_in_WiFi/scratch/TCP-LEDBAT-Graphs-Traces/WIFI-Lan-WIFI Toplogy/readme.md /</b> under `exhaustive_evaluation_ledbat` branch  here is the [[Commit Link]](https://github.com/Awanit512/3-TCP-LEDBAT_in_WiFi/commit/f90c4a3fd0d44a4ec2f1ac94651760ca1110e3ca).
 
  
  * Worked on the 6th topology i.e., Triangular Topology.
  
  * Example was successfully implemented and monitor the flow depending on the input arguments and were able to capture the pcap tracing files and monitor the flow depending on the input arguments.

  * Animation file (.xml) is generated that can be visualized with the help of NetAnim tool.
  
  * Gnuplot files (.plt) are generated that can be used for visualizing here is the [[Commit link]](https://github.com/Awanit512/3-TCP-LEDBAT_in_WiFi/commit/2497e9a6f66daf278dada407c94bc0e2a33aaf79).
  
  * Pushed the example code for the WIFI -LAN -WIFI topology titled as `ledbat-triangular-topology.cc` in <b>3-TCP-LEDBAT_in_WiFi/scratch/TCP-Ledbat-Evaluation/</b> under `exhaustive_evaluation_ledbat` branch here is the [[Commit Link]](https://github.com/Awanit512/3-TCP-LEDBAT_in_WiFi/commit/df86810e1d9a3120b7119be869869af3096b00de).  
  
  * Finally Updated the readme.md  for the WIFI -LAN -WIFI topology titled as `ledbat-triangular-topology.cc` in <b>3-TCP-LEDBAT_in_WiFi/scratch/TCP-Ledbat-Evaluation/</b> under `exhaustive_evaluation_ledbat` branch here is the [[Commit Link]](https://github.com/Awanit512/3-TCP-LEDBAT_in_WiFi/commit/df86810e1d9a3120b7119be869869af3096b00de).  



***






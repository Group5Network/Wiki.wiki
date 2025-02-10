<p><strong>Initial Routing ideas:</strong></p>
<p><a href="https://www.notion.so/Hybrid-Routing-Algorithm-with-Stationary-Nodes-13f5c108f4b38071912bddd0cf653641?pvs=21"><strong>Hybrid Routing Algorithm with Stationary Nodes</strong></a></p>
<p><a href="https://www.notion.so/Directionality-Object-Detection-13f5c108f4b38095a2c7ee3b55536b7f?pvs=21">Directionality / Object Detection</a></p>
<p><a href="https://www.notion.so/Traffic-Aware-Adaptive-Routing-13f5c108f4b3801180bad2a549eba79d?pvs=21"><strong>Traffic-Aware Adaptive Routing</strong></a></p>
<p><a href="https://www.notion.so/Density-Based-Routing-13f5c108f4b380559f88d2703e745b40?pvs=21"><strong>Density-Based Routing</strong></a></p>
<p><a href="https://www.notion.so/Smart-Hop-Limit-Adjustment-1445c108f4b380acb1a3e8d6e3e0b765?pvs=21">Smart Hop-Limit Adjustment </a></p>
<p><a href="https://www.notion.so/Energy-Efficient-Routing-with-Duty-Cycle-Adaptation-1445c108f4b38056b0eefde9352a760a?pvs=21"><strong>Energy-Efficient Routing with Duty-Cycle Adaptation</strong></a></p>
<p><a href="https://www.notion.so/Routing-Caches-1445c108f4b38010845debec05b7fda4?pvs=21">Routing Caches</a></p>
<p><strong>Reliability-improving Routing changes:</strong></p>
<p>Smart Hop Limit Adjustment, Density-based routing and Directionality Algos do/should increase reliability as smart hop limit will allow the message to propagate further if signal to noise ration is low (farther from the source), so message should reach much further now. Density-based deals with if there are so many packets being sent that queues are full and can’t buffer them so they are ignored, so in a dense environment, they should increase reliability of a message as a node in some cases in the original algorithm can be completely ignored. Directionality Algos (not sure if it will increase it).</p>
<p>These algorithms are interesting but I think require too much changes, as they require a lot of computation, which the typical Meshtastic nodes can’t handle but still interesting read.</p>
<p><a href="https://www.notion.so/Common-Routing-For-WAMNs-Wide-Area-Mesh-Networks-18e5c108f4b380588d80c2422efbb3ba?pvs=21">Common Routing For WAMNs (Wide Area Mesh Networks)</a></p>
<p><a href="https://www.notion.so/Common-Alternatives-to-Managed-Flooding-specifically-18e5c108f4b380a78ab2ee1d46ed7e7a?pvs=21">Common Alternatives to Managed Flooding specifically</a></p>
<p>Couple of good algorithms from the link above:</p>
<ol>
<li>Probabilistic Flooding</li>
<li>Controlled Flooding</li>
<li>Epidemic Routing with Buffering</li>
</ol>
<p><strong>Shortlist of routing algorithms in the order we should try them:</strong></p>

Order | Algorithm | Why | Does it apply to reliability?
-- | -- | -- | --
1 | Smart-hop Limit | It is simple to implement and test out if we can successfully edit the routing algorithm. | Yes
2 | Probabilistic Flooding | It reduces congestion and is simple to implement, so it should increase reliability. | Should but in dense environments
3 | Epidemic Routing with Buffering | It keeps the messages in a buffer so when a new node join, it receives all the packets | Yes, as nodes frequently connect and disconnect so we can test this.
4. | Controlled Flooding | It only floods if the node thinks it will improve delivery chance (more complex telemetry data but still simple) so it reduces congestion very simply as well. | Should
5. | Density-based routing | This will be difficult algorithm to implement as this is the clustering one. But should definitely help in dense areas. | In dense areas only, yes.
6. | Directionality Algos | Will require either GPS or the user telling us on a map where the node is (thats unreliable anyways as the nodes can be mobile). Will also need to figure out the direction the antenna is pointing and compare it to the GPS data. | It should find more optimal paths if the exist and prioritise nodes with antennas in the right direction, reducing congestion but it wont increase reliability too much if only in rare cases.
7. | Stationary Nodes | More telemetry but will make the network more efficient. | No
8. | Traffic-aware | Deals with bursts better so makes the network more robust. | No, except in bursts situations.
9. | Energy Efficient Routing | Improves efficiency by adapting the network to battery level of the nodes. | No
10. | Routing Caches | Improves retransmission of packets amounts (reducing it) as the packets will be addressed to specific nodes if they still exist but there are complications here so it will be hard. | No


<p><strong>Cool metric for reliability:</strong></p>
<p>[<a href="https://arxiv.org/abs/1103.5957?%5D(https://arxiv.org/abs/1103.5957?utm_source=chatgpt.com)">https://arxiv.org/abs/1103.5957?](https://arxiv.org/abs/1103.5957?utm_source=chatgpt.com)</a></p>
<p>The <strong>Flooding Path Probability (FPP)</strong> metric measures the reliability of packet delivery in flooding-based routing. It calculates the end-to-end probability that a packet reaches its destination, assuming each node only rebroadcasts after hearing from all upstream neighbours. This ensures redundancy is captured in the model, making it particularly suited for broadcast applications such as emergency alerts and network-wide synchronisation. By explicitly modelling packet forwarding rather than relying on heuristics, FPP provides a mathematically grounded assessment of flooding reliability.</p>
<p>The <strong>Unicast Retransmission Flow (URF)</strong> metric evaluates reliability in unicast routing by considering the probability of successful packet delivery. It assumes a relay node retransmits a packet on its outgoing links until it either receives an acknowledgement or exhausts all options. This model closely reflects practical retransmission mechanisms in wireless networks, making it ideal for point-to-point communication such as VoIP or data streaming. The explicit formulation of URF enables a more precise understanding of reliability compared to conventional heuristic-based approaches.</p>
<p>A key advantage of these metrics is their foundation in explicit probability models rather than estimation-based heuristics. This makes them more accurate in assessing real-world network conditions.</p>
<p><a href="https://www.notion.so/Metrics-18f5c108f4b380cfb05de4c0ac3388bb?pvs=21">Metrics</a></p>
<p><strong>How we define reliability:</strong></p>
<p>Packet delivery.</p>
<p>If a node joins randomly / disconnects, how much we should include this ebcause this depends on people. But it is different from robustness.</p>
<p>Reliabiity→ performance under normal circumstances. More robustness → how crazy does this go. Whats normal meshtastic rate, what rate to decide or try every? Thats a lot of data so its a stretch. Plot it over availability, with simulation (three dimensional rate) how metrics change depending availability for each algorithm. Might have a paper for it. How to do that for real nodes. RSGB discounts if we were to increase licencing further, organisation ourselves.</p>
<p><strong>What do we want to test for:</strong></p>
<p><a href="https://www.notion.so/Testing-and-Evaluation-18f5c108f4b3809fbf09ffdec54fc1ae?pvs=21">Testing and Evaluation</a></p>
<p><strong>Managed-flooding assessment:</strong></p>
<p>Meshtastic uses Managed Flooding as its primary routing mechanism. This is a simple but robust approach where messages are broadcasted to all nearby nodes, and each node selectively rebroadcasts based on predefined rules (e.g., only forwarding if it's likely to improve delivery).</p>
<p><strong>Pros:</strong></p>
<ul>
<li>Simple and doesn’t require route maintenance.</li>
<li>Works well in sparse networks where paths are unreliable.</li>
<li>Good for intermittent connectivity.</li>
</ul>
<p><strong>Cons:</strong></p>
<ul>
<li>Can lead to unnecessary message duplication.</li>
<li>Increased congestion in dense networks.</li>
<li>No guaranteed delivery (best-effort basis).</li>
</ul>
<p><a href="https://www.notion.so/References-of-managed-flooding-18f5c108f4b38049843afe6e8e84a575?pvs=21">References of managed-flooding:</a></p>
<p><a href="https://www.notion.so/How-Meshtastic-Works-18f5c108f4b3808097dcca0a6a0cc5aa?pvs=21">How Meshtastic Works</a></p>
<p>Hardware Limitations:</p>
<p><a href="https://www.notion.so/Hardware-Limitations-18f5c108f4b38094bbf0d15de20a61da?pvs=21">Hardware Limitations</a></p>
<p><strong>Simulation things:</strong></p>
<p>(3 kinds of environments: dense, sparse and normal).</p>
<p>Can we get intermediate licence? We dont need it but wondering if school would offer it.</p>
<p><a href="https://www.nsnam.org/">https://www.nsnam.org/</a></p>
<!-- notionvc: c2036516-075a-4e19-b8c0-8c6ff3f773a9 -->**Initial Routing ideas:**

[**[Hybrid Routing Algorithm with Stationary Nodes](https://www.notion.so/Hybrid-Routing-Algorithm-with-Stationary-Nodes-13f5c108f4b38071912bddd0cf653641?pvs=21)**](https://www.notion.so/Hybrid-Routing-Algorithm-with-Stationary-Nodes-13f5c108f4b38071912bddd0cf653641?pvs=21)

[[Directionality / Object Detection](https://www.notion.so/Directionality-Object-Detection-13f5c108f4b38095a2c7ee3b55536b7f?pvs=21)](https://www.notion.so/Directionality-Object-Detection-13f5c108f4b38095a2c7ee3b55536b7f?pvs=21)

[**[Traffic-Aware Adaptive Routing](https://www.notion.so/Traffic-Aware-Adaptive-Routing-13f5c108f4b3801180bad2a549eba79d?pvs=21)**](https://www.notion.so/Traffic-Aware-Adaptive-Routing-13f5c108f4b3801180bad2a549eba79d?pvs=21)

[**[Density-Based Routing](https://www.notion.so/Density-Based-Routing-13f5c108f4b380559f88d2703e745b40?pvs=21)**](https://www.notion.so/Density-Based-Routing-13f5c108f4b380559f88d2703e745b40?pvs=21)

[[Smart Hop-Limit Adjustment ](https://www.notion.so/Smart-Hop-Limit-Adjustment-1445c108f4b380acb1a3e8d6e3e0b765?pvs=21)](https://www.notion.so/Smart-Hop-Limit-Adjustment-1445c108f4b380acb1a3e8d6e3e0b765?pvs=21)

[**[Energy-Efficient Routing with Duty-Cycle Adaptation](https://www.notion.so/Energy-Efficient-Routing-with-Duty-Cycle-Adaptation-1445c108f4b38056b0eefde9352a760a?pvs=21)**](https://www.notion.so/Energy-Efficient-Routing-with-Duty-Cycle-Adaptation-1445c108f4b38056b0eefde9352a760a?pvs=21)

[[Routing Caches](https://www.notion.so/Routing-Caches-1445c108f4b38010845debec05b7fda4?pvs=21)](https://www.notion.so/Routing-Caches-1445c108f4b38010845debec05b7fda4?pvs=21)

**Reliability-improving Routing changes:**

Smart Hop Limit Adjustment, Density-based routing and Directionality Algos do/should increase reliability as smart hop limit will allow the message to propagate further if signal to noise ration is low (farther from the source), so message should reach much further now. Density-based deals with if there are so many packets being sent that queues are full and can’t buffer them so they are ignored, so in a dense environment, they should increase reliability of a message as a node in some cases in the original algorithm can be completely ignored. Directionality Algos (not sure if it will increase it). 

These algorithms are interesting but I think require too much changes, as they require a lot of computation, which the typical Meshtastic nodes can’t handle but still interesting read. 

[[Common Routing For WAMNs (Wide Area Mesh Networks)](https://www.notion.so/Common-Routing-For-WAMNs-Wide-Area-Mesh-Networks-18e5c108f4b380588d80c2422efbb3ba?pvs=21)](https://www.notion.so/Common-Routing-For-WAMNs-Wide-Area-Mesh-Networks-18e5c108f4b380588d80c2422efbb3ba?pvs=21)

[[Common Alternatives to Managed Flooding specifically](https://www.notion.so/Common-Alternatives-to-Managed-Flooding-specifically-18e5c108f4b380a78ab2ee1d46ed7e7a?pvs=21)](https://www.notion.so/Common-Alternatives-to-Managed-Flooding-specifically-18e5c108f4b380a78ab2ee1d46ed7e7a?pvs=21)

Couple of good algorithms from the link above:

1. Probabilistic Flooding
2. Controlled Flooding
3. Epidemic Routing with Buffering

**Shortlist of routing algorithms in the order we should try them:**

| Order | Algorithm | Why | Does it apply to reliability? |
| --- | --- | --- | --- |
| 1 | Smart-hop Limit | It is simple to implement and test out if we can successfully edit the routing algorithm. | Yes |
| 2 | Probabilistic Flooding | It reduces congestion and is simple to implement, so it should increase reliability. | Should but in dense environments |
| 3 | Epidemic Routing with Buffering | It keeps the messages in a buffer so when a new node join, it receives all the packets | Yes, as nodes frequently connect and disconnect so we can test this.  |
| 4. | Controlled Flooding | It only floods if the node thinks it will improve delivery chance (more complex telemetry data but still simple) so it reduces congestion very simply as well.  | Should |
| 5.  | Density-based routing | This will be difficult algorithm to implement as this is the clustering one. But should definitely help in dense areas. | In dense areas only, yes.  |
| 6. | Directionality Algos | Will require either GPS or the user telling us on a map where the node is (thats unreliable anyways as the nodes can be mobile). Will also need to figure out the direction the antenna is pointing and compare it to the GPS data.  | It should find more optimal paths if the exist and prioritise nodes with antennas in the right direction, reducing congestion but it wont increase reliability too much if only in rare cases.  |
| 7.  | Stationary Nodes | More telemetry but will make the network more efficient. | No |
| 8.  | Traffic-aware | Deals with bursts better so makes the network more robust.  | No, except in bursts situations.  |
| 9. | Energy Efficient Routing | Improves efficiency by adapting the network to battery level of the nodes. | No |
| 10.  | Routing Caches | Improves retransmission of packets amounts (reducing it) as the packets will be addressed to specific nodes if they still exist but there are complications here so it will be hard.  | No |

**Cool metric for reliability:**

[[https://arxiv.org/abs/1103.5957?](https://arxiv.org/abs/1103.5957?utm_source=chatgpt.com)](https://arxiv.org/abs/1103.5957?%5D(https://arxiv.org/abs/1103.5957?utm_source=chatgpt.com))

The **Flooding Path Probability (FPP)** metric measures the reliability of packet delivery in flooding-based routing. It calculates the end-to-end probability that a packet reaches its destination, assuming each node only rebroadcasts after hearing from all upstream neighbours. This ensures redundancy is captured in the model, making it particularly suited for broadcast applications such as emergency alerts and network-wide synchronisation. By explicitly modelling packet forwarding rather than relying on heuristics, FPP provides a mathematically grounded assessment of flooding reliability.

The **Unicast Retransmission Flow (URF)** metric evaluates reliability in unicast routing by considering the probability of successful packet delivery. It assumes a relay node retransmits a packet on its outgoing links until it either receives an acknowledgement or exhausts all options. This model closely reflects practical retransmission mechanisms in wireless networks, making it ideal for point-to-point communication such as VoIP or data streaming. The explicit formulation of URF enables a more precise understanding of reliability compared to conventional heuristic-based approaches.

A key advantage of these metrics is their foundation in explicit probability models rather than estimation-based heuristics. This makes them more accurate in assessing real-world network conditions.

[[Metrics](https://www.notion.so/Metrics-18f5c108f4b380cfb05de4c0ac3388bb?pvs=21)](https://www.notion.so/Metrics-18f5c108f4b380cfb05de4c0ac3388bb?pvs=21)

**How we define reliability:**

Packet delivery.

If a node joins randomly / disconnects, how much we should include this ebcause this depends on people. But it is different from robustness. 

Reliabiity→ performance under normal circumstances. More robustness → how crazy does this go. Whats normal meshtastic rate, what rate to decide or try every? Thats a lot of data so its a stretch. Plot it over availability, with simulation (three dimensional rate) how metrics change depending availability for each algorithm. Might have a paper for it. How to do that for real nodes. RSGB discounts if we were to increase licencing further, organisation ourselves. 

**What do we want to test for:**

[[Testing and Evaluation](https://www.notion.so/Testing-and-Evaluation-18f5c108f4b3809fbf09ffdec54fc1ae?pvs=21)](https://www.notion.so/Testing-and-Evaluation-18f5c108f4b3809fbf09ffdec54fc1ae?pvs=21)

**Managed-flooding assessment:** 

Meshtastic uses Managed Flooding as its primary routing mechanism. This is a simple but robust approach where messages are broadcasted to all nearby nodes, and each node selectively rebroadcasts based on predefined rules (e.g., only forwarding if it's likely to improve delivery).

**Pros:**

- Simple and doesn’t require route maintenance.
- Works well in sparse networks where paths are unreliable.
- Good for intermittent connectivity.

**Cons:**

- Can lead to unnecessary message duplication.
- Increased congestion in dense networks.
- No guaranteed delivery (best-effort basis).

[[References of managed-flooding:](https://www.notion.so/References-of-managed-flooding-18f5c108f4b38049843afe6e8e84a575?pvs=21)](https://www.notion.so/References-of-managed-flooding-18f5c108f4b38049843afe6e8e84a575?pvs=21)

[[How Meshtastic Works](https://www.notion.so/How-Meshtastic-Works-18f5c108f4b3808097dcca0a6a0cc5aa?pvs=21)](https://www.notion.so/How-Meshtastic-Works-18f5c108f4b3808097dcca0a6a0cc5aa?pvs=21)

[Hardware Limitations](https://www.notion.so/Hardware-Limitations-18f5c108f4b38094bbf0d15de20a61da?pvs=21):

[Hardware Limitations](https://www.notion.so/Hardware-Limitations-18f5c108f4b38094bbf0d15de20a61da?pvs=21)

**Simulation things:**

(3 kinds of environments: dense, sparse and normal). 

Can we get intermediate licence? We dont need it but wondering if school would offer it. 

https://www.nsnam.org/
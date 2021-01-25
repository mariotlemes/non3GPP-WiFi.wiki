## Tests

### 1) Check creation of the rules in UPF

#### 1.1) PDR
```bash
sudo ip netns exec UPFns ~/libgtp5gnl/tools/gtp5g-tunnel list pdr
```
<p align="center">
    <img src="figs/pdr.png"/> 
</p>

#### 1.2) FAR
```bash
sudo ip netns exec UPFns ~/libgtp5gnl/tools/gtp5g-tunnel list far
```
<p align="center">
    <img src="figs/far.png"/> 
</p>

### 2) Check associations between UE and N3IWF

#### 2.1) XFRM policy

```bash
# To view XFRM policy
sudo ip netns exec UEns ip xfrm policy 
```
<p align="center">
    <img src="figs/policy.png"/> 
</p>

#### 2.2) XFRM state

```bash
# To view XFRM state
sudo ip netns exec UEns ip xfrm state 
```
<p align="center">
    <img src="figs/state.png"/> 
</p>

### 3) Check connectivity between UE and UPF

#### 3.1) Ping to 60.60.0.101

```bash
# Starting monitoring tools for each interface at path between UE and UPF
sudo ip netns exec UEns wireshark -kni ipsec0 & 
sudo ip netns exec UEns wireshark -kni gretun0 &
sudo ip netns exec UEns wireshark -kni wlan1 &
sudo ip netns exec APns wireshark -kni wlan0 &
sudo ip netns exec APns wireshark -kni veth3 &
sudo wireshark -kni veth2 &
sudo wireshark -kni veth0 &
sudo ip netns exec UPFns wireshark -kni any &
```

Then, to do a ping test:

```bash
sudo ip netns exec UEns ping -c 1 60.60.0.101
```

The output of ping test:

<p align="center">
    <img src="figs/ping-test-ue-upf.png"/> 
</p>

You can observe the ICMP packets at all interfaces between UE and UPF. We provided the [pcapng files](https://github.com/mariotlemes/non-3GPP-WiFi/blob/master/captures/ping-test-ue-upf.zip) for in-depth analysis. 


#### 3.2) Traceroute analysis

To do a traceroute between UE and UPF:

```bash
sudo ip netns exec UEns traceroute 60.60.0.101
```

<p align="center">
    <img src="figs/traceroute-ue-upf.png"/> 
</p>

UE and UPF are one hop of distance due to the GRE (Generic Routing Encapsulation) tunnel.

### 4) Check conectivity between UE and Internet

#### 4.1) Ping to 8.8.8.8

You also can ping the Internet (8.8.8.8):

```bash
sudo ip netns exec UEns ping -c 1 8.8.8.8
```

The output of ping test:

<p align="center">
    <img src="figs/ping-ue-internet.png"/> 
</p>


#### 4.2) Traceroute analysis

To do a traceroute between UE and Internet:

```bash
sudo ip netns exec UEns traceroute 8.8.8.8
```

<p align="center">
    <img src="figs/traceroute-ue-internet.png"/> 
</p>

From now, you can see that the traffic from UE to Internet goes through the UPF.


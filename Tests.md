### Check creation of the rules in UPF

#### PDR
```bash
sudo ip netns exec UPFns ~/libgtp5gnl/tools/gtp5g-tunnel list pdr
```
![pdr](https://github.com/mariotlemes/non3GPP-WiFi/blob/master/figs/pdr.png)

#### FAR
```bash
sudo ip netns exec UPFns ~/libgtp5gnl/tools/gtp5g-tunnel list far
```

![far](https://github.com/mariotlemes/non3GPP-WiFi/blob/master/figs/far.png)

### Check associations between UE and N3IWF

#### XFRM policy

```bash
# To view XFRM policy
sudo ip netns exec UEns ip xfrm policy 
```
![xfrm policy](https://github.com/mariotlemes/non3GPP-WiFi/blob/master/figs/policy.png)

#### XFRM state

```bash
# To view XFRM state
sudo ip netns exec UEns ip xfrm state 
```
![xfrm state](https://github.com/mariotlemes/non3GPP-WiFi/blob/master/figs/state.png)

### Check connectivity between UE and UPF

#### Ping to 60.60.0.101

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

![ping test ue to upf](https://github.com/mariotlemes/non3GPP-WiFi/blob/master/figs/ping-test-ue-upf.png)

You can observe the ICMP packets at all interfaces between UE and UPF. We provided the [pcapng files](https://github.com/mariotlemes/non3GPP-WiFi/raw/master/captures/ping-test-ue-to-upf.zip) for in-depth analysis. 

#### Traceroute analysis

To do a traceroute between UE and UPF:

```bash
sudo ip netns exec UEns traceroute 60.60.0.101
```

![traceroute ue to upf](https://github.com/mariotlemes/non3GPP-WiFi/blob/master/figs/traceroute-ue-upf.png)

UE and UPF are one hop of distance due to the GRE (Generic Routing Encapsulation) tunnel.

### Check conectivity between UE and Internet

#### Ping to 8.8.8.8

You also can ping the Internet (8.8.8.8):

```bash
sudo ip netns exec UEns ping -c 1 8.8.8.8
```

The output of ping test:

![ping test ue to internet](https://github.com/mariotlemes/non3GPP-WiFi/blob/master/figs/ping-ue-internet.png)

#### Traceroute analysis

To do a traceroute between UE and Internet:

```bash
sudo ip netns exec UEns traceroute 8.8.8.8
```
![traceroute ue to internet](https://github.com/mariotlemes/non3GPP-WiFi/blob/master/figs/traceroute-ue-internet.png)

From now, you can see that the traffic from UE to Internet goes through the UPF.
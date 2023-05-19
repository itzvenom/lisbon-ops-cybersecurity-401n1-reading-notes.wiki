**Article Analysed: ** [The Pros and Cons of Network Intrusion Detection Systems](https://blog.rapid7.com/2017/01/11/the-pros-cons-of-intrusion-detection-systems/)

## List 2 differences between firewalls and an IDS?

![https://www.paloaltonetworks.com/content/dam/pan/en_US/images/cyberpedia/what-is-an-ids.png?imwidth=480](https://www.paloaltonetworks.com/content/dam/pan/en_US/images/cyberpedia/what-is-an-ids.png?imwidth=480)
_Source:Paloaltonetworks.com_

Firewalls focus on blocking malicious traffic while an IDS focuses on detecting potential threats and notifying administrators.
"While a firewall is there to keep out malicious attacks, an IDS is there to detect whether someone or something is trying up to suspicious or nefarious activity."
Firewalls block traffic based on ports and IP addresses while an IDS can examine the content of network packets "They Can Be Tuned to Specific Content in Network Packets"

## Under what circumstances would you choose a network-based IDS over a host-based IDS?

![https://cdn.comparitech.com/wp-content/uploads/2019/02/NIDS-vs-HIDS.jpg](https://cdn.comparitech.com/wp-content/uploads/2019/02/NIDS-vs-HIDS.jpg)
_Source: comparitech.com_

The article states that "Network-based sensors have a quicker response than host-based sensors and they are also easier to implement. An NIDS doesn’t need to alter the existing infrastructure and they monitor everything on a network segment, regardless of the target host’s operating system." This suggests choosing an NIDS when quicker response time and ease of implementation are priorities.

In summary, an NIDS is generally preferred when you prioritize things like faster threat detection, ease of deployment, lower management overhead and broader network monitoring coverage. An HIDS can provide host-level details that an NIDS misses, so they often complement each other in a complete intrusion detection strategy.

## Name 3 major drawbacks of a NIDS?

NIDS have several drawbacks. They cannot inspect encrypted traffic meaning threats within encrypted packets can bypass the NIDS. As more traffic uses encryption, this becomes a bigger concern.

They are vulnerable to spoofing attacks since they rely on IP addresses. Attackers can fake IP addresses, complicating threat identification.

They have high false positive rates, producing many incorrect threat alerts that overwhelm analysts. This means analysts must spend significant time filtering out false positives to find real threats. They require complex configurations tuned by experts. Improper setup can lead to missed threats or even more false positives.

## Things I want to know more about
# Troubleshooting

| Symptom | Likely cause | What to check |
|---|---|---|
| PC0 cannot ping 8.8.8.10 | Default route is not there | `show ip route` on Router0 has `S*  0.0.0.0/0 via 200.1.1.2` |
| Ping to 200.1.1.2 fails | Serial link is down | `show ip interface brief`; Router0 Se0/0/0 has `clock rate 2000000` and the DCE end of the cable |
| `show ip nat translations` is empty | Inside and outside are swapped | Gi0/0 must have `ip nat inside` and Se0/0/0 must have `ip nat outside` |
| The static line is not shown | Mapping command differs | `show running-config \| include nat` contains `ip nat inside source static 10.0.0.10 200.1.1.10` |
| Request is sent but no reply returns | Router1 cannot reach 10.0.0.0/24 | `show ip route` on Router1 has `10.0.0.0/24 via 200.1.1.1` |
| Server0 does not answer | Server address or gateway | Server0 is 8.8.8.10, mask 255.255.255.0, gateway 8.8.8.1 |

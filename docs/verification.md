# Verification Guide

Run these checks in order.

## 1. Reach the outside from PC0

On **PC0**, open **Desktop > Command Prompt**:

```text
C:\> ping 8.8.8.10
```

Replies mean the packet left through Router0, was translated, and came back.

## 2. Read the translation table

On **Router0**, right after the ping:

```text
Router# show ip nat translations
```

You should see the permanent static line, plus the active ping entry:

```text
Pro  Inside global   Inside local   Outside local   Outside global
---  200.1.1.10      10.0.0.10      ---             ---
icmp 200.1.1.10:1    10.0.0.10:1    8.8.8.10:1      8.8.8.10:1
```

The inside global column holds the public address and the inside local column holds the private one.

## 3. Check the NAT interfaces

```text
Router# show ip nat statistics
```

The output lists `GigabitEthernet0/0` as inside, `Serial0/0/0` as outside, and the number of translations and hits.

## 4. Test the other direction

On **Server0**, open **Desktop > Command Prompt**:

```text
C:\> ping 200.1.1.10
```

Replies come from PC0. Server0 only knows the public address, and Router0 delivers the packet to 10.0.0.10.

## 5. Test routing

From **PC0** and **PC1**:

```text
C:\> ping 10.0.0.1
C:\> ping 200.1.1.2
```

Replies to both mean the inside network can reach Router1.

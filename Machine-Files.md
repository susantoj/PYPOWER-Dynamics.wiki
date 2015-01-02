Machine files (*.mach by default) define a synchronous machine and its parameters, for example:

    # Test machine parameters
    
    ID = GEN1
    GEN_NO = 1
    
    Ra = 0.0
    Xd = 2.29
    Xq = 2.18
    Xdp = 0.25
    Xqp = 0.25
    Xdpp = 0.18
    Xqpp = 0.18
    Td0p = 13.1979
    Tq0p = 3.2423
    Td0pp = 0.0394
    Tq0pp = 0.1157
    H = 5.8

The parameter definitions are as follows:
* **ID**: is the unique identifier for the machine, e.g. GEN1
* **GEN_NO**: is the associated generator number in the PYPOWER load flow case. Note that generators are numbered according to their array position in PYPOWER and not their associated bus number.
* **Ra**: is the armature resistance (pu on 100MVA base)
* **Xd**: is the d-axis synchronous reactance (pu on 100MVA base)
* **Xq**: is the q-axis synchronous reactance (pu on 100MVA base)
* **Xdp**: is the d-axis transient reactance (pu on 100MVA base)
* **Xqp**: is the q-axis transient reactance (pu on 100MVA base)
* **Xdpp**: is the d-axis subtransient reactance (pu on 100MVA base)
* **Xqpp**: is the q-axis subtransient reactance (pu on 100MVA base)
* **Td0p**: is the d-axis transient open loop time constant (s)
* **Tq0p**: is the q-axis transient open loop time constant (s)
* **Td0p**: is the d-axis subtransient open loop time constant (s)
* **Tq0p**: is the q-axis subtransient open loop time constant (s)
* **H**: is the machine inertia

Hashes (#) are comments, but the parser only recognises comments if the hash is at the start of the line, i.e.

    # This is a valid comment

But in-line commenting does not work, i.e.

    Ra = 0.1   # This comment will not work
Controller files (*.dyn by default) are text files that are used to define a dynamic model for a controller, e.g. AVR, governor, etc. A controller file has three main parts:

1. A header that has the unique ID of the controller
2. A controller definition with the dynamic equations of the controller model
3. A definition of the initial conditions for the model

An example of a controller file is as follows:

    # Test AVR Model
    
    ID = AVR1
    
    #########################
    # Controller Definition #
    #########################
    
    Vref = REF()
    Vt = INPUT(Vt,GEN1)
    N3 = SUM(Vref,-Vt)
    N4 = LDLAG(N3,1,10)
    N5 = LAG(N4,100,0.1)
    Vfd = OUTPUT(N5,GEN1)
    
    ##################
    # Initialisation #
    ##################
    INIT
    SIGNAL = N5 = MULT(Vfd,1)
    SIGNAL = N4 = MULT(Vfd,0.01)
    SIGNAL = Vref = SUM(Vt,N4)
    STATE = N5 = MULT(Vfd,0.01)
    STATE = N4 = MULT(Vfd,0.01)

## Header Section

The header simply has the unique identifier for the model, e.g. AVR1

    ID = AVR1

## Controller Definition Section

The controller definition section is used to describe the dynamic model equations for the controller. The general syntax for the model equations is as follows:

    Signal_Name = Function (parameters)

* **Signal_Name** is the name of the signal output of the block
* **Function** is a standard function block, e.g. SUM for summing junctions, LAG for lag blocks, LDLAG for lead lag blocks, INPUT / OUTPUT for input and output signals respectively etc

For example, consider the controller definition code below:

    Vref = REF()
    Vt = INPUT(Vt,GEN1)
    N3 = SUM(Vref,-Vt)
    N4 = LDLAG(N3,1,10)
    N5 = LAG(N4,100,0.1)
    Vfd = OUTPUT(N5,GEN1)

This code represents a simple AVR with a voltage input "Vt" from GEN1, a summing junction that takes a voltage reference and subtracts the voltage input (N3), a lead-lag block (N4) and finally a lag block (N5). The output of the controller is to be interfaced with the signal "Vfd" on GEN1. 

Note that PYPOWER-Dynamics can support multiple inputs and outputs from a controller definition.

## Initialisation Section

The initialisation section is used to define the initial conditions for signals and state variables in the model and always starts with an `INIT` tag. The general syntax for the initialisation equations is as follows:

    Variable_Type = Variable_Name = Function (parameters)

* **Variable_Type** is either SIGNAL or STATE to represent the initialisation of a signal or state variable
* **Variable_Name** is the signal or state variable name
* **Function** is a standard function block, e.g. SUM for summing junctions, MULT for multipliers, etc

For example, consider the initialisation code below:

    INIT
    SIGNAL = N5 = MULT(Vfd,1)
    SIGNAL = N4 = MULT(Vfd,0.01)
    SIGNAL = Vref = SUM(Vt,N4)
    STATE = N5 = MULT(Vfd,0.01)
    STATE = N4 = MULT(Vfd,0.01)

The signal N4 is initialised by Vfd * 0.01, as is the state variables for N4 and N5 (state variables associated with the lead-lag and lag blocks respectively). Similarly, the signal N5 is initialised by Vfd * 1 and the reference signal Vref is initialised by Vt + N4.

## Comments

Hashes (#) are comments, but the parser only recognises comments if the hash is at the start of the line, i.e.

    # This is a valid comment

But in-line commenting does not work, i.e.

    N3 = SUM(Vref,-Vt)   # This comment will not work
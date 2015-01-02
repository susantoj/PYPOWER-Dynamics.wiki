Controller files (*.dyn by default) are text files that are used to define a dynamic model for a controller, e.g. AVR, governor, etc. A controller file has three main parts:

1. A header that has the unique ID of the controller
2. A model definition with the dynamic equations of the controller
3. A definition of the initial conditions for the model

An example of a controller file is as follows:

    # Test AVR
    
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

TBA

## Controller Definition Section

TBA

## Initialisation Section

TBA

## Comments

Hashes (#) are comments, but the parser only recognises comments if the hash is at the start of the line, i.e.

    # This is a valid comment

But in-line commenting does not work, i.e.

    Ra = 0.1   # This comment will not work
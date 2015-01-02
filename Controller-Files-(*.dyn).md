Controller files (*.dyn by default) are text files that are used to define a dynamic model for a controller.

Hashes (#) are comments, but the parser only recognises comments if the hash is at the start of the line, i.e.

    # This is a valid comment

But in-line commenting does not work, i.e.

    Ra = 0.1   # This comment will not work
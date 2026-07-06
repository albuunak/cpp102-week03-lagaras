flowchart TD
    START([START])
    INPUTL[/Enter lenght of one side/]
    PROCESS[ Parameter = 4 * lenght of one side]
    OUTPUT[/ Parameter/]
    END([END])

    START --> INPUTL
    INPUTL --> PROCESS
    PROCESS --> OUTPUT
    OUTPUT --> END
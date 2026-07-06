flowchart TD
    START([START])
    INPUTL[/Enter Rate/]
    INPUTW[/Enter Distance /]
    PROCESS[ Fare = Rate * Distance ]
    OUTPUT[/ Fare/]
    END([END])

    START --> INPUTL
    INPUTL --> INPUTW
    INPUTW --> PROCESS
    PROCESS --> OUTPUT
    OUTPUT --> END
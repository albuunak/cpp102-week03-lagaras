flowchart TD
    START([START])
    INPUTL[/Enter Rows/]
    INPUTW[/Enter Columns/]
    PROCESS[Total seat = Rows * columns]
    OUTPUT[/Total seat/]
    END([END])

    START --> INPUTL
    INPUTL --> INPUTW
    INPUTW --> PROCESS
    PROCESS --> OUTPUT
    OUTPUT --> END
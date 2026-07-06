flowchart TD
    START([Start])

    INPUT1[/Enter Exam Score 1 (E1)/]
    INPUT2[/Enter Exam Score 2 (E2)/]
    INPUT3[/Enter Exam Score 3 (E3)/]

    PROCESS["Average = (E1 + E2 + E3) / 3"]

    OUTPUT[/Display Average/]

    END([End])

    START --> INPUT1
    INPUT1 --> INPUT2
    INPUT2 --> INPUT3
    INPUT3 --> PROCESS
    PROCESS --> OUTPUT
    OUTPUT --> END

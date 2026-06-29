flowchart TD
A([START]) --> B[/INPUT NUMBER/]
B --> C[IS NUMBER MOD 2=0?]
C --> YES --> D[/Display Even/]
C --> NO --> E[/Display Odd/]
D --> F([END])
E --> F
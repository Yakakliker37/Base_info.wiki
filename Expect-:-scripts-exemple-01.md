Pour utiliser Expect faire 2 scripts : 

**Exemple : **


**Script01.sh**


`#!/bin/bash`

`echo "What is your name?"`

`read ANSWER`

`echo "How many dogs you have?"`

`read ANSWER`

`echo "How many cats you have?"`

`read ANSWER`


**Script02.sh**


`#!/usr/bin/expect`

`spawn ./Script01.sh`

`expect -exact "What is your name?\r"`

`send -- "Sam\r"`

`expect -exact "How many dogs you have?\r"`

`send -- "2\r"`

`expect -exact "How many cats you have?\r"`

`send -- "2\r"`

`expect eof`


On lance ./Script02.sh



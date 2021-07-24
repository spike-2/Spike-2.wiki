**Created by:** Brandon Ingli

## `$enigma`
`$enigma [message] [r1] [r1o] [r2] [r2o] [r3] [r3o] [ref]`

Encode or decode a message using Spike's enigma machine.

Parameter|Details|Default
---|---|---
message | String to encode/decode | (Required; no default)
r1 | Name of rotor to use in rightmost position | `I`
r1o | Starting offset for rightmost rotor, 0<=x<=25 | `0`
r2 | Name of rotor to use in center position | `II`
r2o | Starting offset for center rotor, 0<=x<=25 | `0`
r3 | Name of rotor to use in leftmost position | `III`
r3o | Starting offset for leftmost rotor, 0<=x<=25 | `0`
ref | Name of reflector to use | `B`

Rotor Names: I, II, III, IV, V
Reflector Names: A, B, C

Note: This enigma may have the rotors in reverse order when compared to other enigma machines.
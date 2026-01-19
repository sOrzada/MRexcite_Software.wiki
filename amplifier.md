The MRexcite amplifiers are 2 kW RF amplifiers for 297 MHz (1H).

## Features

The amplifiers have two different modes ("state") of operation

* High power mode:
    * 2000 Wpeak (315V)
    * ~35% maximum duty cycle
    * intended for sequences that need high pulse amplitude
* Low power mode:
    * 280 Wpeak (118V)
    * 100% maximum duty cyle
    * intended for high duty cycle sequences, such as CEST

The state of the amplifiers is controlled via the [modulators](modulators) The state can be set within a [shim file](shim-file). At the moment, the modulator of channel 1 sets the states of ALL channels. Switching between different states takes ~1µs and can therefore be done within a sequence or even within a single pulse.

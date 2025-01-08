PSU device selected: RSP-500-24RS, 24V dc, 21A, 504W
PSU remote switching requires completion of a circuit with a 4->10V 

<img width="864" alt="image" src="https://github.com/user-attachments/assets/90a3f345-656c-47be-aca5-06918d461e9c" />

This is the opposite requirement for the duet PS_On pin: 

The Power_On pin of the 24PIN ATX Power connector carries a control signal that is [pulled up](https://en.wikipedia.org/wiki/Pull-up_resistor) to +5 V by the PSU and must be driven low to turn on the PSU.

So we need to reverse the logic of the PS_On pin of the duet.  We can do this with PNP transistor.

To support the 5V hardware while the HV supply is off, this is the proposed device: https://www.digikey.com.br/en/products/detail/mean-well-usa-inc/irm-60-5/7704692
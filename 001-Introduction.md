### Why LCC

When constructing a model railway layout, particularly one larger than 8 feet by 4 feet (2.4384 m by 1.2192 m), you might find that the complexity of accessories, such as turnouts, signals, block detection, or spot detection, increases significantly. This complexity often leads to a tangled mess of wiring beneath the baseboard. Adding mimic panels for control can further exacerbate the situation, making it essential to find a more efficient way to manage the wiring and controls.

To address these challenges, you might consider a two-wire bus system, which can simplify the wiring and reduce clutter. There are many commercial products available that can meet this need, but they can be quite costly, especially for large layouts. An alternative approach is to use Arduino microcontrollers and similar devices, which offer flexibility and cost savings. However, using Arduinos requires some familiarity with C/C++ programming. Thankfully, there are existing libraries and sample sketches to help you get started.

One recommended protocol for model railway control is Layout Command Control (LCC), an open-source project endorsed by the NMRA (National Model Railroad Association). LCC is well-documented, and there are ready-made kits available from various manufacturers. Nevertheless, I want to explore using off-the-shelf components wherever possible to keep costs down.

To integrate LCC into your layout, you'll need a USB interface to connect to the CAN bus, which is the underlying communication backbone. You'll also need software like JMRI to configure the modules and manage your layout. In upcoming sections, I'll explain my choice of components and provide guidance on how to use them to build a functional and cost-effective model railway control system.

### Why JMRI

### Why Arduino Nano's
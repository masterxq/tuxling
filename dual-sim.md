# Dual SIM

## Why an extension is needed

Most phones sold today take two SIM cards and keep both active at the same time. People use this every day:

- calls on the personal number, mobile data on a cheaper data-only SIM
- a work number and a private number, both reachable
- abroad, a local data SIM while the home number still takes calls and SMS

The usual Linux phone stack is not built for this. ModemManager treats a modem with two SIM slots as one modem
object. Only the SIM in the primary slot is active, and switching to the other slot re-registers the modem, which
interrupts calls. Plasma Mobile and its apps also used only the first modem. A dialler or messaging app could not
choose a SIM: calls to the second number never arrived, SMS that came in on it were not stored, and the status bar
showed only one signal.

To use a phone like this every day, both SIMs need to stay registered, with one SIM for calls and SMS and a
separate SIM for data.

## Architecture

![Dual SIM: standard ModemManager vs. lisbon](dual-sim.png)

## Our solution

The modem of the Moto G60s (lisbon) has only one AT channel. Our modem service `lisbon-mdinit` runs the kernel's
27.010 multiplexer (n_gsm) on that channel and opens a separate set of channels for each SIM, the same way the stock
software does. udev hands the channels of each SIM to ModemManager as a separate device. The result is one modem
object per SIM, and both SIMs stay registered.

The ModemManager plugin `mtk-eccci` coordinates what the two modem objects share. Radio commands from both objects go
through one queue, and only the data SIM is allowed to send packet data. The network channels and the network
devices (`ccmni*`) belong to the data SIM. A small system service, `lisbon-modem`, does the rest:

- assigns the roles (SIM for calls and SMS, SIM for data)
- switches the data SIM
- handles a SIM card that is inserted or removed
- binds the NetworkManager profiles to their SIM

On the user interface side, these are the patches in [pocket-debs](https://github.com/masterxq/pocket-debs):

- the cellular library of plasma-nm follows every modem and knows which one carries data
- the status bar shows a signal for each SIM
- the dialler and the messaging app choose the SIM for each call or message
- the settings offer one choice for the data SIM and one for calls and SMS

SIM icons and the default SIM are kept in one shared file, so all apps show them the same way.

## State

Works very well and is well tested in daily use: both SIMs registered, calls and SMS on both, data on the data SIM,
switching the data SIM from the settings. Inserting or removing a card while the phone is running has not been
tested on the device yet.

It still needs cleanup, including the architecture:

- switching the data SIM or a card change restarts ModemManager, so calls and SMS stop for up to a minute
- the services talk to each other through files instead of proper interfaces
- several components adjust the NetworkManager profiles
- the shared SIM identity code is copied into three apps

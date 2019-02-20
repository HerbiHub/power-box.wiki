Version 0.1.0

# Device Protocol

## Scratch Pad & Ideas

What if we embedded a version of commands into each string?

eg: `<DEST>,<SOURCE>,1,...` would mean version 1 of the command spec. Devices could ignore command version they do not understand, and fall-back to older versions.

What if commands were numbered by the master to allow out of order responses? EG:

`<DEST>,<SOURCE>,ACK,<PREV_CRC?/COMMAND_NUM?>,CRC\n`

Responding to every directed command should result in detection of missed commands. Resending commands will be safe given our state machine nature.

## Timeouts

If a slave goes more than 10 seconds without a command, it shall return to Reset Mode and wait communication from the master.



## Modes



### Reset

Most basic communication mode. Slow baud rate, wait for orders from Master.



### Address Echo

Wait a psudo-random amount of time, and echo it's own address on it's current baud (generally minimum).



### Active

Increase Baud to setting given by host (or closest it can reach).



## Data Types



### Address

This is a work in progress!

4 characters representing the address of a given device. Letters and numbers are valid in the address. Special characters may be used in some circumstances.

Good Examples:

  * 1234
  * A43F
  * ZZZZ

Bad Examples:

  * 12345 (5 Characters long)
  * AF&A (& is not a valid character)
  * ZZZZ



#### Address Special Cases

There are a few special case addresses.

**Master Host**: 0000

While a host will have a valid address, 0000 is always the host on a given network.

**All Devices**: ****

All devices on the network will listen to and follow this command. Often no response is given (lest chaos begin!)

**No Device**: ----

No device should listen to this command. Used as a NOOP or a test.



## Commands

### Quick Summary

    * Factory Reset
    * Get/Say Firmware Version
    * Get/Say Profile (Give add settings)
    * Get/Set/Say/Clear Address
    * Get/Set/Say/Clear Baud Rate
    * Get/Set/Say/Clear Config Value
    * Get/Set/Say/Clear Dimmer Value
    * Get/Set/Say/Clear Ident Channel (Channel switches from 0-100 every 1 second)
    * Get/Set/Say/Clear RTC Value
    * Get/Set/Say/Clear Switch Setting
    * Ident (Blink to find)
    * Keep Alive (Do nothing, respond)
    * NOOP (Do nothing, do not respond)
    * Reset
    * Status Code (ACK,NACK,ERROR,etc)

### TODO

    * Factory Reset
    * Get/Say Firmware Version
    * Get/Say Profile (Give add settings)
    * Get/Set/Say/Clear Address
    * Get/Set/Say/Clear Config Value
    * Get/Set/Say/Clear Ident Channel (Channel switches from 0-100 every 1 second)
    * Ident (Blink to find)
    * Keep Alive (Do nothing, respond)
    * NOOP (Do nothing, do not respond)
    * Reset


### Basic Structure

Each command (from Master>Slave, or Slave>Master) will follow a basic overall structure.

`<VERSION>,<DEST>,<SOURCE>,<COMMAND>,<VERB>,<ARGUMENTS...>,<CRC>\n`

**<VERSION>**: Version of command defition in use (Hex number).

**<DEST>**: The destination address on the bus. Slaves not matching this will ignore the command.

**<SOURCE>**: Source of the command, used by the MAster to confirm who dispatched the command.

**<COMMAND>**: String indicating what command is being issued.

**<VERB>**: (Optional) Subcommand (eg: SET, CLEAR, GET, SAY...).

**<ARGUMENTS...>**: (Optional) Series of comma seperated arguments defined by each command.

**<CRC>**: ASCII hex of the CRC checksum of the preceding string (Including `,` characters!). If incorrect, the command is ignored.

**\n**: All commands are terminated by a \n. A timeout can occur if a command is missing this \n



### Status Code

Used to acknowledge a command as recieved. Will embed the status of the response.

This command is only used when a logical "SAY" verb, or other response. Some commands do not result in *any* response.

#### Command

`1,<DEST>,<SOURCE>,STATUS,<STATUS_CODE>,<CRC_OLD>,<CRC>\n`

**1**: Version 1 of command protocol.

**<DEST>**: The destination address on the bus. Slaves not matching this will ignore the command.

**<SOURCE>**: Source of the command, used by the MAster to confirm who dispatched the command.

**STATUS**: Status noun, this message is a response to a previous command.

**<STATUS_CODE>**: Status code of the response. Can be varried. In general, these follow the http status code spec. 

    * 100: Continue. Ready for mode data. 
    * 200: OK (Generic response of success.
    * 400: Bad Request.
    * 401: Not Authorized.
    * 402: Payment required.
    * 404: Not Found.
    * 405: Not Allowed.
    * 418: I'm a Teapot.
    * 429: Too Many Requests.
    * 500: Internal Server Error.

**<CRC_OLD>**: CRC of the command this is a response to. 

**<CRC>**: Hex digit CRC of all preceding ASCII chars. Not listed in this example.

**\n**: Termination character.

#### Example

`1,MMMM,SSSS,STATUS,418,0x12345678,0xc1b92f5c\n`

#### Response

None (This is alread a response!)

#### Effect

Host may respond with other commands based on this success. 



### Set Baud Rate

#### Command

`1,<DEST>,<SOURCE>,BAUD,SET,<SETTING>,<CRC>\n`

**1**: Version 1 of command protocol.

**<DEST>**: The destination address on the bus. Slaves not matching this will ignore the command.

**<SOURCE>**: Source of the command, used by the MAster to confirm who dispatched the command.

**BAUD**: Command noun, Baud Rate.

**SET**: Command verb, set the Baud Rate.

**<SETTING>**: Baud rate setting (Given in whole numbered bps).

**<CRC>**: Hex digit CRC of all preceding ASCII chars. Not listed in this example.

**\n**: Termination character.

#### Example

`1,SSSS,MMMM,BAUD,SET,9600,0xd2c518e2\n`

#### Response

Status message with result of command.

#### Effect

Device changes in UART connection to match the Baud rate after responding with status message.



### Get Baud Rate

#### Command

`1,<DEST>,<SOURCE>,BAUD,GET,<CRC>\n`

**<DEST>**: The destination address on the bus. Slaves not matching this will ignore the command.

**<SOURCE>**: Source of the command, used by the MAster to confirm who dispatched the command.

**BAUD**: Command noun, Baud Rate.

**SET**: Command verb, get the Baud Rate.

**<CRC>**: Hex digit CRC of all preceding ASCII chars. Not listed in this example.

**\n**: Termination character.

#### Example

TBD

#### Response

Baud Say 

`1,<DEST>,<SOURCE>,BAUD,SAY,<BAUD>,<CRC>\n`

#### Effect

None.



### Set Dimmer Value

#### Command

`1,<DEST>,<SOURCE>,DIMMER,SET,<CHAN>,<SETTING>,<CRC>\n`

**<DEST>**: The destination address on the bus. Slaves not matching this will ignore the command.

**<SOURCE>**: Source of the command, used by the MAster to confirm who dispatched the command.

**DIMMER**: Command noun, Dimmer channel settings.

**SET**: Command verb, get the Baud Rate.

**<CHAN>**: Channel selection to apply dimmer value to.

**<SETTING>**: Single int (0-255) setting to set. Device will, in general, attempt to map 0-255 between settings available to it. Due to limitations of the end device, any given single increase/decrease to a setting may not result in behavior changes in the output.

**<<CRC>>**: Hex digit CRC of all preceding ASCII chars. Not listed in this example.

**\n**: Termination character.

#### Response

None

#### Effect

Device changes given dimmer value immediately.



### Get Dimmer Value

#### Command

`1,<DEST>,<SOURCE>,DIMMER,GET,<CHAN>,<CRC>\n`

**<DEST>**: The destination address on the bus. Slaves not matching this will ignore the command.

**<SOURCE>**: Source of the command, used by the MAster to confirm who dispatched the command.

**DIMMER**: Command to retrieve dimmer value from device channel.

**GET**: Command verb, get the dimmer setting.

**<CHAN>**: Single digit (0-9) channel selection to retrieve dimmer value from.

**<CRC>**: Hex digit CRC of all preceding ASCII chars. Not listed in this example.

**\n**: Termination character.

#### Example

#### Response

#### Effect



### Set Switch Value

`1,<DEST>,<SOURCE>,SWITCH,SET,<CHAN>,<SETTING>,<CRC>\n`

**<DEST>**: The destination address on the bus. Slaves not matching this will ignore the command.

**<SOURCE>**: Source of the command, used by the MAster to confirm who dispatched the command.

**SWITCH**: Command to set switch value on device channel.

**SET**: Command verb, set the swtich setting.

**<CHAN>**: Single digit (0-9) channel selection to apply switch value to.

**<SETTING>**: Single int (0,1) setting to set. 0 for off, 1 for on.

**<<CRC>>**: Hex digit CRC of all preceding ASCII chars. Not listed in this example.

**\n**: Termination character.

#### Example

#### Response

#### Effect



### Get Switch Value

`1,<DEST>,<SOURCE>,SWITCH,GET,<CHAN>,<CRC>\n`

**<DEST>**: The destination address on the bus. Slaves not matching this will ignore the command.

**<SOURCE>**: Source of the command, used by the MAster to confirm who dispatched the command.

**SWITCH?**: Command to retrieve switch value from device channel.

**<CHAN>**: Single digit (0-9) channel selection to retrieve switch value from.

**<CRC>**: Hex digit CRC of all preceding ASCII chars. Not listed in this example.

**\n**: Termination character.

#### Example

#### Response

#### Effect



### Set RTC

`1,<DEST>,<SOURCE>,RTC,SET,<YEAR>,<MONTH>,<DAY>,<HOUR>,<MINUTE>,<SECOND>,<MILLISECONDS>,<CRC>\n`

**<DEST>**: The destination address on the bus. Slaves not matching this will ignore the command.

**<SOURCE>**: Source of the command, used by the MAster to confirm who dispatched the command.

**RTC**: Command to set real time clock value.

**<YEAR>**: Current year (4 digits)

**<MONTH>**: Current month (2 digits)

**<DAY>**: Current day (2 digits)

**<HOUR>**: Current hour, in 24 hour time (2 digits)

**<MINUTE>**: Current minute (2 digits)

**<SECOND>**: Current second (2 digits)

**<MILLISECONDS>**: Current milliseconds (3 digits)

**<SETTING>**: Single int (0,1) setting to set. 0 for off, 1 for on.

**<<CRC>>**: Hex digit CRC of all preceding ASCII chars. Not listed in this example.

**\n**: Termination character.

#### Example

#### Response

#### Effect


### Get RTC Value

`1,<DEST>,<SOURCE>,RTC,GET,<CRC>\n`

**<DEST>**: The destination address on the bus. Slaves not matching this will ignore the command.

**<SOURCE>**: Source of the command, used by the MAster to confirm who dispatched the command.

**RTC?**: Command to retrieve current RTC values from device. **Note** Due to timing limitations, RTC values may not be very accurate. Expect milliseconds in particular to be useless.

**<CRC>**: Hex digit CRC of all preceding ASCII chars. Not listed in this example.

**\n**: Termination character.

#### Example

#### Response

#### Effect


### TITLE

#### Command

`1,<DEST>,<SOURCE>,,<CRC>\n`

**1**: Version 1 of command protocol.

**<DEST>**: The destination address on the bus. Slaves not matching this will ignore the command.

**<SOURCE>**: Source of the command, used by the MAster to confirm who dispatched the command.

**<CRC>**: Hex digit CRC of all preceding ASCII chars. Not listed in this example.

**\n**: Termination character.

#### Example

#### Response

#### Effect
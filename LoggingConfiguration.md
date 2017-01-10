Logging in preCICE is based on [boost.log](http://www.boost.org/doc/libs/1_61_0/libs/log/doc/html/index.html) and uses the XML configuration file:

```
  <log enabled="true">
    <sink type="stream" output="stdout" format="Hallo %Message%" filter="%Severity% > debug"  enabled="true" />
    <sink type="file" output="debug.log" filter="" enabled="false" />
  </log>
```
This configures two sinks, the first one logs to stdout, uses a somehow absurd logging format and filters, so that the messages with a severity higher then debug are printed. The other, disabled one, uses an empty filter, thus printing all messages and writes them to a file. Beware, because of trace messages this file might become huge.

```<log>``` has one attribute
* ```enabled``` can be used to completely disable logging. It defaults to ```true```.

Each sink has these attributes:
* ```type``` can be ```stream``` or ```file```
* ```output``` can be ```stdout``` or ```stdin``` if ```type=stream``` or a filename if ```type=file```
* ```format``` is some boost.log [format string](http://www.boost.org/doc/libs/1_61_0/libs/log/doc/html/log/detailed/utilities.html#log.detailed.utilities.setup.filter_formatter).
* ```filter``` is a boost.log [filter string](http://www.boost.org/doc/libs/1_61_0/libs/log/doc/html/log/detailed/utilities.html#log.detailed.utilities.setup.filter_formatter). The default filter string is ```%Severity% > debug```
* ```enabled``` is a boolean value. It can be one of ```0, 1, yes, no, true, false``` Note that if all sinks are disabled, the default sink is used. Use ```<log enabled="false">``` to completely disable logging.

The ```<log>``` tag is optional. If it is ommitted, default values are used.
```type``` and ```output``` are mandatory, all others attributes are optional.
Some more examples can be found in the file ```src/logging/log.conf.example```

```binprecice``` has been enhanced by an additional positional argument, so that log configuration can also be put in a seperate file, see the beforementioned ```log.conf```

## Examples
* All info messages, except for module ```precice::mapping::PetRadialBasisFctMapping``` for which also trace is printed:
```
Filter = (%Severity% > debug) or (%Severity% >= trace and %Module% = "precice::mapping::PetRadialBasisFctMapping")
```
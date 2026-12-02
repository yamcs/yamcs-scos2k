SCOS-2000 MIB Loader
====================


Usage
-----

The following can be added to the mdb section of the instance configuration:

.. code-block:: yaml
  mdb:
  - type: "org.yamcs.scos2k.MibLoader"
    args: 
        path: "/path/to/ASCII/"        
        epoch: "1970-01-01T00:00:00"
        TC:   
           # default size in bytes of the size tag for variable length strings and bytestrings
           vblParamLengthBytes: 0
           # allowApidChange: false
           # allowAckChange: false
        TM:  
            vblParamLengthBytes: 1
            # byte offset from beginning of the packet where the type and subType are read from     
            typeOffset: 7
            subTypeOffset: 8
            
Options
-------

path (string)
    **Required** The path of the directory containing the MIB ASCII files.

epoch (string)
    One of TAI, J2000, UNIX, GPS, TCO or a UTC datestring. The epoch is used as epoch for all time parameters (PTC 9).
    If TAI, J2000 or GPS are used, the time is assumed to include leap seconds (which are then removed when coverting to UTC) whereas if the epoch is specified as UNIX or using a UTC datestring, the time is assumed to not include leap seconds.
    Note that internally Yamcs stores the time with leap seconds referenced to 1970-01-01 TAI epoch so when decoding the parameters it will covert the values to this internal epoch (adding the necessary leap seconds if they are not already there).
    If TCO is specified, it mans that the on-board time has to be translated to UTC (or Yamcs time) using a time correlation service which has to be specified using the `tcoService` option.
    
tcoService (string)
	**Required** if epoch = TCO. The name of the time correlation service; it has to be defined in Yamcs service list.

strict (boolean)
    if true, inconsistencies in the MIB (for example a parameter referring to a calibration that does not exist) cause the loading to stop at the first one. If false, they are logged as warnings and the loading continues. Some errors, such as missing mandatory fields, always stop the loading. Default: false

TC Options
----------
These options are specified under the TC keyword

vblParamLengthBytes(interger)
    default size in bytes of the size tag for variable length strings and bytestrings

allowApidChange (boolean)
    if true, define the APID as a user changeable argument with the default value as per MIB. If false, the APID defined in the MIB table CCF is enforced.

allowAckChange (boolean)
    same as above but it refers to the ack flags that configure the command acknowledgments. If true the user can select which acks flags are set, if false the MIB value from the CCF table isenforced.

parameterIdEnumerationsProviderClassName (string)
    if specified, allows defining a class that will generate the enumerations to be used for the command arguments of type parameter id (CPC_CATEG='p').
    This specified class name has to implement the `org.yamcs.scos2k.ParameterIdEnumerationsProvider` interface.

Embedded TCs
    Command parameters with (CPC_PTC, CPC_PFC) = (12, 1) embed complete TC packets into a command, for example the activities of a TC(11,4) "insert activities into the time-based schedule". They are created as binary arguments taking all the bytes of the value (the user enters the embedded packet in hexadecimal), annotated with the ``Yamcs:EmbeddedTc`` ancillary data. If the link uses the ``org.yamcs.pus.PusCommandPostprocessor``, the sequence count and the length of each embedded TC are filled in and a checksum is appended (controlled by the post-processor option ``embeddedTcCrc``). The embedded packet can therefore be entered with zero sequence count and length and without checksum. This also works for repeated groups (CDF_GRPSIZE), the elements being processed in order.

TM Options
----------
These options are specified under the TM keyword

vblParamLengthBytes (integer)
typeOffset (integer)
subTypeOffset (integer)


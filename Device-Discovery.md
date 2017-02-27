A new feature of **OSS_SNMP** is _device discovery_ - specifically the discovery of a devices vendor, model, operating system and related details. The kind of details that are presented differently between vendors and, most annoying, within the same vendor.

The purpose of device discovery is to allow for the discovery of this information without knowing anything but the device IP address and SNMP community.

# An Example

    $snmpHost = new \OSS_SNMP\SNMP( $ip, $community );
    
    echo "Vendor:      " . $snmpHost->getPlatform()->getVendor() 
        . "Model:      " . $snmpHost->getPlatform()->getModel() 
        . "OS:         " . $snmpHost->getPlatform()->getOs() 
        . "OS Version: " . $snmpHost->getPlatform()->getOsVersion();

See the [platform API](http://opensolutions.github.io/OSS_SNMP/doc/classes/OSS_SNMP.Platform.html) for full details.

Also, see [this example script](https://github.com/opensolutions/OSS_SNMP/blob/master/examples/platform.php).

# Supported Devices

Like MIBS, this is only as useful as the number of devices support. So, please write some code and open a pull request. You'll find examples in [this directory](https://github.com/opensolutions/OSS_SNMP/tree/master/src/OSS_SNMP/Platforms). Particularly look at the first two written: [Brocade](https://github.com/opensolutions/OSS_SNMP/blob/master/src/OSS_SNMP/Platforms/vendor_brocade.php) and [MRV](https://github.com/opensolutions/OSS_SNMP/blob/master/src/OSS_SNMP/Platforms/vendor_mrv.php). 

You'll notice that the system description MIB is available always via `$sysDescr` and the system object ID is available via `$sysObjectID`; but you can also query the host via SNMP as demonstrated in the [MRV](https://github.com/opensolutions/OSS_SNMP/blob/master/src/OSS_SNMP/Platforms/vendor_mrv.php) example.

**NB:** If `$sysDescr` and `$sysObjectID` are insufficient for identifying the host in an `if()` statement, please contact me as these host discovery plugins should not make SNMP calls to identify the host as being of a particular vendor. Instead, we'll make additional calls before the plugins are called and make that information available in the same was as `$sysDescr` and `$susObjectID`.


# Adding New Devices

Literally, just copy one of the files mentioned above and edit as appropriate. Nothing else required.

If you can't do this yourself, then please open a new issue and provide:

* switch make, model, OS name and version
* the output of: 
    ```
    snmpget -c $community -On -v 2c $hostname .1.3.6.1.2.1.1.1.0
    snmpget -c $community -On -v 2c $hostname .1.3.6.1.2.1.1.2.0
    ```

* if you want to record the serial number and your device supports it, then the OID and a sample response for that also. E.g. on a Brocade FESX it's:
    ```
    snmpget -c $community -On -v 2c $hostname .1.3.6.1.4.1.1991.1.1.1.1.2.0
    ```


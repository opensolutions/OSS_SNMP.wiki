The usage of **OSS_SNMP** is really easy (we hope!).

First you need to include the main project file:

    require_once( $path_to_OSS_SNMP_root . "/OSS/SNMP.php" );

This file defines the `OSS` namespace and also registers a trivial auto loaded for the namespace.

Then for a given an SNMP v2 enabled hostname or IP address with community $community, we instantiate an SNMP object:

    $snmpHost = new \OSS\SNMP( $ip, $community );

You can perform standard SNMP queries on this if you know the OIDs *(by the way, this is not the recommended usage!)*. For example, to get the system contact string:

    echo $snmpHost->get( '.1.3.6.1.2.1.1.4.0' );

However, the real strength of **OSS_SNMP** comes into play when you use the existing or define your own *MIBs*. *MIBs* in this context are PHP classes defining OIDs and functions for these. For example, with the build in [system MIB](https://github.com/opensolutions/OSS_SNMP/blob/master/OSS/SNMP/MIBS/System.php) you can replicate the above with:

    echo $snmpHost->useSystem()->contact();

As another example, let's assume the above is a standard Cisco switch with defined VLANs such as:

    vlan 2
        name mgmt
    vlan 100
        name cust-widgets

Then I can get an associate array of VLAN names indexed by the VLAN ids:

    print_r( $snmpHost->useCisco_VTP()->vlanNames() );

which yields:

    Array
    (
        [1] => default
        [2] => mgmt
        [100] => cust-widgets
        [1002] => fddi-default
        ...
    )


